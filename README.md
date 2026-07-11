# 🎴 Animated Character Card Slider

An interactive and animated card slider built using **HTML**, **CSS**, **JavaScript**, and **jQuery**. The project showcases a collection of character cards with smooth horizontal transitions and expandable content, making it ideal for portfolios, galleries, or product showcases.

## ✨ Features

- 🎞️ Smooth horizontal sliding animation
- 🎨 Responsive card-based layout
- 🖼️ Character image support
- 📖 Expandable "Read More" content
- ⬅️➡️ Previous and Next navigation buttons
- ⚡ Lightweight implementation using HTML, CSS, JavaScript, and jQuery

---

## 📂 Project Structure

```
.
├── index.html          # Main HTML file
├── index.css           # Styling and animations
├── index.js            # Slider functionality
├── README.md
└── public/
    ├── stitch.png
    ├── rapunzel.png
    ├── rapunzel alone.png
    ├── bugs.png
    ├── moana.png
    └── princess.png
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/card-slider.git
```

### 2. Navigate to the project

```bash
cd card-slider
```

### 3. Open the project

Simply open **index.html** in your browser.

No build tools or installation are required.

---

## 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- jQuery 3.6

---

## 🎮 How It Works

Each card contains:

- Character image
- Character name
- Movie title
- Description
- "Read More" button

Navigation buttons move the slider horizontally by translating the card container, creating a smooth carousel-like animation.

---

## 📱 Responsive Design

The slider is designed to adapt to different screen sizes. Cards automatically maintain their layout while allowing smooth navigation across devices.

---

## 📸 Preview

The slider includes several sample characters such as:

- Stitch
- Rapunzel
- Bugs Bunny
- Moana
- Fiona

You can easily replace these with your own content by editing the HTML and updating the images inside the `public/` folder.

---

## 🎨 Customization

### Add a New Card

Duplicate an existing card:

```html
<div class="card" data-index="6">
    <div class="cardimgContainer">
        <img src="./public/image.png" alt="Character">
    </div>

    <div class="cardItems">
        <h2>Character Name</h2>
        <p>Movie: <span>Movie Name</span></p>

        <p class="card-description">
            Description goes here...
        </p>

        <button class="cardbutton">
            Read More >
        </button>
    </div>
</div>
```

---

### Change Images

Replace the files inside the `public/` directory and update the `src` attribute:

```html
<img src="./public/my-image.png" alt="My Character">
```

---

### Styling

Modify `index.css` to customize:

- Colors
- Card dimensions
- Fonts
- Animations
- Shadows
- Borders
- Transition timing

---

## 💡 Future Improvements

- Touch/swipe support for mobile devices
- Infinite looping carousel
- Auto-play mode
- Keyboard navigation
- Dynamic card loading from JSON
- Accessibility improvements (ARIA support)
- Dark mode

---

## 📄 License

This project is open source and available under the MIT License.

---

## 👨‍💻 Author

Built as a front-end animation project demonstrating CSS transitions, JavaScript DOM manipulation, and interactive UI components.