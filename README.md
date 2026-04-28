# 🚀 Awesome GPT Image 2 — Documentation Portal

A modern, production-ready documentation and project portal for the [awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) repository — the world's largest curated GPT Image 2 prompt library with 2,983+ prompts in 16 languages.

![Portal Preview](https://marketing-assets.youmind.com/campaigns/gpt-image-2/og-hq.png)

## ✨ Features

- 🌑 **Dark-mode optimized** design with glassmorphism UI
- 🎨 **Interactive Prompt Gallery** — search, filter by category/language/featured/Raycast
- 📋 **Copy-to-clipboard** prompt snippets with one click
- 📁 **Repository File Explorer** — interactive tree view of the repo structure
- 🚀 **Quick Start Guide** with tabbed code snippets (JSON, Python, Bash, Text)
- 🏷️ **Category Browser** — 40+ categories linking to YouMind Gallery
- 🤝 **Contribution Workflow** — step-by-step guide with direct links
- 📱 **Fully responsive** — mobile-first design
- ⚡ **Vite + React + Tailwind CSS** — ultra-fast build and runtime performance

## 🛠 Tech Stack

| Technology | Why |
|-----------|-----|
| **React 19** | Component-based UI with hooks |
| **Vite 7** | Lightning-fast HMR and optimized builds |
| **Tailwind CSS v4** | Utility-first styling, dark-mode by default |
| **TypeScript** | Type safety across all components |
| **Lucide React** | Consistent, tree-shakeable icon set |

## 📁 Project Structure

```
src/
├── components/
│   ├── Navbar.tsx          # Fixed navigation with mobile menu
│   ├── Hero.tsx            # Hero section with stats and CTA
│   ├── WhatIsSection.tsx   # GPT Image 2 explanation
│   ├── Features.tsx        # Feature grid + comparison table
│   ├── PromptsGallery.tsx  # Searchable/filterable prompt grid
│   ├── PromptCard.tsx      # Individual prompt card with copy
│   ├── Categories.tsx      # Category browser with external links
│   ├── QuickStart.tsx      # Code snippets with copy button
│   ├── RepoExplorer.tsx    # Interactive file tree + language READMEs
│   ├── ContributeSection.tsx # Contribution workflow
│   └── Footer.tsx          # Links, license, social
├── data/
│   └── prompts.ts          # All prompt data, categories, code snippets
├── utils/
│   └── cn.ts               # Class name utility
├── App.tsx                 # Root component
├── main.tsx                # Entry point
└── index.css               # Tailwind + custom utilities
```

## 🚀 Deploy to Netlify (Under 5 Minutes)

### Option 1: Deploy via Netlify UI (Recommended)

1. **Push to GitHub**: Make sure your project is in a GitHub repository.

2. **Connect to Netlify**:
   - Go to [app.netlify.com](https://app.netlify.com)
   - Click **"Add new site"** → **"Import an existing project"**
   - Select **GitHub** and authorize Netlify

3. **Configure Build Settings**:
   ```
   Build command:  npm run build
   Publish directory: dist
   ```

4. **Deploy**:
   - Click **"Deploy site"**
   - Netlify will build and deploy in ~60 seconds ✅

### Option 2: Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Build the project
npm run build

# Deploy to Netlify
netlify deploy --prod --dir=dist
```

### Option 3: Drag & Drop

```bash
# Build locally
npm run build

# Then drag the 'dist' folder to:
# https://app.netlify.com/drop
```

## 🏃 Local Development

```bash
# Clone the repository
git clone <your-repo-url>
cd <project-folder>

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## ⚙️ Environment Notes

- **No environment variables required** — this is a static site
- All data is bundled at build time
- External links point to GitHub and YouMind Gallery
- Ad scripts are embedded in `index.html`

## 🔧 Netlify Configuration

The project works out of the box with Netlify's default settings. If you need a `netlify.toml` for custom headers or redirects, create one at the project root:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## 📄 License

This portal is open source. The prompt content itself is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## 🙏 Credits

- Prompts curated from the community at [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2)
- Built with ❤️ using React, Vite, and Tailwind CSS
- Gallery powered by [YouMind.com](https://youmind.com)
