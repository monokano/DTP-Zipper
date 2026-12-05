![DTP Zipper icon](img/icon.png)

[日本語](README.md) | **English**

# DTP Zipper

A desktop app for macOS

## Download

[DTP-Zipper-200.zip](https://github.com/monokano/DTP-Zipper/releases/download/2.0.0/DTP-Zipper-200.zip)
<br>[Release notes](https://github.com/monokano/DTP-Zipper/releases)

## What it does

When a ZIP file made on a Mac is extracted on Windows, the file names can become garbled. DTP Zipper is a utility app that creates ZIP files whose names stay intact on both Windows and Mac.

- It does not create the "__MACOSX" folder, which is unnecessary on Windows.
- Because DTP work relies on linked files, it never renames files automatically, so links don't break.
- Names that could turn into different characters or fail to extract correctly are reported to you instead of being compressed.
- It never modifies the original files or folders.

![Window screenshot](img/window.png)

## How to use

1. Drag and drop a folder or files onto the DTP Zipper window or the app icon.
2. DTP Zipper checks all the names.
	- If there is no problem, it compresses them right away. The ZIP file is created in the same folder as the dropped items.
	- If there is a problem, the "Name Check" window opens. Fix the names in the Finder and click "Check Again".

For details, choose "DTP Zipper Help" from DTP Zipper's Help menu.

## Requirements

macOS 13.5 Ventura or later (Universal Binary)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
