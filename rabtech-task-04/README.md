# RabTech Internship — Task 04
## Responsive Design Tokens & Mobile-First CSS Architecture

A responsive dashboard demonstration built with HTML5, CSS3 and vanilla JavaScript.

### Project structure
```text
rabtech-task-04/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
```

### Features
- Central design tokens in `:root` for brand colours, typography, spacing, radii, shadows and layout.
- Mobile-first layout with CSS Grid and Flexbox.
- Breakpoint coverage: 320–767px (mobile), 768–1023px (tablet), 1024–1439px (desktop), 1440px+ (wide desktop).
- Glass-like translucent cards, blur, soft shadows and hover transitions.
- Light/dark theme toggle using CSS custom properties.
- Mobile navigation drawer.
- Overflow safeguards and flexible grid sizing to prevent horizontal page scrolling.
- Reduced-motion accessibility support.

### Run locally
1. Extract the ZIP file.
2. Open the `rabtech-task-04` folder.
3. Double-click `index.html`, or open the folder in VS Code and use Live Server.
4. Resize the browser to 320px, 768px, 1024px and 1440px.
5. Test the theme button and mobile menu.

No build tools or package installation are required. An internet connection is only needed for the optional Google Fonts.

### Responsive verification checklist
- [ ] 320px: no horizontal page scrollbar; cards use two columns; mobile menu works.
- [ ] 768px: tablet grid and sidebar fit.
- [ ] 1024px: four statistic cards and desktop content layout fit.
- [ ] 1440px: wide layout uses available space without stretching excessively.
- [ ] Theme toggle changes the interface between light and dark.
- [ ] Navigation links close the mobile drawer.

For a quick browser check, open DevTools → Toggle device toolbar and enter each width. Also run this in the browser console:
```js
({
  viewportWidth: document.documentElement.clientWidth,
  pageWidth: document.documentElement.scrollWidth,
  horizontalOverflow: document.documentElement.scrollWidth > document.documentElement.clientWidth
})
```
`horizontalOverflow` should be `false` at each required width.

### GitHub submission
Create a **public** GitHub repository named `rabtech-task-04`, upload all project files while preserving the folder structure, and copy the repository URL. Example URL format:
`https://github.com/YOUR-USERNAME/rabtech-task-04`

To publish using Git:
```bash
git init
git add .
git commit -m "Complete RabTech Task 04 responsive dashboard"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/rabtech-task-04.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your own GitHub username. Add screenshots of the 320px, 768px, 1024px and 1440px views to the repository before submitting.

### Submission note
This is a ready-to-run implementation based on the task brief visible in the supplied screenshots. The ZIP is not itself a published GitHub repository. Publish it to your own public GitHub account, verify the repository opens without sign-in, and submit that repository URL in the RabTech form.
