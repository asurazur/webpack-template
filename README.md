# Webpack Template
A starter template for modern JavaScript projects using Webpack.  
This setup supports development and production builds with separate configs.

## Features
- Webpack 5 with common, development, and production configs
- Babel for ES6+ support
- CSS and asset handling
- Development server with hot reloading
- Optimized production build with cache busting

## Getting Started

### 1. Clone this repo
```bash
git clone https://github.com/your-username/webpack-template.git
cd webpack-template

```
### 2. Install Dependencies
```bash
npm install
```

### 3. Run in Development
```bash
npm start
```

### 4. Build for Production
```bash
npm run build
```

## Project Structure
```bash
.
├── dist/                # Production build output
├── src/                 # Source files
│   ├── assets/          # Assets files
│   │   ├── fonts/       # Font files
│   │   ├── images/      # Images files
│   ├── components/      # Reusable UI files
│   ├── js/              # Javascript files
│   ├── styles/          # Stylesheets
│   ├── index.js         # Entry point
│   └── index.html       # HTML template
├── webpack.common.js    # Shared Webpack config
├── webpack.dev.js       # Development config
├── webpack.prod.js      # Production config
├── package.json         # Dependencies
└── README.md
```
