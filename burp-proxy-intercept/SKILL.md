---
name: burp-proxy-intercept
description: Implement HTTP traffic interception and modification at all 4 Burp Proxy interception points. Use when the user asks to intercept/modify proxy traffic, hook HTTP requests/responses, or implement encryption/decryption in transit.
when_to_use:
  - User asks to intercept/modify proxy traffic
  - User asks to hook HTTP requests or responses
  - User mentions "proxy handler", "HTTP interception", "modify request", "modify response"
  - User wants to implement encryption/decryption in transit
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Proxy HTTP Interception

Implement HTTP traffic interception at all 4 proxy interception points, following the exact pattern from the Galaxy extension's `HttpHookHandler`.

## The 4 Interception Points

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/HttpHookHandler.java`:

| # | Interface | Method | When Called | Return Type |
|---|-----------|--------|-------------|-------------|
| 1 | `ProxyRequestHandler` | `handleRequestReceived` | Request arrives at Burp from client | `ProxyRequestReceivedAction` |
| 2 | `HttpHandler` | `handleHttpRequestToBeSent` | Request about to be sent to server | `RequestToBeSentAction` |
| 3 | `HttpHandler` | `handleHttpResponseReceived` | Response received from server | `ResponseReceivedAction` |
| 4 | `ProxyResponseHandler` | `handleResponseToBeSent` | Response about to be sent to client | `ProxyResponseToBeSentAction` |

## Full Implementation Pattern

```java
import burp.api.montoya.core.Annotations;
import burp.api.montoya.http.handler.*;
import burp.api.montoya.http.message.requests.HttpRequest;
import burp.api.montoya.proxy.http.*;

public class HttpHookHandler implements HttpHandler, ProxyRequestHandler, ProxyResponseHandler {

    // Point 1: Request from client → Burp
    @Override
    public ProxyRequestReceivedAction handleRequestReceived(
            InterceptedRequest interceptedRequest) {
        Annotations annotations = interceptedRequest.annotations();
        HttpRequest modifiedRequest = /* transform interceptedRequest */;
        return ProxyRequestReceivedAction.continueWith(modifiedRequest, annotations);
    }

    // Point 2: Request from Burp → Server (all tools pass through here)
    @Override
    public RequestToBeSentAction handleHttpRequestToBeSent(
            HttpRequestToBeSent requestToBeSent) {
        return RequestToBeSentAction.continueWith(
            requestToBeSent, requestToBeSent.annotations());
    }

    // Point 3: Response from Server → Burp (all tools pass through here)
    @Override
    public ResponseReceivedAction handleHttpResponseReceived(
            HttpResponseReceived responseReceived) {
        return ResponseReceivedAction.continueWith(
            responseReceived, responseReceived.annotations());
    }

    // Point 4: Response from Burp → Client
    @Override
    public ProxyResponseToBeSentAction handleResponseToBeSent(
            InterceptedResponse interceptedResponse) {
        return ProxyResponseToBeSentAction.continueWith(
            interceptedResponse, interceptedResponse.annotations());
    }

    // Required pass-through methods
    @Override
    public ProxyRequestToBeSentAction handleRequestToBeSent(
            InterceptedRequest interceptedRequest) {
        return ProxyRequestToBeSentAction.continueWith(interceptedRequest);
    }

    @Override
    public ProxyResponseReceivedAction handleResponseReceived(
            InterceptedResponse interceptedResponse) {
        return ProxyResponseReceivedAction.continueWith(interceptedResponse);
    }
}
```

## Registration in `initialize()`

```java
HttpHookHandler handler = new HttpHookHandler();
api.proxy().registerRequestHandler(handler);    // ProxyRequestHandler
api.proxy().registerResponseHandler(handler);   // ProxyResponseHandler
api.http().registerHttpHandler(handler);        // HttpHandler (global, all tools)
```

## Key API Classes

| Class | Package | Purpose |
|-------|---------|---------|
| `ProxyRequestHandler` | `burp.api.montoya.proxy.http` | Intercept requests from browser |
| `ProxyResponseHandler` | `burp.api.montoya.proxy.http` | Intercept responses to browser |
| `HttpHandler` | `burp.api.montoya.http.handler` | Global handler (Proxy + Repeater + Scanner + Intruder) |
| `InterceptedRequest` | `burp.api.montoya.proxy.http` | Request from client, fully modifiable |
| `InterceptedResponse` | `burp.api.montoya.proxy.http` | Response to client, fully modifiable |
| `HttpRequestToBeSent` | `burp.api.montoya.http.handler` | Request to server (return modified copy) |
| `HttpResponseReceived` | `burp.api.montoya.http.handler` | Response from server (return modified copy) |
| `Annotations` | `burp.api.montoya.core` | Attach notes/annotations to messages |

## Critical Difference: Proxy vs Global Handler

- **`ProxyRequestHandler` / `ProxyResponseHandler`**: Only Proxy traffic. Can fully modify request/response. Registered via `api.proxy()`.
- **`HttpHandler`**: ALL tool traffic (Proxy, Repeater, Scanner, Intruder, Spider). Original is preserved — return a modified copy. Registered via `api.http()`.

## Annotations Pattern

```java
// Mark messages so downstream tools know they were processed
annotations.setNotes("ProcessedByMyExtension\r\n" + annotations.notes());
```

## Thread Safety Warning

From BApp Store criteria #5: Avoid slow operations in `ProxyHttpRequestHandler`, `ProxyHttpResponseHandler`, and `HttpHandler`. These methods block the HTTP flow — use background threads for heavy work.

## Hard Rules

1. **Always** implement all three interfaces when the user needs full traffic interception
2. **Always** return `continueWith()` actions — never `drop()` unless the user explicitly wants to drop traffic
3. **Always** pass through `annotations` — don't discard them
4. **Always** include the two pass-through methods (`handleRequestToBeSent`, `handleResponseReceived`) even if unused
5. For encryption/decryption: decrypt in `handleRequestReceived`, encrypt back in `handleHttpRequestToBeSent`
6. Use `HttpHandler` only if the user needs global (non-proxy) traffic interception

## References

- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/HttpHookHandler.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java` (registration)
- Docs: `extension-template-project-main/docs/bapp-store-requirements.md` (#5 threads)
- Javadoc: `burp.api.montoya.proxy.http.ProxyRequestHandler`
- Javadoc: `burp.api.montoya.proxy.http.ProxyResponseHandler`
- Javadoc: `burp.api.montoya.http.handler.HttpHandler`
