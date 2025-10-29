# David Nguyen - Portfolio Website

A modern and responsive portfolio website showcasing my skills, projects, and experience as a Web Developer.

![Portfolio Preview](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 🌟 Features

- ✨ **Modern Design** - Clean and professional UI/UX
- 📱 **Fully Responsive** - Works perfectly on all devices (mobile, tablet, desktop)
- 🎨 **Gradient Colors** - Beautiful color schemes and animations
- ⚡ **Smooth Animations** - Interactive hover effects and transitions
- 🔗 **Social Media Integration** - Direct links to GitHub, LinkedIn, and more
- 📧 **Contact Form** - Easy way for visitors to get in touch
- 🎯 **Navigation Menu** - Responsive hamburger menu for mobile

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox and Grid
- **JavaScript** - Interactive functionality
- **Font Awesome** - Icons library

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
└── README.md          # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Git installed on your machine
- A GitHub account
- A Render account (for deployment)

### Local Development

1. **Clone the repository:**
```bash
git clone https://github.com/ThuanNgcodelor/portfolio.git
cd portfolio
```

2. **Open the project:**
Simply open `index.html` in your browser:
```bash
# Windows
start index.html

# Mac
open index.html

# Linux
xdg-open index.html
```

That's it! No build process required. 🎉

## 🌐 Deploy to Render

Follow these steps to deploy your portfolio to Render for FREE:

### Step 1: Prepare Your Repository

1. **Initialize Git** (if not already done):
```bash
cd portfolio
git init
```

2. **Add and commit your files:**
```bash
git add .
git commit -m "Initial commit - Portfolio website"
```

3. **Create a new repository on GitHub:**
   - Go to [GitHub](https://github.com)
   - Click "New repository"
   - Name it `portfolio` (or any name you prefer)
   - Do NOT initialize with README (we already have one)
   - Click "Create repository"

4. **Push to GitHub:**
```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

### Step 2: Deploy on Render

1. **Sign up/Login to Render:**
   - Go to [https://render.com](https://render.com)
   - Sign up for a free account
   - Connect your GitHub account

2. **Create a New Static Site:**
   - Click the **"New +"** button (top right)
   - Select **"Static Site"**

3. **Connect Your Repository:**
   - Select your portfolio repository
   - Click **"Connect"**

4. **Configure Build Settings:**
   - **Name:** `your-portfolio` (or any name you prefer)
   - **Branch:** `main`
   - **Build Command:** Leave blank (static HTML)
   - **Publish Directory:** `.` (just a dot)

5. **Deploy:**
   - Click **"Create Static Site"**
   - Wait 2-3 minutes for deployment
   - You'll get a URL like: `https://your-portfolio.onrender.com`

### Step 3: Update Your Site

Every time you make changes:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

Render will automatically redeploy your site! 🎉

## 🎨 Customization Guide

### Change Colors

Edit `styles.css` and modify CSS variables:

```css
:root {
    --primary-color: #6366f1;      /* Main color */
    --secondary-color: #8b5cf6;    /* Secondary color */
    --dark-bg: #0f172a;            /* Dark background */
    --light-bg: #f8fafc;           /* Light background */
}
```

### Update Personal Information

Open `index.html` and update:

1. **Name and Title** (lines 38-40):
```html
<h1 class="hero-title">
    Hi, I'm <span class="gradient-text">Your Name</span>
</h1>
```

2. **Email** (line 333):
```html
<p>your.email@example.com</p>
```

3. **Social Links** (lines 50-61):
```html
<a href="YOUR_GITHUB_URL" target="_blank" title="GitHub">
```

4. **Projects** - Update project names, descriptions, and GitHub links

### Add Your Photo

1. Add your photo to the project folder (e.g., `photo.jpg`)
2. In `index.html`, find the hero-image section (around line 64)
3. Replace the avatar-container with:
```html
<div class="hero-image">
    <img src="photo.jpg" alt="Your Name" class="profile-photo">
</div>
```

## 📊 Skills Section

The skills section includes 13 technologies with color-coded badges:

- ☕ Java
- #️⃣ C#
- 🔷 ASP.NET Core
- 🍃 Spring Boot
- 🧩 Microservices
- 🔑 JWT
- 📊 Redis
- 📡 Apache Kafka
- 🐋 Docker
- 🗄️ MySQL
- 💾 Microsoft SQL Server
- ⚛️ React
- 🎮 Unity

To add more skills, copy a skill card in `index.html` and add corresponding CSS in `styles.css`.

## 🔧 Troubleshooting

### Website not displaying correctly on Render

- ✅ Check that **Publish Directory** is set to `.` (a single dot)
- ✅ Ensure `index.html` is in the root directory
- ✅ Check build logs in Render Dashboard

### CSS/JS not loading

- ✅ Verify file paths in `index.html`
- ✅ Ensure all files are pushed to GitHub
- ✅ Hard refresh browser (Ctrl + F5 / Cmd + Shift + R)

### Links not working

- ✅ Check all `href` attributes
- ✅ Update social media URLs
- ✅ Test navigation menu

## 📱 Responsive Breakpoints

The site is responsive at these breakpoints:

- **Mobile:** 320px - 600px
- **Tablet:** 601px - 968px
- **Desktop:** 969px+

## 🌟 Future Enhancements

Planned features for future updates:

- [ ] Dark/Light mode toggle
- [ ] Blog section
- [ ] Project filter by technology
- [ ] Animated statistics counter
- [ ] Multi-language support (Vietnamese/English)
- [ ] Contact form backend integration
- [ ] Google Analytics integration

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Contact

**David Nguyen (ThuanNgcodelor)**

- 🌐 Website: [your-portfolio.onrender.com](https://your-portfolio.onrender.com)
- 💼 GitHub: [@ThuanNgcodelor](https://github.com/ThuanNgcodelor)
- 📧 Email: your.email@example.com

## 🙏 Acknowledgments

- Icons by [Font Awesome](https://fontawesome.com)
- Fonts by Google Fonts
- Deployed on [Render](https://render.com)

---

**Made with ❤️ and ☕ by David Nguyen**

⭐ If you like this project, please give it a star on GitHub!

## 🚀 Quick Commands Cheat Sheet

```bash
# Clone repository
git clone https://github.com/ThuanNgcodelor/portfolio.git

# Navigate to project
cd portfolio

# Open in browser
start index.html  # Windows
open index.html   # Mac

# Initialize git (if needed)
git init

# Add all files
git add .

# Commit changes
git commit -m "Your message here"

# Push to GitHub
git push origin main

# Check git status
git status

# View commit history
git log --oneline
```

## 💡 Tips

- ✅ Test on multiple browsers (Chrome, Firefox, Safari, Edge)
- ✅ Use Chrome DevTools for debugging (F12)
- ✅ Optimize images before adding them
- ✅ Keep commits small and descriptive
- ✅ Update your portfolio regularly with new projects
- ✅ Add Google Analytics to track visitors

## 🎓 Learning Resources

If you want to learn more about web development:

- [MDN Web Docs](https://developer.mozilla.org)
- [W3Schools](https://www.w3schools.com)
- [CSS Tricks](https://css-tricks.com)
- [JavaScript.info](https://javascript.info)

---

**Happy Coding! 🚀**

