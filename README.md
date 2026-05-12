# Startup-Hunter 🚀

A professional, modern, and highly scalable **global startup discovery platform** showcasing innovative companies across multiple industries.

## 📋 Overview

**Startup-Hunter** is a curated platform for exploring startups beyond the tech sector. We showcase innovation across:

- 🌾 **Agriculture** - AgriTech and sustainable farming
- 💻 **Technology** - SaaS, AI, and software innovation
- 🍕 **Food** - Food tech and culinary innovation
- 👗 **Fashion** - Fashion tech and sustainable apparel
- 📚 **Education** - EdTech and skill development
- 🏗️ **Infrastructure** - Building tech and urban development

## 🎯 Features

✅ **Multi-Industry Discovery** - Explore startups across 6 major industries
✅ **Global Directory** - 356+ startups from 45+ countries
✅ **Featured Listings** - Curated startup showcase
✅ **Trending Ideas** - Real-time momentum tracking
✅ **Search Interface** - Fast, intuitive startup discovery
✅ **Responsive Design** - Works on desktop, tablet, and mobile
✅ **Clean Architecture** - Built for scalability and future expansion
✅ **No Auth Required** - Browse freely without login

## 🛠️ Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org) with React 18
- **Language**: [TypeScript](https://www.typescriptlang.org)
- **Styling**: [Tailwind CSS 3](https://tailwindcss.com)
- **Icons**: [Lucide React](https://lucide.dev)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand)
- **Performance**: Optimized for speed and SEO

## 📂 Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── page.tsx           # Homepage
│   ├── layout.tsx         # Root layout
│   └── globals.css        # Global styles
├── components/            # React components
│   ├── Navigation.tsx     # Top navigation
│   ├── SearchBar.tsx      # Search interface
│   ├── StartupCard.tsx    # Startup card component
│   ├── Footer.tsx         # Footer
│   └── sections/          # Page sections
│       ├── Hero.tsx
│       ├── CategoryShowcase.tsx
│       ├── FeaturedStartups.tsx
│       ├── TrendingIdeas.tsx
│       └── WhyStartupHunter.tsx
├── data/                  # Static data
│   └── startups.ts        # Startup and category data
└── types/                 # TypeScript types
    └── index.ts           # Type definitions
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ (LTS recommended)
- npm or yarn

### Installation

```bash
# Clone repository
git clone https://github.com/carrerpath20-sys/startup-hunter.git
cd startup-hunter

# Install dependencies
npm install
# or
yarn install

# Run development server
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📦 Build & Deploy

```bash
# Build for production
npm run build

# Start production server
npm start

# Lint code
npm run lint

# Format code
npm run format

# Type checking
npm run type-check
```

## 🎨 Design System

### Color Palette
- **Primary**: #0ea5e9 (Sky Blue)
- **Secondary**: #06b6d4 (Cyan)
- **Accent**: #f97316 (Orange)
- **Neutral**: Grays from 50-900
- **Category Colors**: Custom colors per industry

### Typography
- **Font Family**: Inter
- **Base Size**: 16px
- **Line Height**: 1.6
- **Font Weights**: 400, 500, 600, 700, 800

## 📊 Data Model

### Startup Type
```typescript
interface Startup {
  id: string;
  name: string;
  description: string;
  category: CategoryType;
  stage: StartupStage; // Idea | MVP | Early | Growth | Scaling | Mature
  location: string;
  country: string;
  founders: Founder[];
  website?: string;
  tagline: string;
  featured?: boolean;
  joinedAt: string;
}
```

### Category Type
```typescript
interface Category {
  id: CategoryType;
  name: string;
  description: string;
  icon: string;
  color: string;
  startupCount: number;
}
```

## 🔮 Future Roadmap

- [ ] User authentication & profiles
- [ ] Advanced filtering (stage, funding, growth rate)
- [ ] Country-based sorting and regional discovery
- [ ] Startup ratings and community reviews
- [ ] Investment stage tracking
- [ ] Founder profiles and networking
- [ ] Analytics dashboard
- [ ] API for third-party integrations
- [ ] Mobile app (React Native)
- [ ] Email notifications for trending startups

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

MIT License - see LICENSE file for details.

## 📧 Contact

- **Email**: contact@startuphunter.com
- **Twitter**: [@StartupHunter](https://twitter.com)
- **LinkedIn**: [Startup-Hunter](https://linkedin.com)

---

**Built with ❤️ for entrepreneurs and innovators worldwide.**
