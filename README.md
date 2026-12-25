Color Boost

A Windows program that makes comics look better on the Kindle Colorsoft. It boosts color, sharpens the art, fills the screen, and saves files ready for Send to Kindle.
Features

Color, Crispness and Contrast sliders with a before/after preview you can zoom
Fills the screen: trims blank edges and fits pages to the Colorsoft's 1272 × 1696 display
Splits double pages into two full-size pages
Black between panels: turns the white page behind panels black, and leaves speech bubbles, captions and white art alone
Batch conversion for whole folders, skipping comics already done with the same settings
Author box to set the author on every comic at once
Sorted output: `Boosted comics\Author\Comic title\`
Stays under 200 MB a file, the Send to Kindle limit, by compressing only when needed
Right-to-left mode for manga, and light and dark themes
Your original files are never changed.

Formats
Reads	Writes
CBZ, CBR, CB7, ZIP, RAR, 7Z, EPUB	EPUB, PDF
DRM-protected books aren't supported, and PDFs can't be used as input.
Install
Download `ColorBoost.zip` from the latest release.
Unzip it anywhere and open `ColorBoost.exe`. There is nothing to install.
It needs 64-bit Windows 10 or 11. The program isn't signed, so Windows may show a warning. Click More info, then Run anyway.

Use
Add comics or a folder, or drag them onto the window.
Move the sliders and check the preview.
Press Make test book and send that one file to your Kindle. It shows the same page at several color levels.
Pick your setting and press Convert.
Upload the new files at amazon.com/sendtokindle.

Tips
If your Kindle adds margins to EPUBs, switch to Save as PDF.
If black gaps look wrong on a comic, untick Black between panels.
Text pages on open white stay white so the lettering is readable.
To uninstall, delete the program and the `ColorBoost` folder in `%APPDATA%`.
Build from source
The program is written in Go, with C libraries for RAR and 7Z. It's built on Ubuntu 24.04, and WSL on Windows should work too. You need Go 1.22 or newer.
```bash
./build-deps.sh   # once: builds the archive libraries, takes a few minutes
./build.sh        # makes ColorBoost.exe
```

File	What it does
`main_windows.go`, `theme_windows.go`, `slider_windows.go`	The window
`layout.go`	Fits, splits and stretches pages
`gutter.go`	Finds the page behind panels and turns it black
`image.go`	Color, contrast and sharpening
`book.go`, `epubin.go`, `pdf.go`	Reads comics, writes EPUB and PDF
`names.go`	Authors, titles and folders

License
Color Boost is released under the MIT License. It includes other people's code under their own licenses, listed in THIRD_PARTY_LICENSES.txt. The UnRAR code may not be used to make a RAR-compatible archiver.
Not affiliated with or endorsed by Amazon. Kindle and Kindle Colorsoft are trademarks of Amazon.

<img width="716" height="422" alt="Screenshot 2026-12-25 112510" src="https://github.com/user-attachments/assets/dbda39a5-19b2-4939-bdae-e2fe651ef030" />
