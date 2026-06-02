---
name: burp-settings-panel
description: Create settings panels with persistent configuration storage for Burp extensions. Use when the user asks to add settings/configuration UI, persist extension settings, or create a settings tab in Burp Suite.
when_to_use:
  - User asks to add settings/configuration UI
  - User asks to persist extension settings
  - User asks to create a settings tab
  - User mentions "SettingsPanelBuilder", "settings panel", "config persistence"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Settings Panel & Config Persistence

Create settings panels with persistent configuration storage, following both the official `SettingsPanelBuilder` API and the custom JPanel pattern from the Galaxy extension.

## Method 1: Official SettingsPanelBuilder

From `extension-template-project-main/docs/montoya-api-examples.md` — declarative, auto-persistent:

```java
import burp.api.montoya.ui.settings.SettingsPanelBuilder;
import burp.api.montoya.ui.settings.SettingsPanelPersistence;
import burp.api.montoya.ui.settings.SettingsPanelSetting;

SettingsPanelWithData panel = SettingsPanelBuilder.settingsPanel()
    .withPersistence(SettingsPanelPersistence.USER_SETTINGS)
    .withTitle("My Extension Settings")
    .withSettings(
        SettingsPanelSetting.stringSetting("API Key", ""),
        SettingsPanelSetting.booleanSetting("Enable Feature", true),
        SettingsPanelSetting.integerSetting("Timeout (ms)", 5000),
        SettingsPanelSetting.comboBoxSetting("Mode", List.of("Fast", "Thorough"), "Fast")
    )
    .build();

api.userInterface().registerSettingsPanel(panel);

// Read settings later
String apiKey = panel.getString("API Key");
boolean enabled = panel.getBoolean("Enable Feature");
```

## Persistence Modes

| Mode | Scope |
|------|-------|
| `USER_SETTINGS` | Persists across Burp restarts (user-level) |
| `PROJECT_SETTINGS` | Persists in the current Burp project only |
| `NONE` | No persistence (in-memory only) |

## Method 2: Custom JPanel

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/panels/setting/SettingPanel.java` — for complex UIs:

```java
import javax.swing.*;
import java.awt.*;

public class SettingPanel extends JPanel {

    private final MontoyaApi api;
    private final Config config;

    public SettingPanel(MontoyaApi api, Config config) {
        this.api = api;
        this.config = config;
        setName("Settings");  // Tab name
        initPanel();
    }

    private void initPanel() {
        setLayout(new BorderLayout());

        // Save button
        JPanel savePanel = new JPanel(new FlowLayout(FlowLayout.LEFT));
        JButton saveButton = new JButton("Save");
        savePanel.add(new JLabel("Save Settings: "));
        savePanel.add(saveButton);

        // Text field
        JTextField inputField = new JTextField();
        inputField.setPreferredSize(new Dimension(400, 25));
        inputField.setText(config.getSetting().getSomeValue());

        // Save action
        saveButton.addActionListener(e -> {
            config.getSetting().setSomeValue(inputField.getText());
            config.dumpSetting();  // Persist to disk
            JOptionPane.showMessageDialog(null, "Save Success!");
        });

        // Layout
        Box box = Box.createVerticalBox();
        box.add(savePanel);
        box.add(inputField);
        add(box, BorderLayout.NORTH);
    }
}
```

## Registration as Suite Tab

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java:37`:

```java
api.userInterface().registerSuiteTab("My Extension", new SettingPanel(api, config));
```

## Config Persistence Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Config.java`:

```java
public class Config {
    private Setting setting;  // Persistent settings
    private Option option;    // Runtime options (reset on reload)

    // Load from disk
    public static Config ofDisk(MontoyaApi api) {
        Setting setting = YamlUtil.fromYamlStr(
            FileTools.readFileAsString(SETTING_FILE_PATH), Setting.class);
        Option option = YamlUtil.fromYamlStr(
            FileTools.readFileAsString(OPTION_FILE_PATH), Option.class);
        return new Config(setting, option);
    }

    // Persist to disk
    public void dumpSetting() {
        FileTools.writeFile(SETTING_FILE_PATH, YamlUtil.toYamlStr(setting));
    }

    public void dumpOption() {
        option.setHookStart(false);
        FileTools.writeFile(OPTION_FILE_PATH, YamlUtil.toYamlStr(option));
    }
}
```

## Data Classes for Config

```java
public class Setting {
    private String apiKey = "";
    private boolean enableFeature = true;
    private int timeout = 5000;
    // getters + setters
}

public class Option {
    private boolean hookStart = false;
    private String lastUsedProfile = "default";
    // getters + setters
}
```

## Hard Rules

1. **Prefer `SettingsPanelBuilder`** for simple key-value settings — it handles persistence automatically
2. **Use custom JPanel** only when `SettingsPanelBuilder` can't express the UI (tables, trees, custom layouts)
3. **Always provide a Save button** in custom panels and persist to disk
4. **Always call `setName()`** in custom JPanel — this becomes the tab title
5. **Always call `config.dumpOption()` on unload** — don't lose user's runtime state
6. Separate `Setting` (persistent) from `Option` (session-only) as Galaxy does
7. Use YAML for human-readable config files, JSON for machine-to-machine

## References

- Template Docs: `extension-template-project-main/docs/montoya-api-examples.md` (Settings Panel section)
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/panels/setting/SettingPanel.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Config.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Setting.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/core/common/Option.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java` (registration + destroy)
- Javadoc: `burp.api.montoya.ui.settings.SettingsPanelBuilder`
- Javadoc: `burp.api.montoya.ui.settings.SettingsPanelPersistence`
