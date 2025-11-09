# Avinash K - Portfolio Website

A modern, responsive portfolio website showcasing my work as a Full-Stack Web Developer with 3.5+ years of experience.

## 🎨 Features

### ✨ Design & UX

- **Modern Gradient Theme**: Beautiful gradient-based color scheme with cyan and blue tones
- **Dark/Light Mode**: Toggle between dark and light themes with smooth transitions
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Elegant animations and transitions throughout
- **Interactive Elements**: Hover effects, floating animations, and scroll-based reveals

### 📱 Sections

1. **Navigation Bar**

   - Fixed header with smooth scroll navigation
   - Theme toggle button
   - Responsive design

2. **Hero Section**

   - Animated introduction with gradient text
   - Call-to-action buttons
   - Download Resume functionality
   - Live code window preview

3. **About Me Section**

   - **NEW: Profile Card** with profile picture
   - Professional bio and current role
   - Quick stats (experience, projects, technologies)
   - "Open to Work" status badge
   - Quick action buttons (Download Resume, Contact, LinkedIn)

4. **Skills Section**

   - Categorized skill tags
   - Languages, Frontend, Backend, Databases, DevOps, AI, Libraries, Architecture
   - Interactive hover effects

5. **Experience Section**

   - Timeline-based layout
   - Detailed work history at Luru and Masai School
   - Key responsibilities and achievements

6. **Projects Section**

   - Featured project cards
   - AI SDR Agent (luru.ai)
   - Revenue Workspace Platform (luru.app)
   - Technology tags and descriptions

7. **Contact Section**
   - **Working Contact Form** with EmailJS integration
   - Contact information display
   - Social media links
   - Real-time email delivery

### 📧 Contact Form Features

- Real-time email notifications via EmailJS
- Form validation
- Loading states and success/error notifications
- Spam protection
- Professional email templates

## 🚀 Setup Instructions

### Prerequisites

- A modern web browser
- EmailJS account (for contact form functionality)

### Installation

1. **Clone or download the repository**

   ```bash
   cd avinash_portfolio
   ```

2. **Set up EmailJS for the contact form**

   - See `EMAILJS_SETUP.md` for detailed setup instructions
   - Quick reference available in `emailjs-config.txt`
   - Sample email template in `email-template-sample.html`

3. **Configure EmailJS in `index.html`**

   - Replace `YOUR_PUBLIC_KEY` with your EmailJS public key (line ~1929)
   - Replace `YOUR_SERVICE_ID` with your EmailJS service ID (line ~1965)
   - Replace `YOUR_TEMPLATE_ID` with your EmailJS template ID (line ~1965)

4. **Open the website**

   - Simply open `index.html` in your web browser
   - Or use a local server:

     ```bash
     # Using Python
     python -m http.server 8000

     # Using Node.js
     npx serve
     ```

5. **Test the contact form**
   - Fill out the form with test data
   - Click "Send Message"
   - Check your email (avinashk17avi@gmail.com)

## 📁 Project Structure

```
avinash_portfolio/
├── index.html                      # Main portfolio file (single-page application)
├── assets/
│   ├── Avinash K (Resume).pdf     # Your resume (downloadable)
│   └── profile pic.jpeg           # Your profile picture
├── README.md                       # This file
├── EMAILJS_SETUP.md               # Detailed EmailJS setup guide
├── emailjs-config.txt             # Quick reference for EmailJS IDs
└── email-template-sample.html     # Sample email template for EmailJS
```

## 🔧 Technologies Used

### Frontend

- **HTML5**: Semantic markup
- **CSS3**: Custom properties, gradients, animations, flexbox, grid
- **JavaScript**: Vanilla JS for interactivity
- **Font Awesome**: Icons
- **EmailJS**: Contact form email delivery

### Design

- Custom gradient color scheme
- Dark/light theme system
- Smooth animations and transitions
- Responsive design with mobile-first approach

## 🎨 Color Scheme

### Light Mode

- Primary: `#06b6d4` (Cyan)
- Secondary: `#3b82f6` (Blue)
- Accent: `#8b5cf6` (Purple)
- Background: `#ffffff` / `#f8fafc`
- Text: `#1f2937` / `#6b7280`

### Dark Mode

- Same gradients with adjusted backgrounds
- Background: `#0f172a` / `#1e293b` / `#334155`
- Text: `#f9fafb` / `#d1d5db`

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

## ✨ Key Features Implemented

### Profile Section (NEW)

- Profile picture with gradient border
- Professional bio
- Quick stats display
- "Open to Work" animated badge
- Action buttons (Resume, Contact, LinkedIn)
- Fully responsive design

### Contact Form Integration

- Real-time email delivery via EmailJS
- Form validation
- Loading states
- Success/error notifications
- Professional email templates
- Reply-to functionality

### User Experience

- Smooth scroll navigation
- Intersection Observer for scroll animations
- Theme persistence (localStorage)
- Optimized performance
- Accessible design

## 🔐 Security & Privacy

- EmailJS public key is safe to include in frontend code
- No sensitive data exposed
- Rate limiting through EmailJS
- Spam protection enabled
- No backend required

## 📧 Contact Information

- **Email**: avinashk17avi@gmail.com
- **Phone**: +91 9110434503
- **Location**: Bengaluru, Karnataka, India
- **LinkedIn**: [linkedin.com/in/avinash-k-8691021a8](https://www.linkedin.com/in/avinash-k-8691021a8/)
- **GitHub**: [github.com/avinashk17avi](https://github.com/avinashk17avi)

## 🚀 Deployment

This is a static website and can be deployed on:

- **GitHub Pages** (Free)
- **Netlify** (Free)
- **Vercel** (Free)
- **Firebase Hosting** (Free)
- Any web hosting service

### Quick Deploy to GitHub Pages:

1. Push code to GitHub repository
2. Go to Settings → Pages
3. Select branch and /root folder
4. Save and get your live URL!

## 📝 License

© 2024 Avinash K. All rights reserved.

## 🤝 Credits

- **Design & Development**: Avinash K
- **Icons**: Font Awesome
- **Email Service**: EmailJS
- **Fonts**: System fonts (Inter, Roboto, Helvetica Neue)

## 📞 Support

If you have any questions or need help:

1. Check the `EMAILJS_SETUP.md` for EmailJS configuration
2. Review the `emailjs-config.txt` for quick reference
3. Contact me at avinashk17avi@gmail.com

---

**Built with passion and modern web technologies** 💙

Last Updated: November 2024
