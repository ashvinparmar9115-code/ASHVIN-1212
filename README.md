# Computer Class Daily Vlog

A web-based platform for sharing daily video tutorials and lessons about computer science, programming, and technology concepts.

## 📁 Project Structure

```
├── index.html      # Main landing page
├── styles.css      # Stylesheet for the website
└── README.md       # Project documentation
```

## 🚀 Features

- **Clean, modern design** with gradient header
- **Responsive layout** that works on desktop, tablet, and mobile
- **Episode showcase** section displaying recent vlog episodes
- **About section** with project information
- **Contact form** for viewer inquiries and suggestions
- **Sticky navigation** for easy access to sections

## 📝 Getting Started

1. Clone this repository to your local machine
2. Open `index.html` in your web browser
3. Customize the content (episode titles, descriptions, etc.)
4. Update links to your actual vlog videos

## 🎨 Customization

### Adding Episodes
Edit the episode cards in the `index.html` file. Each episode follows this structure:

```html
<article class="episode">
    <h3>Episode Title</h3>
    <p class="date">Posted on [Date]</p>
    <p class="description">Episode description</p>
    <a href="#" class="watch-btn">Watch Episode</a>
</article>
```

### Updating Colors
The main color scheme uses purple/blue gradients. To change colors, modify the CSS variables in `styles.css`:
- Primary color: `#667eea`
- Secondary color: `#764ba2`

## 📱 Responsive Design

The website is fully responsive and includes:
- Mobile-friendly navigation
- Flexible grid layouts
- Touch-friendly buttons and forms

## 📧 Contact Form

The contact form is a placeholder. To make it functional, you'll need to:
1. Set up a backend service (e.g., Node.js, Python, PHP)
2. Connect it to an email service or database
3. Update the form's `action` attribute

## 📄 License

This project is open source and available to all.

## 🤝 Contributions

Feel free to fork, modify, and improve this project. Suggestions for new episodes or features are welcome!

---

**Happy learning! 📚✨**
