# Top-Notch Roofing Website 🏠

A modern, responsive roofing company website built with Next.js 15 and Sanity CMS. Features a professional design with smooth animations, content management system, and optimized performance.

## 🌟 Features

- **Modern Landing Page** - Professional roofing company website with animations
- **Content Management** - Sanity CMS for easy content updates
- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **TypeScript** - Type-safe development experience
- **SEO Optimized** - Next.js App Router with metadata API
- **Performance** - Optimized images and fast loading times

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm/yarn/pnpm
- GitHub CLI (optional)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/55113110202/top-notch-roofing.git
cd top-notch-roofing
```

2. **Install dependencies**

Frontend:
```bash
cd frontend
npm install
```

Backend (Sanity CMS):
```bash
cd backend-sanity
npm install
```

## 🛠️ Development

### Start Frontend (Next.js)
```bash
cd frontend
npm run dev
```
Opens at: http://localhost:3000

### Start CMS (Sanity Studio)
```bash
cd backend-sanity
npm run dev
```
Opens at: http://localhost:3333

## 📁 Project Structure

```
top-notch-roofing/
├── frontend/              # Next.js application
│   ├── src/
│   │   ├── app/          # App Router pages
│   │   ├── components/   # React components
│   │   └── lib/         # Utilities
│   ├── public/          # Static assets
│   └── documentation.md # Comprehensive docs
├── backend-sanity/       # Sanity CMS
│   ├── schemaTypes/     # Content schemas
│   └── sanity.config.ts # CMS configuration
└── README.md
```

## 🎨 Content Schemas

The Sanity CMS includes the following content types:

- **Posts** - Blog articles and updates
- **Projects** - Portfolio/showcase items
- **Services** - Roofing services offered
- **Testimonials** - Customer reviews

## 🛠️ Tech Stack

### Frontend
- **Next.js 15** - React framework
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **shadcn/ui** - Component library

### Backend
- **Sanity CMS** - Headless content management
- **GROQ** - Query language

## 🚀 Deployment

### Frontend Deployment

**Vercel (Recommended)**
```bash
cd frontend
npm run build
# Deploy to Vercel
```

**Netlify**
```bash
cd frontend
npm run build
npm run export
# Deploy dist folder to Netlify
```

### CMS Deployment

**Sanity Studio**
```bash
cd backend-sanity
npx sanity deploy
```

## 📖 Documentation

- [Frontend Documentation](./frontend/documentation.md) - Comprehensive technical documentation
- [Sanity CMS Guide](https://www.sanity.io/docs) - Official documentation
- [Next.js Guide](https://nextjs.org/docs) - Official documentation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is private and not licensed for public use.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Contact the development team

---

**Built with ❤️ using Next.js and Sanity CMS**