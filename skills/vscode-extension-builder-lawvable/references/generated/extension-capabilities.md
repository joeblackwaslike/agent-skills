---
title: "Extension Capabilities"
source: "https://code.visualstudio.com/api/extension-capabilities/overview"
fetched_at: "2026-11-30T14:56:05.968Z"
sha256: "9fa3e196462e975dd89c2a144563bad4aef9383542a9f8b429037d0c250e9510"
---

# Extension Capabilities

Source: https://code.visualstudio.com/api/extension-capabilities/overview

Overview

 

 

 Copy as Markdown

 

 

 
- 

 
 Copy as Markdown

 

- 
 [View as Markdown](https://code.visualstudio.com/api/extension-capabilities/overview.md)

 
- 

- 
 [Ask in VS Code](vscode://GitHub.Copilot-Chat/chat?prompt=Read%20https%3A%2F%2Fcode.visualstudio.com%2Fapi%2Fextension-capabilities%2Foverview%20and%20answer%20questions%20about%20the%20content.&windowId=_blank)

 
- 
 [Ask in VS Code Insiders](vscode-insiders://GitHub.Copilot-Chat/chat?prompt=Read%20https%3A%2F%2Fcode.visualstudio.com%2Fapi%2Fextension-capabilities%2Foverview%20and%20answer%20questions%20about%20the%20content.&windowId=_blank)

 

	
 [Ask in VS Code](vscode://GitHub.Copilot-Chat/chat?prompt=Read%20https%3A%2F%2Fcode.visualstudio.com%2Fapi%2Fextension-capabilities%2Foverview%20and%20answer%20questions%20about%20the%20content.&windowId=_blank)

 

Visual Studio Code offers many ways for extensions to extend its capabilities. It can sometimes be hard to find the right [Contribution Points](https://code.visualstudio.com/api/references/contribution-points) and [VS Code API](https://code.visualstudio.com/api/references/vscode-api) to use. This topic splits extension capabilities into a few categories. Each category describes:

- Some functionalities your extension could use

- Links to more detailed topics for using these functionalities

- A few extension ideas

However, we also impose [restrictions](https://code.visualstudio.com/api/extension-capabilities/overview#restrictions) upon extensions to ensure the stability and performance of VS Code. For example, extensions cannot access the DOM of VS Code UI.

## Common Capabilities

[Common Capabilities](https://code.visualstudio.com/api/extension-capabilities/common-capabilities) are core pieces of functionality that you can use in any extension.

Some of these capabilities include:

- Registering commands, configurations, keybindings, or context menu items.

- Storing workspace or global data.

- Displaying notification messages.

- Using Quick Pick to collect user input.

- Open the system file picker to let users select files or folders.

- Use the Progress API to indicate long-running operations.

## Theming

[Theming](https://code.visualstudio.com/api/extension-capabilities/theming) controls the look of VS Code, both the colors of source code in the editor and the colors of the VS Code UI. If you've ever wanted to make it look like you're coding the Matrix by making VS Code different shades of green, or just wanted to create the ultimate, minimalist grayscale workspace, then themes are for you.

**Extension Ideas**

- Change colors of your source code.

- Change colors of the VS Code UI.

- Port an existing TextMate theme to VS Code.

- Add custom file icons.

## Declarative Language Features

[Declarative Language Features](https://code.visualstudio.com/api/language-extensions/overview#declarative-language-features) adds basic text editing support for a programming language such as bracket matching, auto-indentation and syntax highlighting. This is done declaratively, without writing any code. For more advanced language features, like IntelliSense or debugging, see [Programmatic Language Features](https://code.visualstudio.com/api/extension-capabilities/overview#programmatic-language-features).

**Extension Ideas**

- Bundle common JavaScript snippets into an extension.

- Tell VS Code about a new programming language.

- Add or replace the grammar for a programming language.

- Extend an existing grammar with grammar injections.

- Port an existing TextMate grammar to VS Code.

## Programmatic Language Features

[Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/overview#programmatic-language-features) add rich programming language support such as Hovers, Go to Definition, diagnostic errors, IntelliSense and CodeLens. These language features are exposed through the [vscode.languages.*](https://code.visualstudio.com/api/references/vscode-api#languages) API. An extension can either use these APIs directly, or write a Language Server and adapt it to VS Code using the VS Code [Language Server library](https://github.com/microsoft/vscode-languageserver-node).

Although we provide a listing of [language features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features) and their intended usage, nothing prevents you from using these APIs creatively. For example, CodeLens and Hovers are a great way to present additional information inline, while diagnostic errors can be used to highlight spelling or code style errors.

**Extension Ideas**

- Add hovers that show sample usage of an API.

- Report spelling or linter errors in source code using diagnostics.

- Register a new code formatter for HTML.

- Provide rich, context-aware IntelliSense.

- Add folding, breadcrumbs and outline support for a language.

## Workbench Extensions

[Workbench Extensions](https://code.visualstudio.com/api/extension-capabilities/extending-workbench) extend the VS Code Workbench UI. Add new right-click actions to the File Explorer, or even build a custom explorer using VS Code's [TreeView](https://code.visualstudio.com/api/extension-guides/tree-view) API. And if your extension needs a fully customized user interface, use the [Webview API](https://code.visualstudio.com/api/extension-guides/webview) to build your own document preview or UI using standard HTML, CSS, and JavaScript.

**Extension Ideas**

- Add custom context menu actions to the File Explorer.

- Create a new, interactive TreeView in the Side Bar.

- Define a new Activity Bar view.

- Show new information in the Status Bar.

- Render custom content using the `WebView` API.

- Contribute Source Control providers.

## Debugging

You can take advantage of VS Code's [Debugging](https://code.visualstudio.com/docs/debugtest/debugging) functionality by writing [Debugger Extensions](https://code.visualstudio.com/api/extension-guides/debugger-extension) that connect VS Code's debugging UI to a specific debugger or runtime.

**Extension Ideas**

- Connect VS Code's debugging UI to a debugger or runtime by contributing a [Debug Adapter implementation](https://microsoft.github.io/debug-adapter-protocol/implementors/adapters/).

- Specify the languages supported by a debugger extension.

- Provide rich IntelliSense and hover information for the debug configuration attributes used by the debugger.

- Provide debug configuration snippets.

On the other hand, VS Code also offers a set of [Debug Extension API](https://code.visualstudio.com/api/references/vscode-api#debug), with which you can implement debug-related functionality on top of any VS Code debugger, in order to automate users' debugging experience.

**Extension Ideas**

- Start debug sessions based on dynamically created debug configurations.

- Track the lifecycle of debug sessions.

- Create and manage breakpoints programmatically.

## UX Guidelines

To help make your extension fit seamlessly into the VS Code user interface, refer to the [UX Guidelines](https://code.visualstudio.com/api/ux-guidelines/overview), where you'll learn the best practices for creating extension UI and conventions for following the preferred VS Code workflows.

## Restrictions

There are certain restrictions we impose upon extensions. Here are the restrictions and their purposes.

### No DOM Access

Extensions have no access to the DOM of VS Code UI. You **cannot** write an extension that applies custom CSS to VS Code or adds an HTML element to VS Code UI.

At VS Code, we're continually trying to optimize use of the underlying web technologies to deliver an always available, highly responsive editor and we will continue to tune our use of the DOM as these technologies and our product evolve. To ensure that extensions cannot interfere with the stability and performance of VS Code, and that we can continue to improve the DOM of VS Code without breaking existing extensions, we run extensions in an [Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host) process and prevent direct access to the DOM.

### No custom style sheets

A custom style sheet provided by users or extensions would work against the DOM structure and class names. These are not documented as we consider them internal. To evolve, refactor, or improve VS Code, we need the freedom to make changes to the user interface. Any change to the DOM can break existing custom style sheets, resulting in frustration for style sheet providers and a bad user experience with UI glitches coming from the broken style sheet.

Instead, VS Code aims to provide a well-designed extension API supporting UI customizations. The API is documented, comes with tooling and samples, and is kept stable across all upcoming releases of VS Code.

 
 11/25/2026
