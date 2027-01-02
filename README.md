# Dawat PDF

**English** · [العربية](README.ar.md)

**A small, offline, open-source PDF editor with full Arabic and English support.**
Windows · macOS · Linux

By **NSR Information Systems** · [WWW.NSR.IS](https://www.nsr.is)

*Dawat* (الدَّواة) is the Arabic word for an inkwell. The app edits, fills, signs and reads PDF files on your own computer. There is no account, and your documents are never uploaded. Arabic is a first-class language: letters join correctly, mixed Arabic and English lines keep their order, and search ignores vowel marks and hamza variants.

## Features

- **Edit:** change existing text line by line; add text, pictures, shapes, drawings and watermarks; permanently remove private content.
- **Write in many languages:** Arabic, English, French, Spanish, Persian and Urdu work out of the box. For Russian, Greek, Turkish, Hebrew, Hindi, Thai, Chinese, Japanese, Korean and others, Dawat finds a suitable font on your computer and puts only the letters used into the PDF.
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
| Windows 10/11 | Unzip and run `DawatPDF.exe`. If SmartScreen appears: **More info → Run anyway**. |
| macOS 14+ | Unzip, move **Dawat PDF** to Applications and open it. The first time: **System Settings → Privacy & Security → Open Anyway**. |
| Ubuntu/Debian | `sudo apt install ./dawat-pdf_amd64.deb` |
| Other Linux | Unpack the `.tar.gz` and run `./install.sh`. Needs `webkit2gtk-4.1` and `zenity`. |

The warnings appear because the app is not signed with a paid Microsoft or Apple developer certificate.
To open PDFs by double-click, make Dawat PDF the default PDF app (Windows and Linux).

> **Status:** tested on Linux. The Windows build has only been checked under Wine, without its own window, and the macOS build has not been run yet; reports are welcome.

## Known limits

- Languages beyond the built-in fonts need a font for that language on the computer. Windows and macOS include most of them; on Linux, install one such as `fonts-noto-core` or `fonts-noto-cjk`. Fonts whose licence forbids embedding are skipped.
- In files made by other programs, a few words in Hindi, Tamil, Thai, Burmese or Khmer can be read with repeated or misplaced signs. Check the line before you edit it.
- Edited text uses the app's own fonts, so it can look slightly different from the original.
- Text typed in the Ruqaa font looks right, but «لا» can come out in the wrong order when it is copied or searched.
- OCR can misread names, numbers, blurred pages and handwriting. Check the result.
- Changing a signed file removes its digital signature, and a file carries one digital signature at a time.
- A certificate created in the app shows as "not verified" to others. Official use needs one from a licensed provider.

## Translate the app

1. **More → Language → Export for translation** saves a JSON file.
2. Write each translation between the quotes after `"translation"`.
3. **Open a language file** reads it back in.

## Technology

Every library and font included in Dawat is open source, with one exception in the Windows version: `WebView2Loader.dll`, a small Microsoft file that starts the system web view. Its licence allows free redistribution, but Microsoft does not publish its source. The interface is plain HTML, CSS and JavaScript with no framework, shown in the web view that the system already has, so no browser is bundled.

**Languages and platform**

| Technology | Used for | Licence |
|---|---|---|
| [Go](https://go.dev) | The desktop app: window, files, local server, signing | BSD-3-Clause |
| HTML, CSS, JavaScript | The interface | – |
| WebAssembly | Runs PDFium, HarfBuzz and Tesseract at near-native speed | – |
| WebView2 (Windows), WKWebView (macOS), WebKitGTK (Linux) | Shows the interface. Part of the system, not included in the app | Set by each system |

**PDF, text and OCR**

| Library | Used for | Licence |
|---|---|---|
| [PDFium](https://pdfium.googlesource.com/pdfium/) through [@embedpdf/pdfium](https://github.com/embedpdf/embed-pdf-viewer) | Displaying pages and reading and editing their content | BSD-3-Clause / Apache-2.0, MIT |
| [pdf-lib](https://github.com/Hopding/pdf-lib) | Building and saving PDF files and forms | MIT |
| [HarfBuzz](https://github.com/harfbuzz/harfbuzz) through [harfbuzzjs](https://github.com/harfbuzz/harfbuzzjs) | Joining Arabic letters and embedding fonts | Old MIT, MIT |
| [bidi-js](https://github.com/lojjic/bidi-js) | Ordering mixed Arabic and English lines | MIT |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) through [tesseract.js](https://github.com/naptha/tesseract.js) | Offline OCR for Arabic and English (includes [Leptonica](http://www.leptonica.org)) | Apache-2.0, BSD-2-Clause |
| [pako](https://github.com/nodeca/pako) | Compression | MIT and Zlib |

**Desktop and signing (Go)**

| Library | Used for | Licence |
|---|---|---|
| [webview](https://github.com/webview/webview) through [go-webview](https://github.com/abemedia/go-webview), [purego](https://github.com/ebitengine/purego) | Window on macOS and Linux | MIT, MIT, Apache-2.0 |
| [go-webview2](https://github.com/jchv/go-webview2), [go-winloader](https://github.com/jchv/go-winloader) | Window on Windows | MIT, ISC |
| `WebView2Loader.dll` (Microsoft) | Starts the web view on Windows. Source not published | BSD-3-Clause |
| [zenity](https://github.com/ncruces/zenity) | File dialogs | MIT |
| [pkcs7](https://github.com/digitorus/pkcs7), [go-pkcs12](https://github.com/SSLMate/go-pkcs12) | Digital signatures and certificates | MIT, BSD-3-Clause |
| [golang.org/x](https://pkg.go.dev/golang.org/x) (crypto, image, sys) | Supporting libraries | BSD-3-Clause |

**Design and build**

| Project | Used for | Licence |
|---|---|---|
| [Lucide](https://lucide.dev) | Icons | ISC |
| IBM Plex Sans Arabic, Amiri, Tajawal, Aref Ruqaa, Great Vibes | Interface, document and signature fonts | OFL-1.1 |
| [esbuild](https://esbuild.github.io) | Bundling the interface. Needed only to build it | MIT |

The full licence texts are in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Build from source

Go 1.27+ is enough. The Go libraries are in `vendor/` and the built interface is in `ui/dist/`.

    go build -trimpath -ldflags "-s -w" -o dawat .       # add -H windowsgui inside the quotes on Windows

Set `CGO_ENABLED=0` when building for another system. Run `go mod tidy && go mod vendor` only when you want to update the libraries.

To change the interface, edit `ui/src/`, then run `cd ui && npm install && npm run build` before building.

| Path | What it does |
|---|---|
| `main.go`, `window_*.go` | Native window, file dialogs, local server |
| `sign.go` | Certificates and digital signatures |
| `fonts.go` | Finds fonts of this computer for other languages |
| `seal*.go` | Encryption of saved signatures and recovery copies |
| `ui/src/engine.js` | PDF engine |
| `ui/src/text.js` | Arabic shaping and fonts |
| `ui/src/app.js`, `app.css`, `i18n.js` | Interface, style, wording |
| `scripts/package.sh` | Builds the packages for all systems |

Run the tests with `go test .` and `cd ui && npm install && npm test`.

## Contributing

Bug reports, translations and pull requests are welcome. For a bug, please include your system, the app version (**More → About**) and the steps to repeat it. Do not attach private documents.

## Privacy

The app talks to its own window through a server on `127.0.0.1`, protected by a random key created at each start. Everything it keeps stays in the `DawatPDF` folder of your user configuration directory:

| Saved item | Encrypted |
|---|---|
| Saved signatures, recovery copies of unsaved work | Yes, AES-256-GCM |
| Settings, added languages, list of recent files | No |

The encryption key is kept by your system: DPAPI on Windows, Keychain on macOS, and GNOME Keyring or KWallet on Linux (through `secret-tool`, from the package `libsecret-tools`). If the system has no such store, the key is saved in a file that only your user account can read, which is weaker protection. Encryption protects these files when they are copied to another computer or account. It does not protect them from programs running under your own account.

## License

Dawat PDF is open source under the [MIT License](LICENSE). The libraries and fonts it includes keep their own licences, listed in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

---

© 2027 NSR Information Systems · [WWW.NSR.IS](https://www.nsr.is)
