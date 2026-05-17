# Browser OCR – README

## 📌 Overview

**Browser OCR** is a lightweight, privacy-focused web application that extracts text from **images** and **PDF files** directly inside the browser using **Tesseract.js** and **PDF.js**.
No files are uploaded to any server — all OCR processing happens locally on the user's device. 

---

## ✨ Features

* 📄 Extract text from:

  * Images (`JPG`, `PNG`, etc.)
  * PDF documents
* 🌐 Multiple OCR languages:

  * English
  * Hindi
  * French
  * Spanish
  * German
  * Chinese
* 🧠 OCR presets for:

  * Scanned documents
  * Screenshots/UI
  * Handwritten notes
  * Camera photos
* ⚡ Smart image downscaling for faster processing
* 📋 Copy extracted text instantly
* ⬇ Download OCR result as `.txt`
* 🔒 Fully client-side processing
* 📱 Responsive Bootstrap UI
* ⌨ Keyboard shortcuts support

---

## 🛠 Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* Bootstrap 5
* Tesseract.js
* PDF.js

---

## 📂 Project Structure

```bash
Browser-OCR/
│
├── index.html
├── README.md
└── assets/
```

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/browser-ocr.git
```

### 2. Open the Project

Simply open `index.html` in your browser.

OR use a local server:

```bash
npx serve
```

---

## 📸 Usage

1. Upload image(s) or PDF(s)
2. Select OCR language
3. Choose OCR preset
4. Click **Extract Text**
5. Copy or download the extracted result

---

## ⌨ Keyboard Shortcuts

| Shortcut   | Action              |
| ---------- | ------------------- |
| `Enter`    | Start OCR           |
| `Escape`   | Cancel OCR          |
| `Ctrl + C` | Copy extracted text |

---

## 🔒 Privacy

This application performs all OCR operations directly in the browser.

* ❌ No file uploads
* ❌ No tracking
* ❌ No external storage
* ✅ 100% local processing

---

## 📄 PDF Support

The app first attempts to extract embedded text from PDFs using PDF.js.
If no readable text exists, it automatically falls back to OCR page rendering.

---

## 📈 Future Improvements

* Drag & drop upload
* Dark mode
* OCR confidence scores
* Search within extracted text
* Export to PDF/DOCX
* Batch ZIP downloads

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed by **Ronak Prajapat** 🚀
