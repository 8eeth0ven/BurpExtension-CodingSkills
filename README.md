# Burp Suite 扩展开发技能

[简体中文](README.md) · [English](README.en.md)

六份技能以 Java 和 Montoya API 为基础，帮助开发者搭建 Burp 扩展项目、添加界面控件，并按需注册 HTTP 消息处理回调。

![Montoya API 扩展可以从 Java 工程开始，再加入右键菜单与持久化设置面板](assets/project-map.svg)

- [初始化项目](burp-init/SKILL.md)　建立 Java 21 与 Gradle 工程。
- [右键菜单](burp-context-menu/SKILL.md)　在 HTTP 消息视图中注册菜单项。
- [设置面板](burp-settings-panel/SKILL.md)　在扩展中保存和恢复用户选项。

按任务打开相应的 `SKILL.md`，在自己的扩展工程中构建 JAR，再到 Burp 的扩展页加载并核对界面行为。
