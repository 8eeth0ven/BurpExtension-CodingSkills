---
name: burp-scan-check
description: Implement custom active/passive scan checks and report custom scan issues in Burp Suite. Use when the user asks to create custom scanner checks, add passive/active scanning logic, or report custom issues to the Burp Scanner dashboard.
when_to_use:
  - User asks to create custom scanner checks
  - User asks to add passive scanning logic
  - User asks to add active scanning logic
  - User asks to report custom issues to the Burp Scanner dashboard
  - User mentions "ScanCheck", "AuditIssue", "IScanIssue", "passive audit", "active audit"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Scan Check & Custom Issue

Implement custom active/passive scan checks and report custom scan issues, following the Montoya `ScanCheck` API and the Turbo Intruder `TurboScanIssue` pattern.

## Montoya API: ScanCheck Interface

```java
import burp.api.montoya.scanner.audit.issues.AuditIssue;
import burp.api.montoya.scanner.ScanCheck;
import burp.api.montoya.scanner.audit.insertionpoint.AuditInsertionPoint;

public class MyScanCheck implements ScanCheck {

    private final MontoyaApi api;

    public MyScanCheck(MontoyaApi api) {
        this.api = api;
    }

    // Passive audit: analyze request/response without sending new requests
    @Override
    public List<AuditIssue> passiveAudit(HttpRequestResponse baseRequestResponse) {
        List<AuditIssue> issues = new ArrayList<>();

        HttpResponse response = baseRequestResponse.response();
        if (response != null && response.bodyToString().contains("sensitive_pattern")) {
            issues.add(createIssue(baseRequestResponse));
        }

        return issues;
    }

    // Active audit: send modified requests to find vulnerabilities
    @Override
    public List<AuditIssue> activeAudit(
            HttpRequestResponse baseRequestResponse,
            AuditInsertionPoint insertionPoint) {

        HttpRequest testRequest = insertionPoint.buildHttpRequest("' OR 1=1--");
        HttpRequestResponse testResponse = api.http().issueHttpRequest(testRequest);

        if (testResponse.response().bodyToString().contains("SQL error")) {
            return List.of(createAuditIssue(baseRequestResponse, testResponse));
        }

        return List.of();
    }

    // Consolidate duplicate issues
    @Override
    public AuditIssue consolidateDuplicateIssues(AuditIssue newIssue, AuditIssue existingIssue) {
        return existingIssue;
    }
}
```

## Registration

```java
api.scanner().registerScanCheck(new MyScanCheck(api));
```

## Old API: Custom IScanIssue

From `example/turbo-intruder-1.0.19/src/burp/TurboScanIssue.java`:

```java
class TurboScanIssue implements IScanIssue {
    private IHttpService httpService;
    private URL url;
    private IHttpRequestResponse[] httpMessages;
    private String name;
    private String detail;
    private String severity;      // "High", "Medium", "Low", "Information"
    private String confidence;    // "Certain", "Firm", "Tentative"
    private String remediation;

    @Override public URL getUrl() { return url; }
    @Override public String getIssueName() { return name; }
    @Override public int getIssueType() { return 0; }
    @Override public String getSeverity() { return severity; }
    @Override public String getConfidence() { return confidence; }
    @Override public String getIssueBackground() { return null; }
    @Override public String getRemediationBackground() { return null; }
    @Override public String getIssueDetail() { return detail; }
    @Override public String getRemediationDetail() { return remediation; }
    @Override public IHttpRequestResponse[] getHttpMessages() { return httpMessages; }
    @Override public IHttpService getHttpService() { return httpService; }
}
```

## Montoya API: AuditIssue Builder

```java
AuditIssue issue = AuditIssue.auditIssue(
    "SQL Injection Found",                    // name
    "A SQL injection vulnerability was...",    // detail
    "Use parameterized queries...",            // remediation
    baseUrl,                                   // URL
    AuditIssueSeverity.HIGH,                   // severity
    AuditIssueConfidence.CERTAIN,              // confidence
    "CWE-89",                                  // background (optional)
    "OWASP A03:2021 - Injection",             // remediation background (optional)
    List.of(baseRequestResponse)              // HTTP messages
);
```

## Severity & Confidence Enums

**Severity**: `AuditIssueSeverity.HIGH`, `MEDIUM`, `LOW`, `INFORMATION`

**Confidence**: `AuditIssueConfidence.CERTAIN`, `FIRM`, `TENTATIVE`

## Consolidation Pattern

```java
@Override
public AuditIssue consolidateDuplicateIssues(AuditIssue newIssue, AuditIssue existingIssue) {
    List<HttpRequestResponse> combined = new ArrayList<>();
    combined.addAll(existingIssue.requestResponses());
    combined.addAll(newIssue.requestResponses());

    return AuditIssue.auditIssue(
        existingIssue.name(), existingIssue.detail(), existingIssue.remediation(),
        existingIssue.url(), existingIssue.severity(), existingIssue.confidence(),
        existingIssue.background(), existingIssue.remediationBackground(), combined
    );
}
```

## Critical Rules from BApp Store

1. **Never communicate with target from `passiveAudit()`** (BApp requirement #7)
2. **Use `api.http().issueHttpRequest()`** for active audit — respects proxy settings
3. **Don't keep long-term references** to `HttpRequestResponse` objects (BApp requirement #9) — use `api.persistence().temporaryFileContext()` if needed
4. **Return empty list, not null** when no issues found

## Hard Rules

1. **Always** use Montoya `ScanCheck` interface for new code — `IScanIssue` is legacy
2. **Always** return `List.of()` (empty) when no issues found — never `null`
3. **Never** make network calls from `passiveAudit()`
4. **Always** use `api.http().issueHttpRequest()` in `activeAudit()`
5. **Always** implement `consolidateDuplicateIssues()` — even if it just returns `existingIssue`
6. For passive checks, only inspect the provided `HttpRequestResponse`
7. For active checks, use `insertionPoint.buildHttpRequest(payload)` to construct test requests

## References

- Production: `example/turbo-intruder-1.0.19/src/burp/TurboScanIssue.java` (old API IScanIssue)
- Production: `example/turbo-intruder-1.0.19/src/BurpExtender.kt:16` (registerScannerCheck)
- Docs: `extension-template-project-main/docs/bapp-store-requirements.md` (#7 networking, #9 large projects)
- Javadoc: `burp.api.montoya.scanner.ScanCheck`
- Javadoc: `burp.api.montoya.scanner.audit.issues.AuditIssue`
- Javadoc: `burp.api.montoya.scanner.audit.insertionpoint.AuditInsertionPoint`
