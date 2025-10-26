# React Component Generator using Google Gemini API

A modern React application that leverages Google's Gemini API to automatically generate React components based on user specifications.

## Project Overview

This tool helps developers quickly generate React components by utilizing Google's advanced AI capabilities through the Gemini API. Simply describe the component you want to create, and let AI do the heavy lifting!

## Features

- AI-powered React component generation
- Modern React setup with Vite
- Fast development and build times with SWC
- ESLint integration for code quality
- Clean and organized project structure

## Project Structure

```
React-Component-Generator-using-Google-Gemini-api/
├── eslint.config.js        # ESLint configuration for code linting
├── index.html             # Entry HTML file
├── package.json           # Project dependencies and scripts
├── vite.config.js         # Vite build configuration
├── public/               # Static assets directory
└── src/                  # Source code directory
    ├── App.css           # Main application styles
    ├── App.jsx           # Main application component
    ├── index.css         # Global styles
    ├── main.jsx          # Application entry point
    ├── assets/           # Media assets (images, fonts, etc.)
    └── helper/           # Helper functions and utilities
        └── index.js      # Helper functions entry point
```

## Technologies Used

- React 19.1.1
- Vite 7.1.7
- Google Generative AI SDK 1.27.0
- ESLint 9.36.0
- SWC (Speedy Web Compiler)

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Available Scripts

- `npm run dev` - Starts the development server
- `npm run build` - Creates a production build
- `npm run lint` - Runs ESLint for code linting
- `npm run preview` - Previews the production build locally

## Dependencies

### Core Dependencies
- `@google/genai`: ^1.27.0
- `react`: ^19.1.1
- `react-dom`: ^19.1.1

### Development Dependencies
- `@eslint/js`: ^9.36.0
- `@types/react`: ^19.1.16
- `@types/react-dom`: ^19.1.9
- `@vitejs/plugin-react-swc`: ^4.1.0
- `eslint`: ^9.36.0
- `eslint-plugin-react-hooks`: ^5.2.0
- `eslint-plugin-react-refresh`: ^0.4.22
- `globals`: ^16.4.0
- `vite`: ^7.1.7

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## License

This project is open source and available under the MIT license.
