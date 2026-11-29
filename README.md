# WallBrowser (https://wallbrowser.com)

<p align="center">
  <img src="https://github.com/user-attachments/assets/0e6b5822-0f39-4a4c-b047-6f4063de2267" width="900" alt="WallBrowser Demo">
</p>


A wallpaper browser for Wallhaven. Search by keyword, resolution, aspect ratio, and color, preview full screen, save favorites, and download a selection as a ZIP. No account required.

## ✨ Key Features

- **Zero Setup** - Works immediately with public API, no configuration required
- **Advanced Filtering** - Search by keywords, resolution (720p-8K), aspect ratio (13 options), color, categories
- **Cross-Page Selection** - Select wallpapers across multiple pages, view only selected, download all as ZIP
- **Random Discovery** - One-click random results via the **Random** sort option
- **Quick Preview** - Full-screen modal with keyboard navigation (arrow keys)
- **Favorites System** - Save wallpapers locally for quick access
- **API Key Support** - Optional: Add your API key via ⚙️ Settings modal
- **View Modes** - Switch between Cramped, Compact, Comfortable, Cozy, and Cinematic grid layouts
- **Keyboard Shortcuts** - Enter to search, Escape to close, Ctrl+A to select all, arrow keys to navigate
- **Smart Caching** - 5-minute API cache with auto-retry on failures
- **Responsive Design** - Works beautifully on desktop, tablet, and mobile

## 💡 Usage Tips

- **Random Search** - Choose **Random** in the Sort dropdown for instant surprise wallpapers
- **Cross-Page Selection** - Select wallpapers on multiple pages, click "Show selected →" to review all at once
- **Bulk Download** - Select wallpapers → "Download selected" → Get a ZIP with all images
- **Keyboard Navigation** - Use arrow keys in preview modal, Ctrl+A to select all visible
- **Favorites** - Save wallpapers with ♥ for quick access later (stored locally)
- **Search Similar** - Click "🔍 Similar" on any wallpaper to find visually similar ones

## ⚙️ API Key Setup (Optional)

Adding your own API key unlocks NSFW/Sketchy content and higher rate limits:

1. Click the **⚙️ Settings** button in the app
2. Get a free API key from [Wallhaven Settings](https://wallhaven.cc/settings/account) (requires account)
3. Paste it into the modal and click **Save Key**

Your API key is stored locally in your browser (localStorage) and never sent anywhere except Wallhaven.

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **JSZip** - ZIP file creation for bulk downloads
- **Wallhaven API** - Wallpaper source

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/BryantWelch/WallBrowser.git
cd WallBrowser

# Install dependencies
npm install

# Start development server
npm run dev

# Open http://localhost:5173
```

**That's it!** No API key setup required - the app works immediately.

### Build for Production

```bash
npm run build
# Output: dist/
```

## License

MIT

## 🙏 Credits

Wallpapers provided by [Wallhaven](https://wallhaven.cc) • Built with React + Vite
