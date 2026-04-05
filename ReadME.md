
---

# 🎧 Audio Visualizer (Three.js)

An interactive **3D audio visualization web app** that transforms sound into dynamic, real-time visuals using **JavaScript** and **Three.js**.

Users can upload any audio file and watch it come alive through animated 3D shapes and wave distortions.

---

## 🚀 Features

* 🎵 Upload and play any audio file
* 🌊 Real-time audio frequency analysis
* 🔮 Dynamic 3D visualizations using Three.js
* ⚡ Smooth animations synced with bass and treble
* 🎨 Responsive and visually appealing UI

---

## 🛠️ Tech Stack

* **HTML5** – Structure
* **CSS3** – Styling and layout
* **JavaScript (ES6)** – Logic and audio processing
* **Three.js** – 3D rendering
* **Web Audio API** – Audio analysis
* **Simplex Noise** – Organic animation effects

---

## 📂 Project Structure

```
├── index.html      # Main HTML file
├── style.css       # Styling and UI design
├── script.js       # Audio processing and 3D visualization logic
```

---

## ⚙️ How It Works

1. User uploads an audio file
2. The **Web Audio API** processes sound frequencies
3. Frequency data is split into:

   * Lower frequencies (bass)
   * Upper frequencies (treble)
4. Data is passed into the 3D engine
5. Objects react dynamically:

   * Sphere deforms with bass
   * Ground waves react to treble
6. Continuous animation loop renders visuals in real-time

---

## ▶️ How to Run

1. Download or clone the repository
2. Open `index.html` in your browser
3. Upload an audio file
4. Enjoy the visualization 🎶

---

## 📸 Preview

* Animated 3D sphere reacting to music
* Dual wave planes simulating audio distortion
* Rotating scene with lighting effects

---

## 💡 Future Improvements

* Add multiple visualization modes
* Support live microphone input
* Add color themes and controls
* Performance optimization for mobile

---

## 📜 License

This project is open-source and free to use for learning and development purposes.

---