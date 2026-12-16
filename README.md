# Bob The Cat

A small ginger pixel cat that lives on your Windows desktop. He naps, stretches, grooms, gets the zoomies, perches on your windows and chases a laser dot. No account, no network.

![Bob's pixel actions](docs/actions-preview.png)

## Run Bob

Extract the portable ZIP and double-click **Bob The Cat.exe**. Keep **Bob The Cat.exe.config** next to it. You need Windows 10 or 11 with .NET Framework 4.8. There's no installer, and Bob doesn't add himself to startup.

Right-click Bob or his tray icon (check the hidden-icons arrow) for the menu.

## Play

| You | Bob |
| --- | --- |
| Click | Waves and meows |
| Stroke up and down over his head or belly | Enjoys a scratch or rub |
| Double click | Jumps and chirps |
| Drag | Moves there and rests |
| Move the cursor nearby | Looks, and may follow for a bit |
| Leave the PC idle | Naps |
| **Cat actions** | Loafs, stretches, hops, runs, grabs a window and more |
| **Toys** | Chases yarn or a laser dot (which can follow your cursor) |

The menu also has size, sounds, pause, nap, click-through, and modes to make him follow you, stay put or calm down. When he hangs from a window that closes or maximizes, he drops.

## Pomodoro

Bob has a focus timer with a floating display. Set your work and break lengths, pick a theme, and place it by Bob or anywhere on screen. He stays calm while you focus and celebrates when a break starts. His speech bubbles can be turned off in **Settings**.

## Privacy

Bob reads window positions so he can climb on them. He never moves or closes your windows or records what's in them. Preferences are saved in `%LOCALAPPDATA%\BobDesktopPet\settings.xml`, with errors in `errors.log` beside them.

## Build

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
.\scripts\test.ps1
.\scripts\test.ps1 -Live -SkipBuild
.\scripts\package.ps1 -SkipBuild
```

It uses the C# compiler that ships with Windows, so no NuGet or SDK. `-Live` opens a real cat for about ten seconds, so run it on a desktop you're sitting at.

## More

- [Architecture](docs/architecture.md)
- [Development and packaging](docs/development.md)
- [Artwork](docs/artwork.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Browser preview](https://Ry0x7.github.io)

## License

MIT for code and original art, CC0 for the meows. See [LICENSE](LICENSE), [CREDITS.md](CREDITS.md) and [AUDIO_CREDITS.md](AUDIO_CREDITS.md).
