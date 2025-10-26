# Static Blog for cataloguethisweek.com

This project is a fully static, responsive blog website built exclusively with HTML and CSS. It was designed to be a content-rich platform for "cataloguethisweek.com", focusing on SEO and a clean user experience.

## Project Choices

- **Language:** Russian
- **Theme:** Dark Mode Elegance
- **Font:** Poppins (Sans-Serif)
- **Tone of Voice:** Informative & Straightforward

## Features

- **Purely Static:** Built with only HTML5 and CSS3. No JavaScript, frameworks, or external libraries (except Google Fonts).
- **Responsive Design:** Mobile-first approach using CSS Flexbox and Grid for a seamless experience on all devices.
- **SEO Optimized:** Utilizes semantic HTML tags (`<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`), unique meta descriptions, and proper heading structure on every page.
- **Multi-Page Architecture:** Includes a homepage, offers, about, contact, and individual pages for each blog article.
- **Consistent UI/UX:** A consistent dark-mode theme, navigation, and layout are maintained across all pages.
- **Engaging Design:** Features hover effects, smooth transitions, and a clean, professional layout to enhance user interaction.

## File Structure

The project is organized into a clear and scalable structure:

```
/
|-- index.html              # Homepage
|-- offers.html             # Offers overview page
|-- about.html              # About Us page
|-- contact.html            # Contact page
|-- styles.css              # Single stylesheet for the entire site
|-- article-*.html          # Individual blog article pages
|-- README.md               # This documentation file
```

## How to Use

1.  **Deployment:** Since this is a purely static site, you can deploy it on any static web host (like GitHub Pages, Netlify, Vercel, or a simple Apache/Nginx server).
2.  **Customization:**
    -   **Styling:** All visual aspects can be modified in `styles.css`. CSS variables are used for easy changes to the color palette and fonts.
    -   **Content:** To add or edit content, simply modify the HTML files directly.
    -   **New Articles:** To add a new article, create a new `article-your-topic.html` file, copy the structure from an existing article page, and update the content. Remember to link to it from the `index.html` homepage and other relevant articles.
