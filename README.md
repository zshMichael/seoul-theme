# Seoul

Dark-first themes for Cursor and Grok Bot on a Mac. **Seoul Ink** is the default. **Seoul Paper** is the light theme.

Both sit next to Tokyo Night: a blue-black ground, lavender text, and a periwinkle accent. The only Seoul color is a small cinnabar mark, used on the active tab border in Cursor and as `--seoul-mark` in Grok Bot.

This package is Mac only. It does not change layout, type, or chat behavior.

## Cursor

The extension is the `cursor` folder. Copy it into Cursor’s extensions directory, then reload.

```bash
rm -rf "$HOME/.cursor/extensions/local.seoul-theme-1.0.0"
mkdir -p "$HOME/.cursor/extensions"
cp -R cursor "$HOME/.cursor/extensions/local.seoul-theme-1.0.0"
```

In Cursor, press `Cmd+Shift+P` and run **Developer: Reload Window**, then **Preferences: Color Theme**, and choose **Seoul Ink**.

To make Ink the default from settings, open `~/Library/Application Support/Cursor/User/settings.json` and set:

```json
{
  "workbench.colorTheme": "Seoul Ink"
}
```

For the light theme, set `workbench.colorTheme` to `Seoul Paper`.

To follow the Mac appearance and keep Ink on dark and Paper on light:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredDarkColorTheme": "Seoul Ink",
  "workbench.preferredLightColorTheme": "Seoul Paper"
}
```

The names must match the labels in `cursor/package.json`. Seoul Ink is listed first.

## Grok Bot

Grok Bot’s own Appearance control is Follow system, Light, or Dark. A custom palette needs [Better Grok Bot](https://github.com/Unravl/better-grok-bot), which loads a `.theme.css` file and does not modify the signed app.

Set Appearance to **Dark** before enabling Seoul Ink, and to **Light** before enabling Seoul Paper. Enable one theme at a time.

```bash
DEST="$HOME/Library/Application Support/BetterGrokBot/themes"
mkdir -p "$DEST"
cp grokbot/seoul-ink.theme.css "$DEST/seoul-ink.theme.css"
cp grokbot/seoul-paper.theme.css "$DEST/seoul-paper.theme.css"
bgb themes enable seoul-ink
bgb themes disable seoul-paper
```

`bgb themes install grokbot/seoul-ink.theme.css` copies the same file. The theme id is the file name without `.theme.css`. Switch to Paper with Appearance set to Light, then `bgb themes enable seoul-paper` and `bgb themes disable seoul-ink`.

## Palette

Contrast is a step above the review palette. The hues stay in the Tokyo Night family.

### Seoul Ink

| Role | Hex |
| --- | --- |
| Page | `#16182a` |
| Sidebar | `#12141e` |
| Panel | `#1b1e34` |
| Text | `#cdd4fa` |
| Secondary | `#b4bce4` |
| Comment | `#96a0cc` |
| Periwinkle | `#8eb4ff` |
| Button | `#3a56a8` |
| Keyword | `#c4a6ff` |
| String | `#aad474` |
| Constant | `#ffab70` |
| Type / link | `#8ad6ff` |
| Warning | `#e8b872` |
| Error | `#ff8aa0` |
| Border | `#515a86` |
| Seoul mark | `#e88978` |

### Seoul Paper

| Role | Hex |
| --- | --- |
| Page | `#f4f6fb` |
| Sidebar | `#d0d6e6` |
| Card | `#ffffff` |
| Text | `#222942` |
| Secondary | `#3c4866` |
| Comment | `#4a556e` |
| Accent / button | `#1e4ea6` |
| Keyword | `#55388c` |
| String | `#2a620a` |
| Constant | `#864612` |
| Type / link | `#0a627c` |
| Warning | `#73480c` |
| Error | `#863646` |
| Border | `#8d97b2` |
| Seoul mark | `#c23e32` |
