# Color Picker

A modern, responsive color picker app built with React, Tailwind CSS, and Ant Design. Easily select, copy, and manage colors and palettes for your design needs.

## Features

- **Color Picker**: Select colors using intuitive RGB sliders.
- **Color Code Display**: View and convert between RGB and HEX formats.
- **Copy Color**: Instantly copy the current color code to your clipboard.
- **Recent Colors**: Automatically saves and displays your recently picked colors. Clear or expand the list as needed.
- **Palette Generator**: Generate beautiful color palettes based on your selected color.
- **Palette Download**: Download your generated palette as an image file.
- **Palette Fullscreen**: View palettes in fullscreen for better visualization.
- **Responsive UI**: Mobile-friendly, modern design using Tailwind CSS and Ant Design.
- **Modals**: User-friendly modals for copying and downloading palettes.
- **Random Color Generator**: Instantly generate a random color for inspiration.
- **Persistent Storage**: Recent colors are saved in your browser's local storage.
- **Tooltips & Toasts**: Helpful tooltips and toast notifications for user actions.

## Getting Started

### Prerequisites

- Node.js (v16 or above recommended)
- npm or yarn

### Installation

```bash
npm install
```

### Running the App

```bash
npm start
```

The app will run locally at `http://localhost:3000`.

## Project Structure

- `src/` - Main source code
  - `components/` - Reusable UI components
  - `ColorList/` - Recent colors logic
  - `modals/` - Modal dialogs for copy/download
  - `pages/` - Main pages (Index, Palette)
  - `PickerBody/` - Color picker logic and inputs
  - `scss/` - Stylesheets
  - `context.js` - Global state management
  - `utils.js` - Utility functions
- `public/` - Static assets and HTML template

## Technologies Used

- React
- Tailwind CSS
- Ant Design
- Sass
- html-to-image
- react-hot-toast

## License

MIT

---

Developed by Hardik Desai.
