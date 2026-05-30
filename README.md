# Duskforge Dark

A warm, low-glare **dark theme for PHP and web development** in Visual Studio Code. Duskforge Dark is inspired by the classic Darcula look many developers know from JetBrains IDEs — warm orange keywords, muted purple variables, yellow function calls, green strings and doc comments, and calm blue numbers — paired with a unified, single-tone workbench so the editor and sidebar blend into one calm surface.

> **Independent project.** Duskforge Dark is not produced by, endorsed by, or affiliated with JetBrains s.r.o. It is an independent, community-made theme inspired by the Darcula aesthetic. "Darcula", "PhpStorm", "IntelliJ IDEA", and "JetBrains Mono" are trademarks of JetBrains s.r.o., used here only descriptively.

## Features

- Warm, Darcula-inspired syntax palette tuned for readability
- Unified single-tone workbench (editor and sidebar share one calm surface, framed by a slightly lighter chrome)
- PHP-focused scope coverage: `$variables`, properties, static fields, magic methods, class constants, and PHPDoc tags
- Full workbench theming: tabs, activity bar, status bar, terminal, git decorations, diffs, peek view, notifications
- Semantic highlighting support for LSP-aware coloring (e.g. PHP Intelephense)

## Install

Search for **Duskforge Dark** in the Extensions view (`Cmd/Ctrl+Shift+X`) and click Install, then activate it with `Cmd/Ctrl+K Cmd/Ctrl+T` → **Duskforge Dark**.

## Recommended font

The theme ships sensible font defaults so it looks right out of the box. For the intended look, install **JetBrains Mono** (free, OFL-licensed):

```bash
# macOS (Homebrew)
brew install --cask font-jetbrains-mono
```

Or download it from <https://www.jetbrains.com/lp/mono/> and install manually. If it is not installed, VS Code falls back to Menlo / Monaco, which renders slightly shorter glyphs.

## About the bundled settings

When this extension is enabled it sets a few editor defaults to reproduce the intended feel:

| Setting | Value | Why |
| --- | --- | --- |
| `editor.fontFamily` | `JetBrains Mono`, then system fallbacks | The font the palette was designed against |
| `editor.fontSize` | `13` | Comfortable default size |
| `editor.lineHeight` | `1.6` | Roomy line spacing for long files |

These are **defaults only** — anything you set yourself in `settings.json` always wins:

```jsonc
{
  "editor.fontSize": 14,
  "editor.lineHeight": 1.4
}
```

> Note: VS Code applies `configurationDefaults` whenever the extension is enabled, not only when the theme is the active one. If you switch to another theme but keep this extension installed, the font defaults still apply until you override them.

## Suggested companions for PHP

Not bundled — install separately:

- **PHP Intelephense** — go-to-definition, references, autocomplete
- **PHP Namespace Resolver** — auto-import `use` statements
- **PHP DocBlocker** — generate PHPDoc blocks

## Credits

Color values were adapted from the open-source [JetBrains IntelliJ Community](https://github.com/JetBrains/intellij-community) color schemes, which are distributed under the Apache License 2.0. See [NOTICE](./NOTICE) for attribution details. Individual color values are facts and not themselves copyrightable; this theme is an independent arrangement.

## License

[MIT](./LICENSE) © 2026 Hungu — authored by Abdullah Al Shakib
