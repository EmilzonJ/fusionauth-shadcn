# FusionAuth Shadcn Theme

A modern, customizable FusionAuth theme built with Tailwind CSS 4 and Shadcn UI design system. This project provides a beautiful, accessible authentication UI that seamlessly integrates with FusionAuth while maintaining full customization through CSS variables.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.0-38bdf8)
![FusionAuth](https://img.shields.io/badge/FusionAuth-Compatible-f58320)

## ✨ Features

- 🎨 **Shadcn UI Design System** - Modern, accessible components styled with Tailwind CSS
- 🌗 **Dark Mode Support** - Built-in dark mode with CSS variables
- 🎯 **Fully Customizable** - Easy theming through CSS variables
- ⚡ **Tailwind CSS 4** - Latest Tailwind features and performance
- 🔄 **Live Reload** - Automatic synchronization with FusionAuth during development
- 📱 **Responsive** - Mobile-first design that works on all devices

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- [Bun](https://bun.sh/) (v1.0.0 or higher)
- [FusionAuth](https://fusionauth.io/) instance (local or remote)
- FusionAuth API key with theme management permissions

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/fusionauth-shadcn-theme.git
cd fusionauth-shadcn-theme
```

### 2. Install Dependencies

```bash
bun install
```

### 3. Configure FusionAuth Connection

Update the `package.json` file with your FusionAuth details:

```json
{
  "scripts": {
    "watch:theme": "fusionauth theme:watch YOUR_THEME_ID -k YOUR_FUSIONAUTH_API_KEY -h http://localhost:9011"
  }
}
```

Replace:
- `YOUR_THEME_ID` - Your FusionAuth theme ID (found in FusionAuth admin panel)
- `YOUR_FUSIONAUTH_API_KEY` - Your FusionAuth API key
- `http://localhost:9011` - Your FusionAuth instance URL

### 4. Start Development

Run both watchers in separate terminals:

**Terminal 1 - Tailwind CSS Watcher:**
```bash
bun run watch:tailwind
```
This watches `input.css` and generates `tpl/stylesheet.css` automatically.

**Terminal 2 - FusionAuth Theme Watcher:**
```bash
bun run watch:theme
```
This syncs your local theme files to your FusionAuth instance in real-time.

## 🎨 Customization

### Theme Colors

The theme is fully customizable through CSS variables in `input.css`. All colors use the OKLCH color space for better perceptual uniformity.

```css
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.13 0.028 261.692);
  --primary: oklch(0.541 0.281 293.009);
  --primary-foreground: oklch(0.969 0.016 293.756);
  --destructive: oklch(0.577 0.245 27.325);
  --info: oklch(54.6% 0.245 262.881);
  /* ... more variables */
}
```

### Using Shadcn Theme Generators

You can use Shadcn UI theme generators to quickly customize your theme:

1. **[Shadcn Themes](https://ui.shadcn.com/themes)** - Official Shadcn theme generator
2. **[Shadcn UI Theme Editor](https://tweakcn.com/editor/theme)** - Interactive theme builder

#### Steps to Apply a Generated Theme:

1. Visit a theme generator (e.g., https://tweakcn.com/editor/theme)
2. Customize colors to your preference
3. Copy the generated CSS variables
4. Paste them into `input.css` in the `:root` section
5. The Tailwind watcher will automatically rebuild your styles
6. The theme watcher will sync changes to FusionAuth

### Dark Mode

Dark mode is automatically supported. Customize dark mode colors in the `.dark` section:

```css
.dark {
  --background: oklch(0.13 0.028 261.692);
  --foreground: oklch(0.985 0.002 247.839);
  --primary: oklch(0.606 0.25 292.717);
  /* ... more dark mode variables */
}
```

### Border Radius

Adjust the global border radius:

```css
:root {
  --radius: 0.45rem; /* Default: 7.2px */
}
```

This automatically calculates all radius variants:
- `--radius-sm` (smaller)
- `--radius-md` (medium)
- `--radius-lg` (large)
- `--radius-xl` through `--radius-4xl` (extra large variants)

## 📁 Project Structure

```
fusionauth-shadcn-theme/
├── input.css                 # Main Tailwind CSS source file (customize here!)
├── tpl/                      # FusionAuth template files
│   ├── helpers.ftl          # Reusable FreeMarker macros
│   ├── stylesheet.css       # Generated Tailwind CSS (auto-generated)
│   ├── oauth2Authorize.ftl  # OAuth login page
│   ├── passwordForgot.ftl   # Password reset page
│   └── ...                  # Other FusionAuth templates
├── package.json             # Project dependencies and scripts
└── README.md               # This file
```

## 🛠️ Available Scripts

| Script | Description |
|--------|-------------|
| `bun run watch:tailwind` | Watch and compile Tailwind CSS changes |
| `bun run watch:theme` | Sync theme files to FusionAuth in real-time |

## 🎯 Component Styling

This theme includes styled versions of all FusionAuth components:

- ✅ Input fields with validation states
- ✅ Buttons (primary, secondary, destructive)
- ✅ Checkboxes with custom styling
- ✅ Select dropdowns
- ✅ Alert messages (info, error, success)
- ✅ Progress bars
- ✅ Form labels
- ✅ Links and navigation

## 🌐 Localization

The theme supports multiple languages. Localized messages are in:
- `tpl/localizedMessages.es.txt` (Spanish)
- Add more language files as needed

## 🔧 Advanced Configuration

### Custom Logo

To add your logo, update the `main` macro in `tpl/helpers.ftl`:

```ftl
  <div class="flex justify-center">
    <img src="path_to_your_logo" alt="Logo" class="h-24 w-auto"/>
  </div>
```

### Custom Animations

Add custom animations in `input.css`:

```css
@layer base {
  @keyframes yourAnimation {
    from { /* ... */ }
    to { /* ... */ }
  }
}
```

## 📝 Best Practices

1. **Always use CSS variables** - Don't hardcode colors; use the theme variables
2. **Test in both light and dark mode** - Ensure your customizations work in both modes
3. **Keep FusionAuth props intact** - Don't modify FreeMarker props to avoid breaking functionality
4. **Use semantic color names** - Use `primary`, `destructive`, etc., not specific color values
5. **Test on mobile devices** - The theme is responsive, but always verify on actual devices

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Shadcn UI](https://ui.shadcn.com/) - For the amazing design system
- [Tailwind CSS](https://tailwindcss.com/) - For the utility-first CSS framework
- [FusionAuth](https://fusionauth.io/) - For the authentication platform

## 📞 Support

If you encounter any issues or have questions:

1. Check the [FusionAuth documentation](https://fusionauth.io/docs)
2. Open an issue on GitHub
3. Join the FusionAuth community

## 🗺️ Roadmap
- [ ] More component variants
- [ ] Theme marketplace

---

Made with ❤️ for the FusionAuth community
