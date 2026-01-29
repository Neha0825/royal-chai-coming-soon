# Royal Chai - Coming Soon Landing Page

A beautiful, elegant "Coming Soon" landing page for Royal Chai, a premium instant chai tea premix brand inspired by royal Indian households.

## Features

- ✨ Royal, elegant design with warm tones (golds, deep browns, creams)
- 📱 Fully responsive design for all devices
- 📧 Email signup form with validation
- 🎨 Smooth animations and transitions
- 🔗 Social media icons
- ⚡ Built with React and Vite for optimal performance

## Design Choices

The landing page embodies the royal Indian aesthetic through a sophisticated color palette of gold (#d4af37), deep browns (#1a0f0a, #2d1810), and cream tones (#f5e6d3). The design features elegant typography using Playfair Display for headings (conveying tradition and elegance) and Inter for body text (ensuring readability). Subtle animations, gradient backgrounds, and decorative elements create a warm, luxurious atmosphere that reflects the premium nature of the product while maintaining a clean, modern interface.

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd royal-chai-coming-soon
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory, ready for deployment.

## Deployment

### Netlify

1. Build the project: `npm run build`
2. Drag and drop the `dist` folder to [Netlify](https://app.netlify.com/drop)
3. Or connect your GitHub repo to Netlify for automatic deployments

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory
3. Follow the prompts to deploy

### GitHub Pages

1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to `package.json`:
```json
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```
3. Run `npm run deploy`

## Project Structure

```
royal-chai-coming-soon/
├── src/
│   ├── App.jsx          # Main component
│   ├── App.css          # Component styles
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles
├── index.html           # HTML template
├── package.json         # Dependencies
├── vite.config.js       # Vite configuration
└── README.md            # This file
```

## Customization

### Adding Your Logo

Replace the logo placeholder in `src/App.jsx`:
- Remove the `<svg>` element inside `.logo-placeholder`
- Add your logo image: `<img src="/path/to/logo.png" alt="Royal Chai Logo" />`

### Updating Social Media Links

Update the `href` attributes in the social icons section of `src/App.jsx` with your actual social media URLs.

### Email Integration

The email form currently logs to console. To integrate with a backend:
1. Update the `handleSubmit` function in `src/App.jsx`
2. Add your API endpoint to handle email submissions

## Technologies Used

- React 18
- Vite
- CSS3 (with animations and gradients)
- Google Fonts (Playfair Display, Inter)

## License

This project is open source and available under the MIT License.

