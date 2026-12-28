# Customization

Start in Settings: each setting explains its effect there. Use personal configuration files for changes you want to keep or share.

## Settings and scopes

Settings covers the editor, application and active packages. The scope selector limits supported settings to a language or syntax scope. The checkbox beside it selects temporary overrides for the current window; those disappear when the window reloads or closes. Leave it unchecked to save changes to your profile.

Open the config file with `application:open-your-config`. Base settings live under `"*"`; language-specific settings use a selector such as `".source.python"`:

```json
{
  "*": {
    "editor": { "fontSize": 14 }
  },
  ".source.python": {
    "editor": { "tabLength": 4 }
  }
}
```

## Scrolling

Choose **Settings > Core** to set **Smooth Scrolling**, wheel and Alt multipliers, wheel duration and scroll step settings for lists, panels and text editors. Override any of these in **Settings > Editor** for text editors or for a particular language. Clear an override to resume inheriting changes. The wheel multiplier defaults to 1. Set it to 0.5 in **Editor** for half-speed wheel scrolling in text editors only. The Core scroll step keys are `core.commandScrollDistance` and `core.commandScrollDuration`.

Use **Alt+Page Down** or **Alt+Page Up** to scroll without moving the cursor in the document. Add **Shift** for precise scrolling. Both modes take 150 ms per step by default.

The same shortcuts scroll PDFs, Jupyter notebooks, Markdown previews and panels such as Settings, Tree View and search results. In a notebook they move the notebook in both command and edit mode, preserving the active cell. Plain Page Up and Page Down keep each view's usual behavior.

| Mode | Shortcut | Default step |
| --- | --- | --- |
| Normal | Alt+Page Up or Alt+Page Down | 1/4 of the editor height |
| Precise | Alt+Shift+Page Up or Alt+Shift+Page Down | 1/16 of the editor height |

With **Smooth Scrolling** on, a tap completes one step in the mode you started with. Hold the shortcut to keep scrolling at the same speed without waiting for keyboard repeat. After the first step, press or release **Shift** to switch modes. Release **Alt** or the page key to stop.

If you change the keybindings, the command you bind determines the starting speed. For example, binding `editor:scroll-down-precisely` to **Alt+Page Down** starts in precise mode. Holding **Shift** then switches to normal speed. To use a different command bound to the shifted shortcut, release the page key and press the new shortcut.

Quick taps in the same direction add up. For example, two normal taps move half the editor height at the default settings. If you release **Alt** first, lift the page key before pressing it again to move the cursor.

**Scroll Step Distance** (`editor.commandScrollDistance`) sets the normal step in editor heights. The default is `0.25`. The precise step is always one quarter of that distance. Switching modes leaves the setting unchanged.

**Scroll Step Duration** (`editor.commandScrollDuration`) sets the time per step in milliseconds for both modes. Increase it to slow down continuous scrolling while keeping the same tap distances. Set it to `0` or turn off **Smooth Scrolling** for immediate steps at the keyboard's repeat rate.

**Up** and **Down** move the cursor through the document. With smooth scrolling on, holding either key with a single cursor moves the text under the cursor once it reaches the scroll margin. The cursor stays at the same height on screen. Releasing the key lets the current row line up with the cursor. The scroll step settings apply only to the view commands. The mouse wheel has its own distance and duration settings.

## Configuration files

The default profile is `~/.lumine` (`%USERPROFILE%\.lumine` on Windows). A portable `.lumine` directory beside the installation takes precedence; `LUMINE_HOME` can also select a profile.

| File            | Purpose               | Open command                        |
| --------------- | --------------------- | ----------------------------------- |
| `config.json`   | Settings.             | `application:open-your-config`      |
| `keymap.json`   | Personal keybindings. | `application:open-your-keymap`      |
| `snippets.json` | Personal snippets.    | `application:open-your-snippets`    |
| `styles.css`    | Appearance overrides. | `application:open-your-stylesheet`  |
| `init.js`       | Startup code.         | `application:open-your-init-script` |

JSON configuration files can use the `.jsonc` extension. The profile also contains installed `packages/` and development `packages-dev/`. Back up the profile before resetting it.

## Keybindings

Settings → Keybindings shows current bindings. Personal bindings map a keystroke and a CSS selector to a command:

```json
{
  "lumine-text-editor:not([mini])": {
    "ctrl-alt-r": "editor:duplicate-lines"
  }
}
```

Use `cmdorctrl` for Cmd on macOS and Ctrl on other platforms. If a binding does not work, run `keybinding-resolver:toggle` to inspect what matched. Panel and picker reveal commands generally use Alt plus a letter; Git and Jupyter group related commands behind chord prefixes.

## Snippets

A snippet expands a prefix into text with tab stops. Group snippets by language scope:

```json
{
  ".source.js": {
    "Log a value": {
      "prefix": "log",
      "body": "console.log(${1:value});$0"
    }
  }
}
```

Run `snippets:expand` after typing the prefix, or browse snippets with `snippets:available`. See the [snippets package](https://github.com/lumine-code/snippets#readme) for more.

## Styles and startup code

Save CSS in `styles.css` to apply it live. Prefer the active theme's CSS variables:

```css
.tree-view {
  color: var(--text-color);
  font-size: 15px;
}
```

Use the developer tools' inspector to find a selector. The [theme variable guide](https://github.com/lumine-code/lumine/blob/master/docs/theme-variables.md) documents shared colors and dimensions.

`init.js` runs at startup with access to the global `lumine` object. Reload the window after changing it:

```js
lumine.notifications.addInfo("Welcome back!");
```

For larger additions, see [Extending Lumine](../extending-lumine/developing-extensions.md) and the [API reference](https://lumine-code.github.io/api/).
