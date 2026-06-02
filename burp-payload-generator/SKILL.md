---
name: burp-payload-generator
description: Implement custom Intruder payload generators using the Montoya API factory + provider + generator pattern. Use when the user asks to create custom Intruder payloads, generate dynamic payloads for Intruder attacks, or implement PayloadGeneratorProvider.
when_to_use:
  - User asks to create custom Intruder payloads
  - User asks to generate dynamic payloads for Intruder attacks
  - User asks to implement PayloadGeneratorProvider or PayloadGenerator
  - User mentions "Intruder payload", "payload generator", "custom wordlist"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Intruder Payload Generator

Implement custom Intruder payload generators using the Montoya API, following the factory + provider + generator pattern from the Galaxy extension.

## Architecture: 3-Layer Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/`:

```
PayloadGeneratorProvider (factory)  →  PayloadGenerator (iterator)  →  GeneratedPayload (result)
     IPayloadProvider.java              CommonPayloadGenerator.java      GeneratedPayload.payload()
     MasterPayloadGeneratorProviderFactor.java                           GeneratedPayload.end()
```

## Layer 1: PayloadGeneratorProvider (Factory)

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/IPayloadProvider.java`:

```java
import burp.api.montoya.intruder.AttackConfiguration;
import burp.api.montoya.intruder.PayloadGenerator;
import burp.api.montoya.intruder.PayloadGeneratorProvider;

public abstract class IPayloadProvider implements PayloadGeneratorProvider {

    private final MontoyaApi api;

    public IPayloadProvider(MontoyaApi api) {
        this.api = api;
    }

    @Override
    public PayloadGenerator providePayloadGenerator(
            AttackConfiguration attackConfiguration) {
        Set<String> payloads = generatePayloadSet(attackConfiguration);
        return new CommonPayloadGenerator(new ArrayList<>(payloads));
    }

    // Subclass implements this — generates the actual payload set
    public abstract Set<String> generatePayloadSet(AttackConfiguration attackConfiguration);
}
```

## Layer 2: PayloadGenerator (Iterator)

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/CommonPayloadGenerator.java`:

```java
import burp.api.montoya.intruder.GeneratedPayload;
import burp.api.montoya.intruder.IntruderInsertionPoint;
import burp.api.montoya.intruder.PayloadGenerator;

public class CommonPayloadGenerator implements PayloadGenerator {

    private final ArrayList<String> payloadList;
    private int payloadIndex = 0;

    public CommonPayloadGenerator(ArrayList<String> payloadList) {
        this.payloadList = payloadList;
    }

    @Override
    public GeneratedPayload generatePayloadFor(
            IntruderInsertionPoint insertionPoint) {

        if (payloadIndex == payloadList.size()) {
            return GeneratedPayload.end();  // Signal: no more payloads
        }

        String payload = payloadList.get(payloadIndex);
        payloadIndex++;
        return GeneratedPayload.payload(payload);
    }
}
```

## Layer 3: Factory for Multiple Providers

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/MasterPayloadGeneratorProviderFactor.java`:

```java
public class MasterPayloadGeneratorProviderFactor {

    private final MontoyaApi api;

    public MasterPayloadGeneratorProviderFactor(MontoyaApi api) {
        this.api = api;
    }

    public List<IPayloadProvider> getProviders() {
        List<IPayloadProvider> providers = new ArrayList<>();
        providers.add(new BypassAuthOfPathProvider(api));
        providers.add(new BypassUrlProvider(api));
        return providers;
    }
}
```

## Registration

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java:53`:

```java
new MasterPayloadGeneratorProviderFactor(api)
    .getProviders()
    .forEach(provider -> api.intruder().registerPayloadGeneratorProvider(provider));
```

## Concrete Provider Example

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/BypassAuthOfPathProvider.java`:

```java
public class BypassAuthOfPathProvider extends IPayloadProvider {

    public BypassAuthOfPathProvider(MontoyaApi api) {
        super(api);
    }

    @Override
    public String displayName() {
        return "Bypass Auth Of Path";
    }

    @Override
    public Set<String> generatePayloadSet(AttackConfiguration attackConfiguration) {
        // Extract context from the attack configuration
        String currentPath = extractPath(attackConfiguration);
        return generateBypassPayloads(currentPath);
    }

    private Set<String> generateBypassPayloads(String path) {
        Set<String> payloads = new HashSet<>();
        // ... bypass path generation logic ...
        return payloads;
    }
}
```

## Accessing Intruder Context

```java
// From AttackConfiguration in providePayloadGenerator()
String baseValue = attackConfiguration.insertionPoint().baseValue();
HttpRequest baseRequest = attackConfiguration.requestResponse().request();
```

## Key API Classes

| Class | Package | Purpose |
|-------|---------|---------|
| `PayloadGeneratorProvider` | `burp.api.montoya.intruder` | Factory: creates PayloadGenerator per attack |
| `PayloadGenerator` | `burp.api.montoya.intruder` | Iterator: produces payloads one by one |
| `GeneratedPayload` | `burp.api.montoya.intruder` | Result: `GeneratedPayload.payload(s)` or `.end()` |
| `AttackConfiguration` | `burp.api.montoya.intruder` | Attack context: insertion point, base request |
| `IntruderInsertionPoint` | `burp.api.montoya.intruder` | The injection point being attacked |

## GeneratedPayload API

```java
GeneratedPayload.payload("payload-string");      // Single payload
GeneratedPayload.payload("val1", "val2");         // Multiple values (for multi-position)
GeneratedPayload.end();                           // No more payloads — stop iteration
```

## Hard Rules

1. **Always** separate provider (factory) from generator (iterator) — don't put generation logic in `providePayloadGenerator()`
2. **Always** return `GeneratedPayload.end()` when payloads are exhausted — not `null`
3. **Use `Set<String>`** to deduplicate payloads before creating the generator
4. **Always** pass `MontoyaApi` to providers that need it (e.g., for making HTTP requests)
5. Use a **factory class** when registering multiple providers — cleaner than registering individually
6. Use an **abstract base class** (`IPayloadProvider`) when multiple providers share the same `providePayloadGenerator()` logic
7. Extract context from `AttackConfiguration` — don't hardcode payloads when they could be context-aware

## References

- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/IPayloadProvider.java` (abstract base)
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/CommonPayloadGenerator.java` (iterator)
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/MasterPayloadGeneratorProviderFactor.java` (factory)
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/payloads/BypassAuthOfPathProvider.java` (concrete provider)
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java:53` (registration)
- Javadoc: `burp.api.montoya.intruder.PayloadGeneratorProvider`
- Javadoc: `burp.api.montoya.intruder.PayloadGenerator`
- Javadoc: `burp.api.montoya.intruder.GeneratedPayload`
- Javadoc: `burp.api.montoya.intruder.AttackConfiguration`
