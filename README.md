# Image Background Change Effect on Website

> An interactive image comparison tool that allows users to smoothly transition between two images using a mouse-draggable divider. Perfect for before/after showcases, product comparisons, and visual demonstrations.

![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## ✨ Features

- **Interactive Comparison**: Drag a vertical divider to reveal and hide images smoothly
- **Mouse-Tracking**: Real-time response to mouse movement for seamless interaction
- **Visual Indicator**: Arrow icon shows users the image can be compared
- **Responsive Design**: Centered layout that adapts to different screen sizes
- **Lightweight**: Pure HTML, CSS, and vanilla JavaScript with no external dependencies
- **Smooth Performance**: Hardware-accelerated CSS for optimal rendering
- **User-Friendly**: Intuitive cursor change (resize cursor) indicates draggable element

---

## 🎯 Use Cases

- **Before/After Photography**: Show image editing results
- **Product Comparisons**: Display product variations or upgrades
- **Design Showcases**: Highlight design changes and improvements
- **Educational Demonstrations**: Compare images side-by-side interactively
- **Real Estate**: Show property renovations or improvements
- **Medical/Scientific**: Display analysis or transformation results

---

## 📁 Project Structure

```
Image Background Change Effect on Website/
├── index.html          # Main HTML structure
├── style.css           # Styling and layout
├── README.md           # Project documentation (this file)
└── images/
    ├── transparent.png # Transparent overlay image
    ├── original.jpg    # Image to compare (right side)
    ├── background.png  # Background comparison image (left side)
    └── arrow.png       # Directional arrow indicator
```

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies or installations required

### Installation

1. **Clone or Download** the project files to your local machine
2. **Open** `index.html` in your web browser
3. **Interact** by moving your mouse across the image

```bash
# Simply open the file in a browser
open index.html  # macOS
start index.html # Windows
```

---

## 💡 How It Works

### Interactive Mechanism

1. **Mouse Tracking**: JavaScript monitors mouse movement within the image container
2. **Position Calculation**: The script calculates the horizontal distance from the left edge
3. **Dynamic Width Adjustment**: The overlay image width updates based on mouse position
4. **Vertical Line**: A white dividing line follows the mouse cursor
5. **Arrow Animation**: Arrow icon indicates the interactive area

### Code Flow

```javascript
// Get container and elements
const ImgBox = document.querySelector(".img-box");
const ImgWrap = document.querySelector(".img-wrap");

// Set image dimensions
ImgWrap.style.width = (mouseX - leftOffset) + "px";

// Update divider position
line.style.left = (mouseX - leftOffset) + "px";
```

### Visual Structure

```
┌─────────────────────────────────────┐
│    Original Image (Right Side)      │
├──────────────────|←────────────────┤
│   Comparison Image│ Arrow Indicator │
│   (Left Side)    │                 │
└─────────────────────────────────────┘
           ↑ Mouse Position
```

---

## 🎨 Customization Guide

### Change Images

Replace the image files in the `images/` folder:

```html
<!-- Modify image sources in index.html -->
<img src="images/your-image.jpg" id="originalImg">
```

### Adjust Container Width

In `style.css`, modify the width percentage:

```css
.img-box {
    width: 60%;  /* Change to 80%, 100%, etc. */
}
```

### Change Divider Color

```css
span {
    background: #fff;  /* Change to any color */
}
```

### Adjust Arrow Size

```css
.arrow {
    width: 40px;  /* Increase or decrease size */
}
```

### Modify Background Color

```css
.container {
    background: #f3fbff;  /* Change to your preferred color */
}
```

---

## 🔧 Technical Details

### Event Handling
- **Event**: `mousemove` on the image container
- **Calculation**: `pageX - leftOffset` determines the divider position
- **Performance**: Direct DOM manipulation for instant responsiveness

### CSS Properties Used
- `flexbox`: For centering the container
- `position: absolute`: For overlay positioning
- `overflow: hidden`: To clip the comparison image
- `background-image`: For background display

### Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Firefox | ✅ Full |
| Safari  | ✅ Full |
| Edge    | ✅ Full |
| IE 11   | ⚠️ Partial |

---

## 📝 Usage Example

```html
<!-- Basic setup in index.html -->
<div class="container">
    <div class="img-box">
        <!-- Background/Comparison Image -->
        <img src="images/transparent.png" width="100%">
        
        <!-- Overlay Image -->
        <div class="img-wrap">
            <img src="images/original.jpg" id="originalImg">
        </div>
        
        <!-- Divider Line -->
        <span id="line">
            <img src="images/arrow.png" class="arrow">
        </span>
    </div>
</div>
```

---

## ⚡ Performance Tips

1. **Optimize Images**: Compress PNG and JPG files to reduce load time
2. **Lazy Loading**: Consider lazy-loading images for better initial load
3. **Image Dimensions**: Use appropriately sized images to match container width
4. **Debouncing**: For multiple images, consider debouncing mouse events

---

## 🐛 Troubleshooting

### Images Not Showing
- Verify image file paths are correct
- Ensure images are in the `images/` folder
- Check browser console for broken image links

### Divider Not Moving
- Clear browser cache and reload
- Check that JavaScript is enabled
- Verify `img-box` class is correctly defined in CSS

### Poor Performance
- Reduce image file sizes
- Use optimized image formats (WebP, modern JPG)
- Check for conflicting CSS styles

---

## 📚 Learning Resources

- [MDN: Mouse Events](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent)
- [MDN: CSS Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [MDN: CSS Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout)

---

## 🎁 Future Enhancements

- [ ] Touch/Mobile Support: Add touch event handling for mobile devices
- [ ] Animation Options: Add easing functions and smooth transitions
- [ ] Multiple Comparisons: Support multiple image pairs on one page
- [ ] Keyboard Navigation: Arrow keys to adjust divider position
- [ ] Accessibility: ARIA labels and keyboard shortcuts
- [ ] Presets: Quick comparison modes (50/50 split, etc.)
- [ ] Dark Mode: Theme switcher for different color schemes

---

## 📄 License

This project is open source and available for personal and commercial use.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs or issues
- Suggest new features
- Improve documentation
- Optimize code performance

---

## 📧 Contact & Support

Have questions or feedback? Feel free to reach out or open an issue.

---

## 🎉 Credits

Created with ❤️ as an interactive web experience for image comparison and visualization.

---

**Enjoy comparing your images! 🖼️✨**
