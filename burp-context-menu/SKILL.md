---
name: burp-context-menu
description: Add right-click context menu items to Burp Suite's HTTP message viewers. Use when the user asks to add right-click menus, extend the context menu in HTTP history/Repeater/Proxy, or add custom actions on HTTP requests/responses.
when_to_use:
  - User asks to add right-click menu items
  - User wants to extend the context menu in HTTP history/Repeater/Proxy
  - User asks to add custom actions on HTTP requests/responses
  - User mentions "context menu", "right-click", "ContextMenuItemsProvider"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Burp Context Menu Extension

Add right-click context menu items to Burp Suite, following the `ContextMenuItemsProvider` pattern from the Galaxy extension.

## Architecture Pattern

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/MasterContextMenuProvider.java`:

```java
import burp.api.montoya.MontoyaApi;
import burp.api.montoya.ui.contextmenu.ContextMenuEvent;
import burp.api.montoya.ui.contextmenu.ContextMenuItemsProvider;
import java.awt.*;
import java.util.ArrayList;
import java.util.List;

public class MasterContextMenuProvider implements ContextMenuItemsProvider {

    private final MontoyaApi api;

    public MasterContextMenuProvider(MontoyaApi api) {
        this.api = api;
    }

    @Override
    public List<Component> provideMenuItems(ContextMenuEvent event) {
        List<Component> menuItems = new ArrayList<>();

        // Filter: only show when relevant
        if (event.isFrom(MessageEditorHttpRequest.class)) {
            menuItems.add(createMenuItem("My Action", () -> {
                // Action logic using event.selectedRequestResponses()
            }));
        }

        return menuItems;
    }
}
```

## Registration

From `example/Galaxy-3.3.12/src/main/java/org/m2sec/Galaxy.java:51`:

```java
api.userInterface().registerContextMenuItemsProvider(
    new MasterContextMenuProvider(api, config));
```

## Key API Classes

| Class | Package | Purpose |
|-------|---------|---------|
| `ContextMenuItemsProvider` | `burp.api.montoya.ui.contextmenu` | Interface to implement |
| `ContextMenuEvent` | `burp.api.montoya.ui.contextmenu` | Event data: source, selected messages, invocation type |
| `MessageEditorHttpRequest` | `burp.api.montoya.ui.contextmenu` | Context: right-clicked in request editor |
| `MessageEditorHttpResponse` | `burp.api.montoya.ui.contextmenu` | Context: right-clicked in response editor |
| `InvocationType` | `burp.api.montoya.ui.contextmenu` | `CLICK` vs `KEYBOARD` vs `NAMED` |

## Context Menu Event Filtering

Galaxy uses an `IMenu` interface for conditional display:

```java
interface IMenu {
    boolean isDisplay(ContextMenuEvent event);
    Component createMenuItem();
}

// Example: only show on Proxy requests
public class MyMenu implements IMenu {
    @Override
    public boolean isDisplay(ContextMenuEvent event) {
        return event.isFrom(MessageEditorHttpRequest.class)
            && event.invocationType() == InvocationType.CLICK;
    }
}
```

## Accessing Selected Messages

```java
@Override
public List<Component> provideMenuItems(ContextMenuEvent event) {
    List<HttpRequestResponse> selected = event.selectedRequestResponses();

    if (selected.isEmpty()) return List.of();

    HttpRequest request = selected.get(0).request();
    HttpResponse response = selected.get(0).response();

    JMenuItem item = new JMenuItem("Send to My Tool");
    item.addActionListener(e -> {
        for (HttpRequestResponse rr : selected) {
            process(rr.request(), rr.response());
        }
    });

    return List.of(item);
}
```

## Sub-menu Pattern

```java
JMenu subMenu = new JMenu("My Extension");
subMenu.add(createItem("Action A"));
subMenu.add(createItem("Action B"));
return List.of(subMenu);
```

## Hard Rules

1. **Always** check `event.isFrom(...)` to filter context — don't show menus where they don't apply
2. **Always** use `event.selectedRequestResponses()` to get the target messages
3. **Always** pass `MontoyaApi` to the constructor — don't use static state
4. Return `List<Component>` — can be `JMenuItem`, `JMenu`, or `JSeparator`
5. Use `JMenuItem.addActionListener()` for action logic
6. For complex filtering, use a strategy pattern like Galaxy's `IMenu` interface

## References

- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/MasterContextMenuProvider.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/menus/HttpHookMenu.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/menus/IMenu.java`
- Production: `example/Galaxy-3.3.12/src/main/java/org/m2sec/abilities/menus/IItem.java`
- Template Docs: `extension-template-project-main/docs/montoya-api-examples.md`
- Javadoc: `burp.api.montoya.ui.contextmenu.ContextMenuItemsProvider`
- Javadoc: `burp.api.montoya.ui.contextmenu.ContextMenuEvent`
