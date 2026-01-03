# Animated Squares

An interactive web animation featuring dynamic, colorful squares that move and transform across the screen with smooth animations.

## Features

- **Dynamic Animation**: 50+ animated blocks that randomly move across the screen
- **Shape Toggle**: Switch between square and circular shapes with a single click
- **Random Positioning**: Each animation generates unique positions and scales
- **Gradient Background**: Beautiful warm gradient backdrop
- **Responsive Design**: Works on various screen sizes

## Demo

Simply open `index.html` in your browser to see the animation in action!

## How It Works

- **Generate Button**: Triggers a new random animation pattern for all shapes
- **Circle | Square Button**: Toggles between circular and square shapes while regenerating the animation

## Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling with gradients, flexbox, and transitions
- **JavaScript (ES6)**: Animation logic and DOM manipulation
- **Anime.js**: Powerful animation library for smooth transitions

## Getting Started

1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. Click the buttons to interact with the animation

No build process or dependencies to install - just open and run!

## File Structure

```
animated-squares/
│
├── index.html      # Main HTML structure
├── styles.css      # Styling and layout
├── script.js       # Animation logic
└── README.md       # Project documentation
```

## Customization

### Change the Number of Blocks
Edit the loop in `script.js`:
```javascript
for (var i = 0; i <= 50; i++){  // Change 50 to your desired number
```

### Modify Animation Range
Adjust the random values in the `generate()` function:
```javascript
translateX: function() {
  return anime.random(-700, 700);  // Adjust X-axis range
}
```

### Update Colors
Modify the gradient in `styles.css`:
```css
background: linear-gradient(135deg, #d86c07, #e6ca40);
```

## Browser Compatibility

Works on all modern browsers that support:
- ES6 JavaScript
- CSS3 Gradients
- Flexbox

## License

MIT License - Feel free to use and modify for your own projects!

## Credits

Built with [Anime.js](https://animejs.com/) - A lightweight JavaScript animation library
