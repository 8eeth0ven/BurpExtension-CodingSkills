# Burp Suite extension development skills

[简体中文](README.md) · [English](README.en.md)

Six skills use Java and the Montoya API to scaffold a Burp extension, add interface controls and register HTTP message callbacks.

![A Montoya API extension starts with a Java project and can add context menu actions and persistent settings](assets/project-map.svg)

- [Initialize a project](burp-init/SKILL.md) with Java 21 and Gradle.
- [Add context menu actions](burp-context-menu/SKILL.md) to an HTTP message view.
- [Build a settings panel](burp-settings-panel/SKILL.md) that saves and restores user preferences.

Open the `SKILL.md` for your task. Build the JAR in your extension project, load it through Burp’s Extensions tab and check the behavior of the controls.
