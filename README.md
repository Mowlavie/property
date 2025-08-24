# Property Analyzer Web Application

A modern web application for analyzing multi-family properties, generating tenant profiles, and suggesting amenities with cost estimates.

## 🚀 Features

- **Multi-step Form** for property analysis
- **Google Maps Integration** for property location
- **Responsive Design** works on all devices
- **Dark Mode** for comfortable viewing
- **Modern UI** built with Tailwind CSS

## 🛠️ Prerequisites

- Node.js (v16 or later)
- pnpm (v7 or later)
- A Google Maps API key

## 🏗️ Setup Instructions

### 1. Clone the repository
```bash
git clone [your-repository-url]
cd property-analyzer
```

### 2. Install dependencies
```bash
pnpm install
```

### 3. Set up environment variables
Create a `.env.local` file in the `apps/web` directory:
```env
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
```

### 4. Start the development server
```bash
cd apps/web
pnpm dev
```

The application will be available at: http://localhost:4000

## 🏛️ Project Structure

```
property-analyzer/
├── apps/
│   └── web/                 # Frontend application
│       ├── src/
│       │   ├── app/         # Next.js app directory
│       │   ├── components/  # Reusable UI components
│       │   └── lib/         # Utility functions
│       └── public/          # Static files
├── packages/
│   ├── api/                 # Backend API
│   └── db/                  # Database models and migrations
└── package.json             # Root package.json
```

## 🧪 Running Tests

```bash
pnpm test
```

## 🚀 Deployment

### Build for Production
```bash
pnpm build
```

### Start Production Server
```bash
pnpm start
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
