# StyleBook Hub 💅

A beautiful, multi-niche lifestyle blog website built with React, Vite, and Tailwind CSS.

![StyleBook Hub](https://images.pexels.com/photos/5494392/pexels-photo-5494392.jpeg?auto=compress&cs=tinysrgb&fit=crop&h=400&w=800)

## ✨ Features

- 🎨 **Modern Design** - Beautiful dusty rose, gold, and cream color palette
- 📱 **Fully Responsive** - Works perfectly on mobile, tablet, and desktop
- ⚡ **Fast Performance** - Built with Vite for lightning-fast builds
- 🎯 **6 Lifestyle Niches** - Home Decor, Beauty, Fashion, Wellness, Finance, DIY
- 📌 **Pinterest-Ready** - Optimized for Pinterest traffic
- 💌 **Newsletter Signup** - Built-in email capture form
- 🔍 **SEO Friendly** - Clean semantic HTML structure

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/stylebookhub.git

# Navigate to project directory
cd stylebookhub

# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## 🌐 Deploy to Vercel

### Option 1: One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/stylebookhub)

### Option 2: Manual Deploy

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will auto-detect Vite settings
6. Click "Deploy"

That's it! Your site will be live in seconds.

## 📁 Project Structure

```
stylebookhub/
├── public/              # Static assets
├── src/
│   ├── components/      # React components
│   │   ├── Header.tsx
│   │   ├── Hero.tsx
│   │   ├── CategoryCards.tsx
│   │   ├── LatestPosts.tsx
│   │   ├── NicheSections.tsx
│   │   ├── PinterestBanner.tsx
│   │   ├── AboutSection.tsx
│   │   ├── Newsletter.tsx
│   │   └── Footer.tsx
│   ├── App.tsx          # Main app component
│   ├── main.tsx         # Entry point
│   └── index.css        # Global styles
├── docs/                # Documentation
│   ├── WORDPRESS-SETUP-GUIDE.md
│   ├── GENERATEBLOCKS-CODE.md
│   └── QUICK-REFERENCE.md
├── index.html
├── package.json
├── vite.config.ts
├── vercel.json
└── README.md
```

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Rose | `#D4A5A5` | Primary brand color |
| Rose Light | `#E8C8C8` | Hover states, borders |
| Gold | `#C9A84C` | Accents, CTAs |
| Cream | `#F9F5F0` | Light backgrounds |
| Ink | `#333333` | Main text |

## 🔧 Tech Stack

- **Framework:** React 19
- **Build Tool:** Vite 7
- **Styling:** Tailwind CSS 4
- **Icons:** Lucide React
- **Language:** TypeScript
- **Deployment:** Vercel

## 📝 Customization

### Change Brand Colors

Edit `src/index.css`:

```css
@theme {
  --color-rose: #D4A5A5;      /* Your primary color */
  --color-gold: #C9A84C;      /* Your accent color */
  --color-cream: #F9F5F0;     /* Your background color */
  --color-ink: #333333;       /* Your text color */
}
```

### Update Content

Each component contains its own data. Edit the arrays at the top of each file:

- `src/components/CategoryCards.tsx` - Categories
- `src/components/LatestPosts.tsx` - Blog posts
- `src/components/NicheSections.tsx` - Niche sections
- `src/components/Footer.tsx` - Footer links

### Change Fonts

Update `index.html` Google Fonts link and `src/index.css`:

```css
body {
  font-family: 'Your Font', sans-serif;
}
```

## 📄 WordPress Version

Want to build this in WordPress? Check out the documentation:

- [WordPress Setup Guide](docs/WORDPRESS-SETUP-GUIDE.md)
- [GenerateBlocks Code Snippets](docs/GENERATEBLOCKS-CODE.md)
- [Quick Reference Card](docs/QUICK-REFERENCE.md)

## 📜 License

MIT License - feel free to use this for personal or commercial projects.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 💬 Support

If you have any questions, please open an issue on GitHub.

---

Made with ❤️ for women who love beautiful living.
