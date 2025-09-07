# Ubuntu Image Fetcher

A Python tool for **mindfully collecting images from the web**, inspired by Ubuntu principles of community and respect.  

This program allows you to:
- Fetch one or more images from the internet.  
- Save them locally in a `Fetched_Images` folder.  
- Prevent duplicate downloads.  
- Skip unsafe or invalid files by checking HTTP headers.  
- Apply precautions when downloading from unknown sources (e.g., file size limits, content type checks).  

---

## ✨ Features
- ✅ Download **multiple URLs at once**.  
- ✅ **Precautions** against unsafe files (only accepts `image/*` content types).  
- ✅ Skips **large files** (> 10 MB).  
- ✅ **Prevents duplicates** by checking if the file already exists.  
- ✅ Friendly terminal messages with Ubuntu’s spirit of sharing.  

---

## 📂 Project Structure
```
ubuntu_image_fetcher.py   # Main program
README.md                 # Documentation
Fetched_Images/           # Folder where images are saved
```

---

## 🛠️ Requirements
Make sure you have **Python 3.x** installed and install the `requests` library:

```bash
pip install requests
```

---

## ▶️ Usage
1. Run the program:

```bash
python ubuntu_image_fetcher.py
```

2. Enter one or more image URLs, separated by spaces. Example:

```
Please enter one or more image URLs (separated by spaces): 
https://example.com/ubuntu-wallpaper.jpg https://picsum.photos/200
```

3. Example output:

```
Welcome to the Ubuntu Image Fetcher
A tool for mindfully collecting images from the web

✓ Successfully fetched: ubuntu-wallpaper.jpg
✓ Image saved to Fetched_Images/ubuntu-wallpaper.jpg
✗ Skipped duplicate: ubuntu-wallpaper.jpg
✗ Skipped: https://example.com/not-an-image (not an image)

Connection strengthened. Community enriched.
```

---

## 🔒 Safety Precautions
- Limits downloads to **image files only** (`Content-Type: image/*`).  
- Rejects files larger than **10 MB**.  
- Uses **timeouts** to prevent hanging requests.  
- Skips duplicate images to save space.  

---

## 🤝 Ubuntu Principles
This project reflects Ubuntu’s values:  
- **Connection strengthened** — by sharing knowledge.  
- **Community enriched** — by mindfully using technology.  
