# 💱 Currency Converter Pro

A modern, responsive currency converter application built with React, Vite, and Tailwind CSS. Convert between multiple currencies with real-time exchange rates.

![React](https://img.shields.io/badge/React-19.2.0-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-7.2.4-646CFF?logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1.18-38B2AC?logo=tailwind-css)

## ✨ Features

- 🔄 **Real-time Currency Conversion** - Get up-to-date exchange rates from a reliable API
- 🔃 **Swap Functionality** - Quickly swap between source and target currencies
- 💰 **Multiple Currencies Supported** - Convert between numerous international currencies
- 🎨 **Beautiful UI** - Clean, modern interface with glassmorphism design
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- ⚡ **Fast Performance** - Built with Vite for lightning-fast development and builds
- 🎯 **User-Friendly** - Intuitive interface with clear labels and actions

## 🚀 Demo

<!-- Add your demo link here if deployed -->
<!-- [Live Demo](your-demo-link) -->

## 📸 Screenshots

<!-- Add screenshots of your application here -->

## 🛠️ Built With

- **React 19.2.0** - A JavaScript library for building user interfaces
- **Vite 7.2.4** - Next-generation frontend tooling
- **Tailwind CSS 4.1.18** - A utility-first CSS framework
- **Currency API** - Real-time exchange rate data

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v18 or higher)
- npm or yarn package manager

## 🔧 Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/currency_pro.git
```

2. Navigate to the project directory
```bash
cd currency_pro
```

3. Install dependencies
```bash
npm install
```

4. Start the development server
```bash
npm run dev
```

5. Open your browser and visit `http://localhost:5173`

## 📦 Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## 🏗️ Project Structure

```
currency_pro/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images and media files
│   ├── components/     # React components
│   │   ├── InputBox.jsx
│   │   └── index.js
│   ├── hooks/          # Custom React hooks
│   │   └── useCurrencyInfo.js
│   ├── App.jsx         # Main application component
│   ├── App.css         # Application styles
│   ├── main.jsx        # Application entry point
│   └── index.css       # Global styles
├── index.html          # HTML template
├── package.json        # Project dependencies
├── vite.config.js      # Vite configuration
└── eslint.config.js    # ESLint configuration
```

## 🎯 How It Works

### Custom Hook: `useCurrencyInfo`
The application uses a custom React hook to fetch real-time currency exchange rates:
- Fetches data from the Currency API based on the selected base currency
- Returns an object containing all available exchange rates
- Automatically updates when the base currency changes

### Components

#### `InputBox` Component
A reusable input component that handles:
- Currency amount input
- Currency type selection
- Conditional disabling of fields
- Dynamic styling with Tailwind CSS

#### `App` Component
The main application component that:
- Manages application state (amounts, currencies, converted values)
- Handles currency conversion logic
- Provides swap functionality
- Renders the UI with a beautiful background image

## 🌐 API Reference

This project uses the [Currency API](https://github.com/fawazahmed0/currency-api) for fetching real-time exchange rates.

## 🎨 Customization

### Changing the Background
Replace the background image in `src/assets/bg_currency.jpg` with your preferred image.

### Modifying Styles
The project uses Tailwind CSS for styling. You can customize:
- Colors in the Tailwind configuration
- Component styles in individual `.jsx` files
- Global styles in `index.css`

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Your Name
- GitHub: [@your-username](https://github.com/your-username)

## 🙏 Acknowledgments

- Currency API for providing free exchange rate data
- React team for the amazing framework
- Vite for the blazing-fast build tool
- Tailwind CSS for the utility-first styling approach

## 📞 Contact

If you have any questions or suggestions, feel free to reach out!

---

⭐ If you found this project helpful, please give it a star!
