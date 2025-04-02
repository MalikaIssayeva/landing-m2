## Overview
This project is an enhanced version of the static web page from Part 1, focusing on making it fully responsive and implementing theme switching. The design is optimized for various screen sizes, ensuring a seamless experience on desktops, tablets, and mobile devices.

## Learning Objectives
- CSS Media Queries  
- CSS Variables  
- Theming using CSS  
- Adaptive and Responsive Design  

## Features
- **Responsive Design**: Ensures a seamless experience across different devices.  
- **Theme Switching**: Supports light and dark themes using CSS variables.  
- **Cross-Browser Compatibility**: Works smoothly on modern browsers.  
- **Pixel-Perfect Design**: Matches the provided Figma designs for 1440px and 375px screen widths.  
- **Accessible and Usable**: Optimized for readability and usability on all devices.  

## Technologies Used
- HTML5  
- CSS3 (Flexbox, Grid, Media Queries, CSS Variables)  

## Setup Instructions
1. Clone this repository:
   ```sh
   git clone https://github.com/your-username/landing-m2.git
   ```
2. Open `index.html` in your preferred browser.  

## Breakpoints
| Device Type  | Screen Width |
|-------------|-------------|
| **Mobile**  | 375px - 599px |
| **Tablet** (Intermediate) | 600px - 1439px |
| **Desktop** | 1440px and above |

## Theming
The project includes a theme switcher that allows users to toggle between light and dark modes.

### Example of CSS Variables for Theming:
```css
:root {
  --background-color: #ffffff;
  --text-color: #000000;
}

[data-theme="dark"] {
  --background-color: #121212;
  --text-color: #ffffff;
}

body {
  background-color: var(--background-color);
  color: var(--text-color);
}
```
The theme switcher is implemented using only HTML & CSS.

## Validation & Compatibility
- ✅ **Passes W3C HTML & CSS Validator**  
- ✅ **No Console Errors**  
- ✅ **Tested on Chrome, Firefox, Safari, and Edge**  
- ✅ **Hover effects disabled on mobile for better UX**  
---

Enjoy coding! 🚀
```

Feel free to modify it based on your project details! 🚀