# Waraq PDF

**A small, offline, open-source PDF editor with full Arabic and English support.**
Windows · macOS · Linux

By **NSR Information Systems** · [WWW.NSR.IS](https://www.nsr.is)

Waraq edits, fills, signs and reads PDF files on your own computer. There is no account, and your documents are never uploaded. Arabic is a first-class language: letters join correctly, mixed Arabic and English lines keep their order, and search ignores vowel marks and hamza variants.

## Features

- **Edit:** change existing text line by line; add text, pictures, shapes, drawings and watermarks; permanently remove private content.
- **Organise:** merge, reorder, rotate, duplicate, delete and extract pages; add page numbers, including ١٢٣; open several files in tabs.
- **Fill and build forms:** text boxes, text areas, drop-down lists, tick boxes, dates, numbers and signature boxes. Start from a template, find blanks automatically, or redesign an existing form.
- **Sign:** draw, type or photograph a signature, or sign with a digital certificate (PKCS#12) and check signatures.
- **Read scans:** offline OCR for Arabic and English. Scanned text becomes searchable, copyable and editable.
- **Review:** comments with replies, highlights, stamps, and a clean copy without comments.
- **Save:** optional compression for photos and scans, password protection (AES), 300 dpi printing and picture export.
- **Comfort:** dark mode, English and Arabic interface, recovery of unsaved work.

## Install

| System | What to do |
|---|---|
| Windows 10/11 | Unzip and run `WaraqPDF.exe`. If SmartScreen appears: **More info → Run anyway**. |
| macOS 14+ | Unzip, move **Waraq PDF** to Applications and open it. The first time: **System Settings → Privacy & Security → Open Anyway**. |
| Ubuntu/Debian | `sudo apt install ./waraq-pdf_amd64.deb` |
| Other Linux | Unpack the `.tar.gz` and run `./install.sh`. Needs `webkit2gtk-4.1` and `zenity`. |

The warnings appear because the app is not signed with a paid Microsoft or Apple developer certificate.
To open PDFs by double-click, make Waraq the default PDF app (Windows and Linux).

> **Status:** tested on Linux. The Windows and macOS builds have not been tested yet; reports are welcome.

## Known limits

- Edited text uses the app's own fonts, so it can look slightly different from the original.
- OCR can misread names, numbers, blurred pages and handwriting. Check the result.
- Changing a signed file removes its digital signature, and a file carries one digital signature at a time.
- A certificate created in the app shows as "not verified" to others. Official use needs one from a licensed provider.

## Translate the app

1. **More → Language → Export for translation** saves a JSON file.
2. Write each translation between the quotes after `"translation"`.
3. **Open a language file** reads it back in.

## Build from source

Go 1.27+ is enough. The Go libraries are in `vendor/` and the built interface is in `ui/dist/`.

    go build -trimpath -ldflags "-s -w" -o waraq .       # add -H windowsgui inside the quotes on Windows

Set `CGO_ENABLED=0` when building for another system. Run `go mod tidy && go mod vendor` only when you want to update the libraries.

To change the interface, edit `ui/src/`, then run `cd ui && npm install && sh build.sh` before building.

| Path | What it does |
|---|---|
| `main.go`, `window_*.go` | Native window, file dialogs, local server |
| `sign.go` | Certificates and digital signatures |
| `ui/src/engine.js` | PDF engine |
| `ui/src/text.js` | Arabic shaping and fonts |
| `ui/src/app.js`, `app.css`, `i18n.js` | Interface, style, wording |

Built with Go, PDFium, HarfBuzz, pdf-lib and Tesseract. Licences are in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Contributing

Bug reports, translations and pull requests are welcome. For a bug, please include your system, the app version (**More → About**) and the steps to repeat it. Do not attach private documents.

## Privacy

The app talks to its own window through a server on `127.0.0.1`, protected by a random key created at each start. Settings, saved signatures and recovery copies stay in the `WaraqPDF` folder of your user configuration directory.

## License

Waraq PDF is released under the [MIT License](LICENSE). The libraries and fonts it includes keep their own licences, listed in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

© 2027 NSR Information Systems · [WWW.NSR.IS](https://www.nsr.is)
