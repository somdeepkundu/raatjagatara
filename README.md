# রাত জাগা তারা | Night Awake Stars

A beautiful, dark-themed GitHub Pages website for Bengali poetry and abstract thoughts.

## 🌙 Features

- **Dark & Moody Theme**: Night-inspired design with twinkling stars background
- **Bengali Typography**: Beautiful fonts (Noto Sans Bengali, Playfair Display, Poppins)
- **Aesthetic Colors**: Gold accents, teal, and purple gradients on a dark canvas
- **Fully Responsive**: Works perfectly on mobile, tablet, and desktop
- **Smooth Animations**: Subtle transitions, hovering effects, and twinkling stars
- **Organized Sections**: Poetry, Diary, Abstract thoughts categorized beautifully
- **Social Links**: Connected to your portfolio, LinkedIn, GitHub, and main blog

## 🚀 How to Deploy to GitHub Pages

### Step 1: Create a Repository
1. Go to GitHub: https://github.com/new
2. Create a new repository named: **somdeepkundu.github.io**
3. Make sure it's **Public**
4. Don't initialize with README (we'll push our files)

### Step 2: Upload the Files
You have two options:

#### Option A: Using Git (Recommended)
```bash
# Clone the repository
git clone https://github.com/somdeepkundu/somdeepkundu.github.io.git
cd somdeepkundu.github.io

# Copy the index.html file here
# (Paste the index.html file into this directory)

# Add, commit, and push
git add .
git commit -m "Initial commit: Add রাত জাগা তারা website"
git push origin main
```

#### Option B: Using GitHub Web Interface
1. Go to your new repository
2. Click "Add file" → "Upload files"
3. Drag and drop the `index.html` file
4. Click "Commit changes"

### Step 3: Access Your Site
Visit: **https://somdeepkundu.github.io**

Your site should be live! 🎉

## 📝 Customization

### Change Content
Open `index.html` and look for these sections:
- **Posts**: Find `<div class="post-card">` sections to add/edit posts
- **About**: Update the about section with your bio
- **Links**: Modify social links in the footer

### Change Colors
Look for `:root` in the `<style>` section:
```css
:root {
    --bg-dark: #0a0e27;        /* Main background */
    --accent-gold: #d4af37;    /* Gold accents */
    --accent-teal: #4a9b8e;    /* Teal accents */
    --accent-purple: #8b6bb6;  /* Purple accents */
    /* ... other colors ... */
}
```

### Change Fonts
The site uses Google Fonts:
- **Display**: Playfair Display (for titles)
- **Bengali**: Noto Sans Bengali (for Bengali text)
- **Utility**: Poppins (for captions and UI)

To use different fonts, update the `<link>` tag in the `<head>`.

## 📱 Responsive Design
- Fully responsive for mobile, tablet, and desktop
- Touch-friendly navigation
- Optimized images for all screen sizes

## ✨ Features Explained

### Animated Stars Background
- Automatically generates 50-100 stars depending on screen size
- Each star has a twinkling animation
- Uses CSS keyframes for smooth performance

### Smooth Navigation
- Click navigation links to smoothly scroll to sections
- Active link highlighting
- Sticky navigation bar

### Hover Effects
- Post cards lift up when hovered
- Color transitions on links
- Smooth border color changes

## 🎨 Design Decisions

This design was created specifically for "রাত জাগা তারা":

1. **Dark Theme**: Reflects the "রাত জাগা" (night awake) theme
2. **Star Background**: Represents the "তারা" (stars) in the title
3. **Gold Accents**: Symbolizes the light of stars in the dark
4. **Bengali Typography**: Honors the Bengali language and culture
5. **Poetic Layout**: Simple yet elegant, letting the content shine

## 🔗 Quick Links

- **Main Blog**: https://raatjaga.wordpress.com/
- **Portfolio**: https://www.somdeepkundu.in/
- **LinkedIn**: https://linkedin.com/in/somdeep-kundu
- **GitHub**: https://github.com/somdeepkundu

## 📄 License

This website design is personal and created with love for Bengali literature and poetry.

---

**Created with 💫 and ☕ at night** 🌙

For any questions or customizations, feel free to reach out!
