# Binance Futures Calculator

A React Native app that integrates the Binance Futures Calculator for BTC/USDT trading with custom Binance branding.

## Features

- **Single Screen App**: Direct access to Binance Futures Calculator
- **WebView Integration**: Seamless calculator experience
- **Loading States**: Professional loading indicators
- **Error Handling**: Graceful error messages for network issues

## Calculator Feature

The app provides direct access to the Binance Futures Calculator at:
`https://www.binance.com/en/futures/btcusdt/calculator`

### Features:
- Full WebView integration with the official Binance calculator
- Loading states with custom UI
- Error handling for network issues
- Responsive design that works on all screen sizes
- Support for back/forward navigation gestures

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- Expo CLI
- iOS Simulator (for iOS development)
- Android Studio (for Android development)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd FutureCalculator
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Run on your preferred platform:
- Press `i` for iOS simulator
- Press `a` for Android emulator
- Press `w` for web browser

The app will open directly to the Binance Futures Calculator.

## Project Structure

```
Binance-Futures-Calculator/
├── app/
│   ├── index.tsx              # Main app screen with WebView
│   └── _layout.tsx            # Root layout
├── components/                # Reusable components
├── constants/                 # App constants
├── hooks/                     # Custom hooks
└── assets/                    # Images and fonts
```

## Technologies Used

- React Native
- Expo Router
- React Native WebView
- TypeScript

## Permissions

The app requires internet access to load the Binance calculator. The necessary permissions are configured in `app.json`.

## Development

### Adding New Features
1. Create new components in the `components/` directory
2. Add new screens in the `app/` directory
3. Update the navigation in `app/_layout.tsx`

### Styling
The app uses a consistent theming system with light and dark mode support. Colors are defined in `constants/Colors.ts`.

## Troubleshooting

### WebView Issues
- Ensure you have a stable internet connection
- The calculator may take a few seconds to load initially
- If the calculator doesn't load, try refreshing the app

### Build Issues
- Clear the cache: `npx expo start --clear`
- Reset the project: `npm run reset-project`

## License

This project is for educational purposes. Please ensure compliance with Binance's terms of service when using their calculator.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

For issues and questions, please open an issue in the repository.
