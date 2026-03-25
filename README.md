# Actor Portfolio Website

A bold, dramatic portfolio website for actors to showcase headshots, video clips, and professional information.

## Project Structure

```
actor-website/
├── index.html           # Main webpage
├── styles.css           # Website styling
├── media/
│   ├── headshots/       # Place your headshot images here
│   └── clips/           # Place your video clips here
└── README.md            # This file
```

## Setup Instructions

### 1. Add Your Media Files

#### Headshots
- Place your headshot images in `media/headshots/`
- Name them: `headshot-1.jpg`, `headshot-2.jpg`, etc.
- Supported formats: jpg, jpeg, png, webp
- Recommended size: 600x800px (3:4 aspect ratio)

#### Video Clips
- Place your video files in `media/clips/`
- Main reel: `reel.mp4` (featured at top of Reel section)
- Additional clips: `clip-1.mp4`, `clip-2.mp4`, `clip-3.mp4`
- Supported formats: mp4, webm, ogg

### 2. Customize Your Information

Edit `index.html` to:
- Replace "Your Name" with your actual name (appears in logo and multiple places)
- Update the "About Me" section with your bio
- Add your skills in the skills list
- Update contact information (email, phone)
- Modify the about section with your education and experience

Key sections to edit:
```html
<h1>Welcome to Your Portfolio</h1>  <!-- Line ~39 -->
<p>Professional Actor & Performer</p> <!-- Line ~40 -->

<!-- About section -->
<h3>Your Name</h3>                     <!-- Line ~124 -->
<p>Lorem ipsum...</p>                  <!-- Line ~125+ -->

<!-- Contact info -->
<p><strong>Email:</strong> your-email@example.com</p>  <!-- Line ~178 -->
<p><strong>Phone:</strong> (555) 123-4567</p>          <!-- Line ~179 -->
```

### 3. Open in Browser

Simply open `index.html` in your web browser to view your website.

## Design Features

- **Bold & Dramatic**: High contrast dark background with gold accents
- **Responsive**: Works on mobile, tablet, and desktop
- **Smooth Navigation**: Sticky header with smooth scroll links
- **Image Gallery**: Interactive headshots with hover effects
- **Video Support**: Main reel + clip grid
- **Professional Contact**: Contact form and info section

## Color Scheme

- Primary Dark: #0a0a0a (near black)
- Gold Accent: #d4af37 (dramatic gold)
- Red Accent: #c41e3a (action/drama)
- Light Text: #f5f5f5 (off white)

## Optional Enhancements

Future improvements you can request:
- Lightbox/modal for expanded image viewing
- More detailed project portfolio with descriptions
- Social media links
- Resume/CV download
- Better contact form (server-side processing)
- Dynamic gallery loading from directories
- Animation effects

## Browser Support

Works on all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contact Form Note

The current contact form uses `mailto:` which opens the user's email client. For a more professional experience, you can later set up backend processing.

---

**Ready to get started?**
1. Add your media files to the `media/` directories
2. Edit your information in `index.html`
3. Open `index.html` in your browser and share the link!
