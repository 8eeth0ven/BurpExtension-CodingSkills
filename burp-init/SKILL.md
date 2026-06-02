---
name: burp-init
description: Create a complete, build-ready Burp Suite extension project using the Montoya API. Use when the user asks to create a new Burp extension project, scaffold a Burp plugin, or set up a BApp development environment with Gradle and Java 21.
argument-hint: [project-name]
when_to_use:
  - User asks to create a new Burp extension
  - User asks to scaffold/setup/init a Burp plugin
  - User mentions "burp extension", "burp plugin", "BApp project"
  - User mentions "Montoya API project"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Extension Project Initialization

Generate a complete, build-ready Burp Suite extension project using the Montoya API (2026.4), following the official template project and real-world production patterns.

## Project Structure

```
project-name/
├── build.gradle.kts          # Kotlin DSL, montoya-api:2026.4, JDK 21
├── settings.gradle.kts       # rootProject.name
├── gradle/wrapper/           # Gradle wrapper
├── gradlew / gradlew.bat
└── src/main/java/
    └── Extension.java        # implements BurpExtension
```

## Gradle Build (`build.gradle.kts`)

```kotlin
plugins {
    id("java")
}

repositories {
    mavenCentral()
}

dependencies {
    compileOnly("net.portswigger.burp.extensions:montoya-api:2026.4")
}

tasks.withType<JavaCompile> {
    sourceCompatibility = "21"
    targetCompatibility = "21"
    options.encoding = "UTF-8"
}

tasks.jar {
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
    from(configurations.runtimeClasspath.get().filter { it.isDirectory })
    from(configurations.runtimeClasspath.get().filterNot { it.isDirectory }.map { zipTree(it) })
}
```

## Minimal Extension Entry Point (`Extension.java`)

```java
import burp.api.montoya.BurpExtension;
import burp.api.montoya.MontoyaApi;

public class Extension implements BurpExtension {
    @Override
    public void initialize(MontoyaApi api) {
        api.extension().setName("My Extension");
        api.logging().logToOutput("Extension loaded successfully.");
    }
}
```

## Production-Grade Initialization Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java`:

```java
@Override
public void initialize(MontoyaApi api) {
    try {
        // 1. Init helpers, set name, check deps, create workdir
        Helper.init(api);
        // 2. Load configuration from disk
        Config config = Config.ofDisk(api);
        // 3. Register UI (Suite Tab / Settings Panel)
        api.userInterface().registerSuiteTab("My Tab", new MainPanel(api, config));
        // 4. Register extension capabilities
        registerAbilities(api, config);
        // 5. Register unload handler for cleanup
        api.extension().registerUnloadingHandler(() -> {
            config.dumpOption();
            Helper.deleteLogFile();
            Helper.cleanTmpDir();
            executor.shutdown();
        });
    } catch (Exception e) {
        Helper.clean();
        throw e;
    }
}
```

## Key MontoyaApi Entry Points

| `api.xxx()` | Purpose |
|---|---|
| `api.extension()` | Set name, unload handler, get filename |
| `api.logging()` | `logToOutput()`, `logToError()` |
| `api.userInterface()` | Register tabs, menus, settings panels |
| `api.http()` | Issue HTTP requests, create messages |
| `api.proxy()` | Register proxy handlers |
| `api.intruder()` | Register payload generators |
| `api.scanner()` | Register scan checks |
| `api.ai()` | AI features (check `isEnabled()` first) |
| `api.burpSuite()` | Get Burp version info |

## Helper Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Helper.java`:

```java
public static void init(MontoyaApi api) {
    api.extension().setName("My Extension");
    api.logging().logToOutput("Version -> " + VERSION);
    checkDependencies();
    initWorkDir();
}
```

## Config Persistence Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Config.java`:

```java
public static Config ofDisk(MontoyaApi api) {
    Setting setting = YamlUtil.fromYamlStr(readFile(settingPath), Setting.class);
    Option option = YamlUtil.fromYamlStr(readFile(optionPath), Option.class);
    return new Config(setting, option);
}

public void dumpOption() {
    writeFile(optionPath, YamlUtil.toYamlStr(option));
}
```

## Hard Rules

1. **Always** use `compileOnly("net.portswigger.burp.extensions:montoya-api:2026.4")` — never bundle the API
2. **Always** set Java 21 source/target compatibility
3. **Always** include fat JAR configuration (include runtime deps in jar task)
4. **Always** register an unloading handler if creating threads or file handles
5. **Never** use the old `IBurpExtender` interface — always `BurpExtension`
6. **Never** hardcode `montoya-api` version — always use `2026.4`
7. If the user wants Python/Jython, note that only the old `IBurpExtender` API is available

## References

- Template: `extension-template-project-main/build.gradle.kts`
- Template: `extension-template-project-main/src/main/java/Extension.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Helper.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Config.java`
- Docs: `extension-template-project-main/docs/montoya-api-examples.md`
- Docs: `extension-template-project-main/CLAUDE.md`
