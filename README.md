# Ash

A pure-black theme with the syntax and ANSI colors from the original Alacritty-inspired Ash palette.
See [palette.md](palette.md).

| Port | Folder | Install |
|---|---|---|
| VS Code | `vscode/` | `pwsh ./vscode/install.ps1` (Windows) or `./vscode/install.sh` (Linux), reload VS Code, select **Ash** |
| Zed | `zed/ash.json` | copy to `~/.config/zed/themes/` on Linux/macOS or `%APPDATA%\Zed\themes\` on Windows, then select **Ash** in the theme selector |
| Helium | `helium/` | open `helium://extensions/`, enable **Developer mode**, then **Load unpacked** and select `helium/` |
| T3 Code | `t3-code/ash.json` | publish the JSON as a custom theme with the T3 Code theme tool and choose dark appearance |
| Brave / Chromium | `brave/` | `brave://extensions` -> Developer mode -> **Load unpacked** -> `brave/` |
| Firefox | `firefox/` | `about:debugging` -> This Firefox -> **Load Temporary Add-on** -> `firefox/manifest.json` |
| Discord (Vencord) | `discord/quickcss.css` | paste into Vencord -> Custom CSS |
| File Pilot | `filepilot/Ash.json` | merge the **Ash** entry into `Colors` in `FPilot-Config.json`, then select **Ash** |
| rustyfiles | `rustyfiles/Ash/` | copy to `%APPDATA%\rustyfiles\themes\`, then Settings > Appearance: Theme folder **Ash**, Theme **Black** |
| Limusic | `limusic/matugen.css` | copy to `%APPDATA%\limusic\matugen.css`, then Settings > Appearance > turn on **Wallpaper palette** |
| ZapFast | `zapfast/Ash.json` | copy to `%APPDATA%\paolino\zapfast\config\themes\`, run `zapfast reload-themes`, select **Ash** |

In Helium, right-click the tab strip or window frame and choose **Browser layout → Vertical**. The same theme covers both tab layouts. The browser controls which surfaces a theme can change.

### File Pilot

Close File Pilot and back up `%APPDATA%\Voidstar\FilePilot\FPilot-Config.json`. Copy the `"Ash"` entry from [filepilot/Ash.json](filepilot/Ash.json) into the config's `"Colors"` object alongside any existing schemes. Set `"Options.ColorScheme"` to `"Ash"` and `"Options.SystemColorScheme"` to `false`, then reopen File Pilot.

With IosevkaTerm Nerd Font Mono installed, set `"FontName"` and `"InspectorFontName"` inside `"Options"` to `"IosevkaTermNerdFontMono-Regular.ttf"` to use the Ash font in the interface and Inspector.

Windows Terminal, Alacritty, Kitty, Zellij, Rofi, and Cinnamon ports live in my
[dotfiles](https://github.com/zelkru/dots). Their install scripts clone this repo and set up the VS Code
theme on Linux, and the Zed, rustyfiles and Limusic themes on Windows.
Discord client mods go against Discord's terms of service; use at your own risk.
