# Renew Electric LLC Website

A modern, professional website for Renew Electric LLC - a trusted electrical contractor serving Las Cruces, New Mexico.

## Features

- **Responsive Design**: Mobile-first approach that works beautifully on all devices
- **Professional Layout**: Clean, modern design that builds trust
- **Service Showcase**: Highlights all electrical services including solar, generators, and residential work
- **Customer Testimonials**: Features real Google reviews with 4.9-star rating
- **Contact Form**: Easy-to-use contact form for service requests
- **Smooth Animations**: Subtle animations that enhance user experience
- **SEO Optimized**: Proper meta tags and semantic HTML structure

## Services Highlighted

- Residential Electrical Work
- Solar Panel Installation
- Generator Installation (Generac)
- Lighting Solutions
- Appliance Installation
- Electrical Wiring

## Getting Started

### Prerequisites

No special prerequisites needed! This is a static website that can be opened directly in a browser.

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it!

### For Development

If you want to use a local server (recommended for development):

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

## File Structure

```
.
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Customization

### Colors

The color scheme can be customized in `styles.css` by modifying the CSS variables:

```css
:root {
    --primary-color: #FF6B35;
    --secondary-color: #004E89;
    --accent-color: #FFD23F;
    /* ... */
}
```

### Contact Information

Update the phone number and other contact details in `index.html`:
- Phone: `(575) 680-6411`
- Location: `Las Cruces, NM`
- Business hours

### Form Submission

The contact form currently uses a `mailto:` link. To integrate with a backend service:

1. Update the form submission handler in `script.js`
2. Replace the mailto functionality with your API endpoint
3. Add proper form validation and error handling

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2024 Renew Electric LLC. All rights reserved.

## Contact

**Renew Electric LLC**
- Phone: (575) 680-6411
- Location: Las Cruces, NM
- Hours: Monday-Friday 7:00 AM - 5:00 PM
