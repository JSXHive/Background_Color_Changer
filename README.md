# 🎨 Background Color Changer

A simple and interactive React app built using **Vite** that allows users to change the background color of the screen with a single click.
This project is perfect for practicing React state management using the **useState** hook.

---

## 🚀 Features

* Change background color with one click
* Smooth color transitions
* Built using React + Vite
* Minimal, fast, and responsive UI
* Styled with Tailwind CSS

---

## 🛠️ Tech Stack

* **React**
* **Vite**
* **JavaScript (ES6+)**
* **Tailwind CSS**

---

## 📦 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/SharvariKarmalkar/Background_Color_Changer.git
```

### 2. Move into the project folder

```bash
cd Background_Color_Changer
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

---

## 📁 Project Structure

```
│── index.html
│── package.json
│── vite.config.js
│── eslint.config.js
│── .gitignore
│── public/
│   └── vite.svg (optional)
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── index.css
```

---

## 🎯 How It Works

The app uses the **useState** hook to store the current background color.
Each button updates the state → React automatically refreshes the UI.

```jsx
const [color, setColor] = useState("white");
```

---

## 📜 License

This project is open-source and free to use.

---

