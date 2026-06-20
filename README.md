# mdConvertor

Native desktop app for converting PDF, Word, Excel, PowerPoint, images, audio, YouTube URLs, ZIP, EPub and more into clean Markdown.

Built with MarkItDown, PyWebView and Flask.

## Download

Download the latest release from GitHub Releases:

- macOS: `mdConvertor-x.x.x-macOS.dmg`
- Windows: `mdConvertor-Setup-x.x.x.exe`

[Open latest release](https://github.com/umuxt/mdConvertor/releases/latest)

## Install

### macOS

1. Download the latest `.dmg`.
2. Open the disk image and drag **mdConvertor** into **Applications**.
3. On first launch, if macOS blocks the app, right-click `mdConvertor.app` and choose **Open**.

If macOS still reports the app as damaged or blocked, run:

```bash
xattr -cr /Applications/mdConvertor.app
```

### Windows

1. Download the latest `mdConvertor-Setup-x.x.x.exe`.
2. Run the installer.
3. Open **mdConvertor** from the Start Menu or desktop shortcut.

If you are using an older ZIP build and Windows shows a `Python.Runtime.Loader.Initialize` error, delete the extracted folder, right-click the ZIP, open **Properties**, choose **Unblock**, then extract it again. You can also open PowerShell inside the extracted folder and run:

```powershell
Get-ChildItem -Recurse | Unblock-File
```

## Features

| Feature | Details |
| --- | --- |
| Multi-file drop | Drop multiple files and convert them in a batch |
| YouTube and URLs | Extract titles, descriptions and transcript content |
| Split view | Raw Markdown and live rendered preview |
| AI image descriptions | Extract images from PDFs and generate descriptions with custom language choice |
| Save to Downloads | Saves converted Markdown files to `~/Downloads` |
| Native window | Desktop app experience without a browser tab |

## Supported Formats

`PDF` · `DOCX` · `PPTX` · `XLSX` · `XLS` · `CSV` · `JSON` · `HTML` · `PNG/JPG` · `MP3/WAV` · `EPub` · `Outlook .msg` · `ZIP` · `Jupyter .ipynb` · `YouTube URL` · `Wikipedia` · `RSS`

## Platform Support

| Platform | Support |
| --- | --- |
| macOS Apple Silicon and Intel | Native `.dmg` available |
| Windows x64 | Installer `.exe` available |
| Linux | Planned |

## License

MIT
