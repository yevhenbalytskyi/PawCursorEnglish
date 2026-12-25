# PawCursor 🐾

Bring a little cat to your Windows desktop.  
It follows your mouse, raises a paw and swats when you click, hugs a yarn ball while dragging, and naps when you stop.

**Download Windows x64 (original animation pack)** · [Pure C# independent version](https://github.com/miniongk/PawCursor/releases/latest/download/PawCursor-independent-win-x64.zip) · [All releases](https://github.com/miniongk/PawCursor/releases) · [MIT License](LICENSE)

## Getting started

Supports Windows 10 / 11 x64. Requires .NET Framework 4.8.  
Quit any previous version from the tray, fully extract the zip, then double-click `PawCursor.exe`. Both versions run completely offline and need no admin rights.

- **Original animation pack** – uses Cat Cursor’s animations and motion controller. Keep the two DLLs next to the exe. Requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The program never contacts the original website.
- **Independent version** – pure C# rendering, no WebView2 needed. Motion and appearance are slightly different.

Right-click the cat icon in the notification area to change coat, size and volume.  
In **Action Preview** choose **Demo all three paw swats** to see left / right / both-paw animations.  
Double-click the tray icon (or run the program again) to exit. If you don’t see the icon, expand the hidden icons area of the taskbar.

| Action                        | Cat’s reaction                          |
|-------------------------------|-----------------------------------------|
| Move mouse                    | Walk or run                             |
| Left / right / middle click   | Raise left / right / both paws and swat (sound on impact) |
| Hold left button + drag       | Reach out and hug the yarn ball         |
| Scroll wheel                  | Roll                                    |
| Volume keys                   | Open mouth and meow                     |
| Gentle / rapid side-to-side   | Happy spin / dizzy fall                 |
| Windows busy cursor           | Loading animation above the head        |
| Stop then move again          | Sit → lie down → sleep → wake           |

The animation runs in a non-activating, mouse-through transparent window. The real system cursor still works normally. The yarn ball is only visual feedback and never moves files. You can disable it from the tray menu. Exclusive fullscreen, hidden cursors or custom cursor themes may affect visibility and busy-state detection.

## Sound & privacy

Default volume is 35 % (can be muted). The program only reacts to mouse, volume keys and cursor state. Everything is processed locally — no tracking, no file content reading, no network requests from the animation, no changes to your mouse scheme or startup items.

Preferences are saved in `%LOCALAPPDATA%\PawCursor\options.txt`. The original animation pack also creates a local WebView2 user-data folder in the same place.

## Building & testing locally

Use 64-bit Windows PowerShell or PowerShell 7 in the repo root. The build uses the system .NET Framework C# compiler.

For the original animation pack, first download the WebView2 NuGet package (see original README for the exact link and SHA check), then:

```powershell
.\build.ps1 -Test -SdkPackage ..\microsoft.web.webview2.1.0.4402.50.nupkg
.\bin\PawCursor.exe
