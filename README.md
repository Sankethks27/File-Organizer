<div align="center">

# 📁 File Organizer

### A simple Python script to organize and rename JPG images automatically

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![No Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library-brightgreen?style=for-the-badge)

</div>

## 📖 Overview

**File Organizer** is a lightweight Python automation project that keeps JPG images tidy. It scans the **current working directory**, identifies files ending in `.jpg`, creates an `images` folder if needed, and moves the matching files into it with sequential names such as `photo-1.jpg` and `photo-2.jpg`.

The project demonstrates practical file handling using Python's built-in `os` module.

## ✨ Features

- 🔎 **JPG detection:** Finds files with names ending in `.jpg` in the current working directory.
- 📂 **Automatic folder creation:** Creates an `images` folder if one doesn't exist.
- 🗂️ **File organization:** Moves matching JPG files into `images/`.
- ✏️ **Sequential renaming:** Renames matching files to `photo-1.jpg`, `photo-2.jpg`, and so on.
- 🐍 **No third-party dependencies:** Uses Python's standard library.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Module:** `os` (standard library)

## 📁 Project Structure

```text
File-Organizer/
├── README.md
└── file_organizer/
    ├── main.py
    ├── 3.txt
    └── images/
```

> `images/` is the output directory for organized JPG files. Its contents depend on the files you process.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/File-Organizer.git
cd File-Organizer/file_organizer
```

### 2. Add JPG files

Place the `.jpg` images you want to organize in the `file_organizer` directory, alongside `main.py`.

### 3. Run the script

```bash
python main.py
```

On systems where Python 3 is invoked with `python3`, use:

```bash
python3 main.py
```

The script will create the `images` folder if necessary and move and rename the matching JPG files.

## 🔄 How It Works

1. `os.listdir()` lists entries in the current working directory.
2. `arrange_files(files, ".jpg")` filters entries whose names end with `.jpg`.
3. `os.path.exists()` checks whether the `images` folder exists.
4. `os.mkdir()` creates that folder if needed.
5. `os.rename()` moves and renames each matching file to `images/photo-N.jpg`.

### Example

**Before running:**

```text
file_organizer/
├── main.py
├── sunset.jpg
├── landscape.jpg
└── notes.txt
```

**After running (illustrative):**

```text
file_organizer/
├── main.py
├── notes.txt
└── images/
    ├── photo-1.jpg
    └── photo-2.jpg
```

> The numbering follows the order returned by `os.listdir()`, which is not guaranteed to be alphabetical.

## ⚠️ Important Notes

- The script currently processes **lowercase `.jpg` filenames only**; `.JPG`, `.jpeg`, PNG, PDF, and other formats are not included.
- It operates on the **current working directory**, not a folder chosen interactively.
- Existing destination files such as `images/photo-1.jpg` may be **overwritten on some operating systems**, so test it on copies of your files first.
- Files are **moved and renamed**, not copied; the current script has no undo feature.
- The script does not recursively scan subdirectories.

## 🔮 Possible Future Improvements

- Support additional image and document formats.
- Allow users to select a target directory.
- Add collision-safe filenames to prevent overwriting.
- Introduce a graphical user interface.
- Add logging and an undo option.

## 👨‍💻 Author

**[Sankethks27](https://github.com/Sankethks27)**

**Repository:** [File-Organizer](https://github.com/Sankethks27/File-Organizer)

---

<div align="center">

If you find this project useful, consider giving it a ⭐ on GitHub!

</div>

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
