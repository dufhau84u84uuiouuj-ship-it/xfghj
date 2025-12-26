# Triple Tools - Calculator, Notes & Currency Converter

A modern, human-made-looking mobile app combining three essential tools in one seamless interface.

## Features

### 🧮 Calculator
- Basic operations: +, −, ×, ÷
- Decimal support
- Percentage calculations
- Scientific mode (√, sin, cos, tan, power, 1/x)

### 📝 Notes
- Create, edit, and delete notes
- Organize notes by categories (General, Work, Personal, Ideas, Todo, Other)
- Search functionality
- Local storage persistence

### 💱 Currency Converter
- Real-time currency conversion using free API
- Support for 25+ currencies
- Conversion history (last 20 conversions)
- Offline mode with cached rates
- Stale-while-revalidate caching strategy

## Design

- **Color Scheme**: Deep teal (#2C6E58) + warm amber (#FF9F43) + clean surfaces
- **Typography**: Inter font for clarity, modern and minimal aesthetic
- **Layout**: Mobile-first design with bottom navigation bar
- **No Purple/Gradient**: Human-made, practical design without AI-generated visual clichés

## Tech Stack

- **Frontend**: React 18 + Vite
- **Storage**: localStorage for notes
- **PWA**: Service Worker for offline support
- **Mobile**: Capacitor (optional wrapper for Android/iOS)
- **API**: 
  - Free Currency API (app.freecurrencyapi.com)

## Installation

### Web (PWA)

```bash
npm install
npm run dev
```

Visit `http://localhost:5173` in your browser. Add to home screen on mobile to install as PWA.

### Android/iOS (Capacitor)

```bash
npm install
npm run build
npx cap add android
npx cap open android
```

Then build and run in Android Studio.

## Project Structure

```
src/
├── components/
│   ├── BottomNav.jsx              # Tab navigation
│   ├── Calculator/                 # Calculator components
│   ├── Notes/                      # Notes components
│   ├── Converter/                  # Converter components
│   └── UI/                         # Shared UI components
├── services/
│   ├── currencyService.js          # Currency API & caching
├── storage/
│   └── notesStorage.js             # localStorage utilities
├── App.jsx                         # Main app component
├── index.jsx                       # Entry point
└── styles.css                      # Global styles

public/
├── manifest.json                   # PWA manifest
├── service-worker.js               # Offline & caching strategy
└── index.html                      # HTML shell
```

## Currency API

Uses **app.freecurrencyapi.com** (Free Currency API).

**API Key**: `fca_live_hAGkU5yGAD9QdGeAJsh9ftuwxilDTTATyDjvfyHm`

⚠️ **Security Note**: This key is embedded in the client for PWA use. For production:
- Use a backend proxy to hide the key
- Restrict key permissions in API dashboard
- Consider native secure storage for mobile apps

## Offline Support

- Service Worker caches app shell and recent currency rates
- Stale-while-revalidate strategy for API responses
- Notes and calculation history always available offline

## Future Enhancements

- User profiles & cloud sync
- Advanced note encryption
- More currency pairs and real-time updates
- Dark mode
- Multiple language support
- Analytics & crash reporting

## License

MIT

---

**Built with ❤️ for practical, no-nonsense productivity.**
