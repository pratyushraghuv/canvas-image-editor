# 🖼️ Browser Image Editor

A lightweight browser-based image editor built using **HTML, CSS, and JavaScript**.  
This project allows users to upload an image, apply real-time filters, use presets, and download the edited result — all without any external libraries.

---

## 🚀 Features

- 📂 Upload image from local system
- 🎚️ Adjust filters dynamically:
  - Brightness
  - Contrast
  - Saturation
  - Hue Rotation
  - Blur
  - Grayscale
  - Sepia
  - Opacity
  - Invert
- 🎨 Predefined filter presets (Vintage, Noir, Cyberpunk, etc.)
- 🔄 Reset filters to default
- 💾 Download edited image
- ⚡ Real-time preview using HTML Canvas

---

## 🛠️ Tech Stack

- **HTML5**
- **CSS3 (Custom + Theme-based styling)**
- **Vanilla JavaScript**
- **Canvas API**

---

## 📁 Project Structure
├── index.html
├── style.css
├── theme.css
├── script.js


---

## ⚙️ How It Works

- Image is loaded using `URL.createObjectURL()`
- Rendered on `<canvas>`
- Filters applied using `canvasContext.filter`
- Presets dynamically update filter values
- Final image exported using `canvas.toDataURL()`

---

## 💡 Future Improvements

- Add crop & resize functionality
- Drag & drop image upload
- Undo/Redo feature
- Mobile responsiveness improvements
- Save filter presets

---

## 🧠 What I Learned

- Working with **Canvas API**
- Dynamic DOM manipulation
- Handling file inputs in browser
- Applying real-time image processing
- Managing state in vanilla JS

---

## 🧑‍💻 Author

- Name: Pratyush Raghuvanshi 
- GitHub: https://github.com/pratyushraghuv

---

## ⭐ Contribute

If you'd like to improve this project, feel free to fork and submit a pull request!

---

## 📜 License

This project is open-source and free to use.