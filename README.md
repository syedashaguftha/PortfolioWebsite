# Portfolio Website

A modern, responsive portfolio website built with React, Vite, and Framer Motion.

## Features

- **Responsive Design**: Mobile-first approach ensuring perfect display across all devices
- **Dark/Light Theme**: Toggle between dark and light themes with system preference detection
- **Smooth Animations**: Beautiful animations powered by Framer Motion
- **Interactive 3D Card**: Eye-catching hero section with 3D interactive elements
- **Contact Form**: Functional contact form with validation
- **Modern UI**: Clean, professional design with gradient accents
- **Performance Optimized**: Built with Vite for fast loading and optimal performance

## Sections

1. **Header**: Sticky navigation with smooth scrolling and theme toggle
2. **Hero**: Introduction with call-to-action buttons and interactive 3D card
3. **Projects**: Showcase of featured projects with hover effects and links
4. **Skills**: Technology stack with animated progress bars and skill categories
5. **Contact**: Contact form with validation and social media links

## Tech Stack

- **Frontend**: React 18, JSX
- **Build Tool**: Vite
- **Animations**: Framer Motion
- **Styling**: CSS3 with CSS Custom Properties
- **Icons**: Emoji-based icons for universal compatibility

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository or download the project files

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Customization

### Personal Information

Update the following files with your personal information:

1. **src/components/Header.jsx**: Update the logo/name
2. **src/components/Hero.jsx**: Update name, title, and description
3. **src/components/Projects.jsx**: Replace with your actual projects
4. **src/components/Skills.jsx**: Update with your skills and experience
5. **src/components/Contact.jsx**: Update contact information and social links
6. **index.html**: Update the title and meta information

### Colors and Theme

The color scheme can be customized by modifying the CSS custom properties in `src/index.css`:

```css
:root {
  --accent-primary: #3b82f6;
  --accent-secondary: #8b5cf6;
  /* Add more customizations */
}
```

### Adding Your Profile Image

1. Add your profile image to the `public` directory
2. Update the `src/components/Hero.jsx` file to use your image:
   ```jsx
   <img src="/your-image.jpg" alt="Your Name" />
   ```

### Social Media Links

Update the social links in `src/components/Contact.jsx` with your actual profiles.

## Project Structure

```
src/
├── components/          # React components
│   ├── Header.jsx      # Navigation header
│   ├── Hero.jsx        # Hero section
│   ├── Projects.jsx    # Projects showcase
│   ├── Skills.jsx      # Skills section
│   └── Contact.jsx     # Contact form
├── contexts/           # React contexts
│   └── ThemeContext.jsx # Theme management
├── App.jsx             # Main app component
├── App.css            # Component styles
├── index.css          # Global styles
└── main.jsx           # App entry point
```

## Browser Support

- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Feel free to fork this project and customize it for your own use. If you have suggestions for improvements, please feel free to create an issue or submit a pull request.

---

Built with ❤️ using React and Framer Motion
