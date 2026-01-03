# Mad Diff Kutz - Barbershop Website

A modern, responsive website for Mad Diff Kutz barbershop with a sleek urban aesthetic.

## Features

- **Modern Design**: Clean, contemporary design with dark theme and vibrant accents
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Animations**: Engaging scroll animations and transitions
- **Service Showcase**: Display of all barbershop services with pricing
- **Gallery Section**: Visual showcase of work (ready for your images)
- **Booking Form**: Contact form for appointment requests
- **Social Media Integration**: Links to Instagram and other social platforms

## Files Structure

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - Interactive features and animations
- `README.md` - This file

## Customization

### Adding Your Images

Replace the gradient placeholders in the gallery section with your actual images:

1. Add your images to an `images` folder
2. Update the `.gallery-image` background styles in `styles.css` or use `<img>` tags in `index.html`

### Updating Contact Information

Edit the contact section in `index.html`:
- Phone number
- Email address
- Physical address
- Business hours

### Connecting the Booking Form

The booking form currently shows an alert. To make it functional:

1. Set up a backend service (e.g., Formspree, Netlify Forms, or your own API)
2. Update the form submission handler in `script.js`

### Color Scheme

The color scheme can be customized in `styles.css` under the `:root` variables:
- `--primary-color`: Main dark color
- `--secondary-color`: Accent orange (#ff6b35)
- `--accent-color`: Secondary accent (#f7931e)

## Usage

Simply open `index.html` in a web browser to view the website. For development, you can use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server
```

Then visit `http://localhost:8000` in your browser.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This website template is created for Mad Diff Kutz barbershop.

