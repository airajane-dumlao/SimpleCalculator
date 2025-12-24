# 🧮 Modern Calculator

A beautiful, modern mobile-first calculator built with HTML, CSS, and JavaScript. Features a sleek neumorphism design with smooth animations and an intuitive user interface.

## ✨ Features

- **Modern UI Design**: Neumorphism-inspired design with soft shadows and gradients
- **Mobile-First**: Responsive layout optimized for mobile devices
- **Error Handling**: Graceful error handling for invalid calculations
- **Color-Coded Buttons**: 
  - 🔵 Number buttons (soft blue gradient)
  - 🟠 Operator buttons (warm orange gradient)
  - 🔴 Clear buttons (soft red/yellow gradient)
  - 🟢 Equal button (green gradient with emphasis)
- **Smooth Animations**: Press animations on button clicks
- **Full Calculator Functionality**:
  - Basic arithmetic operations (+, -, ×, ÷)
  - Percentage calculations (%)
  - Decimal point support
  - Clear all (AC)
  - Delete last character (DEL)
  - Double zero (00) input

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: 
  - Flexbox & Grid Layout
  - CSS Gradients
  - Box Shadows (Neumorphism effect)
  - Media Queries (Responsive design)
  - CSS Transitions & Animations
- **JavaScript (ES6)**: 
  - Event Listeners
  - DOM Manipulation
  - String Operations
  - Error Handling (try-catch)
- **Google Fonts**: Poppins font family

## 🎨 Design Highlights

- **Background**: Soft blue-purple gradient (`#667eea` to `#764ba2`)
- **Calculator Card**: White rounded card with smooth shadows and backdrop blur
- **Display**: Clean white container with large, right-aligned numbers
- **Typography**: Poppins font with appropriate weights (400-700)
- **Button Styling**: Pill-shaped buttons with rounded corners (20px border-radius)
- **Interactive Feedback**: Scale-down animation on button press

## 🚀 Getting Started

### Prerequisites

No prerequisites needed! Just a modern web browser.

### Installation

1. Clone the repository or download the project files
   ```bash
   git clone <repository-url>
   cd Simple-Calculator-html-css-js
   ```

2. Open `index.html` in your web browser
   - Simply double-click the file, or
   - Use a local server (recommended):
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. Navigate to `http://localhost:8000` in your browser

## 📁 Project Structure

```
Simple-Calculator-html-css-js/
│
├── index.html          # Main HTML structure
├── style.css           # All styling and responsive design
├── script.js           # Calculator logic and event handlers
└── README.md           # Project documentation
```

## 💻 How to Use

1. **Enter Numbers**: Click on number buttons (0-9) to input digits
2. **Perform Operations**: 
   - Click operator buttons (+, -, ×, ÷, %) to perform calculations
   - Click the equals button (=) to get the result
3. **Clear Input**: 
   - Click **AC** to clear everything
   - Click **DEL** to delete the last character
4. **Decimal Numbers**: Use the decimal point (.) button for decimal calculations

## 📱 Responsive Design

The calculator is fully responsive and optimized for:
- **Mobile devices** (320px - 480px)
- **Tablets** (481px - 768px)
- **Desktop** (769px and above)

Breakpoints are set at:
- 480px: Medium-sized mobile adjustments
- 360px: Small mobile optimizations

## 🌐 Browser Compatibility

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🎯 Key Features Explained

### Calculator Logic
- Uses JavaScript's `eval()` function for calculations
- Maintains a string buffer for input
- Converts results to strings for display
- Handles edge cases (empty strings, type conversions)
- **Error Handling**: Try-catch block prevents crashes on invalid expressions

### UI/UX Features
- **Visual Feedback**: Buttons scale down on click
- **Color Coding**: Different button types have distinct colors for better UX
- **Large Display**: Easy-to-read numbers with right alignment
- **Smooth Transitions**: All interactions have smooth animations

## 🔧 Customization

You can easily customize the calculator by modifying:

- **Colors**: Edit gradient values in `style.css`
- **Font Size**: Adjust `font-size` properties in the CSS
- **Button Size**: Modify `height` and `border-radius` in button styles
- **Spacing**: Change `gap` and `padding` values in the grid layout

## 🐛 Error Handling

The calculator includes robust error handling:
- Invalid expressions show "Error" message
- Empty calculations display "0"
- All errors are caught gracefully without crashing

## 📝 Notes

- The calculator uses `eval()` for calculations, which is suitable for this project but should be replaced with a proper expression parser for production use
- All calculations are performed client-side (no server required)
- The design follows modern mobile calculator app aesthetics

## 👤 Author

**Hariom Gupta**

## 📄 License

This project is open source and available for educational purposes.

---

**Enjoy calculating! 🎉**

