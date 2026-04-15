# File Content Searcher

A lightweight, cross-platform desktop application for searching text content within PDF and Word (`.docx`) files. Built with NeutralinoJS and styled with the nostalgic charm of Windows 98.

![GUI](img.png "GUI")
![GUI2](img2.png "GUI2")

-----

## What It Does

This tool allows you to select a directory on your computer and search for a specific string of text inside all the `.docx` and `.pdf` files within that directory, including all its subfolders. It's designed to find content that standard file system searches can't see.

A key feature is its **OCR (Optical Character Recognition) fallback**. If a PDF file contains no selectable text (meaning it's likely a scanned document or an image), the application will automatically perform OCR to "read" the text from the image, ensuring a comprehensive search.

-----

## Features

* **Deep Content Search:** Searches the actual text content of `.docx` and `.pdf` files, not just the file names.
* **Recursive Scanning:** Scans all subdirectories within the selected folder.
* **OCR Fallback:** Automatically uses Tesseract.js to perform OCR on image-based PDFs, so you don't miss results from scanned documents.
* **Retro UI:** A simple and fun user interface styled with `98.css` for a classic Windows 98 look.
* **Real-time Progress:** A progress bar and status updates show you how many files have been scanned and how many matches have been found.
* **Interactive Results:** The results table shows all matching files. A "Show" button for each result will open the file's location directly in your system's file explorer.
* **Lightweight:** Built with NeutralinoJS, resulting in a small application size and low memory usage compared to Electron-based alternatives.
* **Localization:** Only Slovak language is supported, feel free to use AI to translate the UI texts.

-----

## Technology Stack

* **Framework:** [NeutralinoJS](https://neutralino.js.org/)
* **Styling:** [98.css](https://jdan.github.io/98.css/)
* **PDF Parsing:** [pdf.js](https://mozilla.github.io/pdf.js/)
* **DOCX Parsing:** [mammoth.js](https://www.google.com/search?q=https://github.com/mwilliamson/mammoth.js)
* **OCR Engine:** [Tesseract.js](https://tesseract.projectnaptha.com/)

-----

## Getting Started

To run the application locally, you'll need Node.js and npm installed.

### 1\. Install the NeutralinoJS CLI

Open your terminal or command prompt and run the following command to install the NeutralinoJS command-line tool globally:

```bash
npm install -g @neutralinojs/neu
```

### 2\. Clone the Repository

Clone this project's repository to your local machine.

```bash
git clone https://github.com/ra1g-eu/stringsearch.git
cd stringsearch
```

### 3\. Run the Application

With the NeutralinoJS CLI installed, you can run the application in developer mode:

```bash
neu update --latest
neu run
```

-----

## Building the Application

You can build a standalone, distributable executable for Windows, macOS, or Linux.

### Build Command

Run the following command in the project's root directory:

```bash
neu build --release
```

The compiled application and its resources will be available in the `dist` directory.

-----

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.