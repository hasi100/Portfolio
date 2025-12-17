# Modern Interactive API Cards Widget

A fully functional, animated API cards component designed for Elementor HTML widgets.

## 🎨 Features

- **Modern Design**: Rounded corners, subtle shadows, gradient overlays
- **Smooth Animations**: Horizontal auto-scrolling carousel with pause-on-hover
- **Interactive Hover Effects**: Scale-up and glow effects on card hover
- **3 Performance Stats**: Response time, Success rate, Cache hit rate
- **Scrollable Code Panel**: JSON/code display with syntax highlighting
- **Terminal-style Header**: Mac OS-style dots on code panels
- **Fully Responsive**: Mobile-friendly design
- **Pure HTML/CSS/JS**: No frameworks required
- **Elementor Compatible**: Ready to paste into HTML widget

## 📁 Files

1. **api-cards-widget.html** - Full HTML document (for testing in browser)
2. **api-cards-elementor-snippet.html** - Elementor-ready snippet (recommended)
3. **API-CARDS-README.md** - This documentation

## 🚀 How to Use in Elementor

### Method 1: Using the Elementor-Ready Snippet (RECOMMENDED)

1. Open your WordPress site with Elementor
2. Edit the page where you want to add the API cards
3. Add a new **HTML widget** from the Elementor sidebar
4. Open the file: `api-cards-elementor-snippet.html`
5. Copy **EVERYTHING** from that file
6. Paste it into the HTML widget
7. Click **Update** to save your changes

### Method 2: Testing Locally First

1. Open `api-cards-widget.html` in your browser
2. Test the animations and hover effects
3. Once satisfied, copy the content from `api-cards-elementor-snippet.html`
4. Paste into Elementor HTML widget

## 🎯 Customization Guide

### Changing API Data

To add your own APIs, modify the HTML structure:

```html
<div class="api-card fade-in">
    <div class="api-card-header">
        <h3 class="api-name">Your API Name</h3>
        <span class="api-status live">Live</span> <!-- or .beta or .version -->
    </div>

    <div class="api-stats">
        <div class="stat-block">
            <div class="stat-label">Response</div>
            <div class="stat-value">45ms</div>
        </div>
        <!-- Add more stat blocks -->
    </div>

    <div class="api-code-panel">
        <!-- Your JSON response -->
    </div>
</div>
```

### Status Badge Colors

Available status classes:
- `.live` - Green (for live/production APIs)
- `.beta` - Yellow (for beta/testing APIs)
- `.version` - Blue (for versioned APIs)

### Animation Speed

To change scroll speed, modify the animation duration in CSS:

```css
.api-cards-carousel {
    animation: scroll-horizontal 30s linear infinite; /* Change 30s */
}
```

- Slower scroll: Increase value (e.g., 45s)
- Faster scroll: Decrease value (e.g., 20s)

### Card Width

To change card width:

```css
.api-card {
    width: 380px; /* Change this value */
    min-width: 380px; /* Change this value */
}
```

### Background Colors

Main wrapper background:
```css
.api-cards-wrapper {
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
}
```

Card background:
```css
.api-card {
    background: linear-gradient(145deg, #1e293b 0%, #334155 100%);
}
```

### Stat Colors

Modify stat value colors:
```css
.stat-block:nth-child(1) .stat-value {
    color: #3b82f6; /* Blue */
}
.stat-block:nth-child(2) .stat-value {
    color: #10b981; /* Green */
}
.stat-block:nth-child(3) .stat-value {
    color: #8b5cf6; /* Purple */
}
```

## 📱 Responsive Breakpoints

The widget automatically adjusts for mobile devices:

- **Desktop**: 380px card width
- **Mobile (< 768px)**: 320px card width

To modify breakpoints, edit:

```css
@media (max-width: 768px) {
    /* Mobile styles */
}
```

## 🔧 Advanced Customization

### Remove Auto-Scroll

To disable automatic scrolling:

```css
.api-cards-carousel {
    animation: none; /* Remove this line or set to 'none' */
}
```

### Change Hover Effects

Modify the hover transform:

```css
.api-card:hover {
    transform: translateY(-10px) scale(1.02); /* Adjust values */
}
```

### Add More Cards

For infinite scrolling to work seamlessly:
1. Add your 3 unique cards first
2. Duplicate all 3 cards below the originals
3. This creates the seamless loop effect

## 🎨 Color Palette Reference

**Background Colors:**
- Primary Dark: `#0f172a`
- Secondary Dark: `#1e293b`
- Card Background: `#334155`

**Status Colors:**
- Live/Success: `#10b981` (Green)
- Beta/Warning: `#fbbf24` (Yellow)
- Version/Info: `#3b82f6` (Blue)

**Text Colors:**
- Primary Text: `#f1f5f9`
- Secondary Text: `#cbd5e1`
- Muted Text: `#94a3b8`

**Syntax Highlighting:**
- JSON Keys: `#60a5fa` (Light Blue)
- Strings: `#34d399` (Green)
- Numbers: `#fbbf24` (Yellow)
- Booleans: `#f472b6` (Pink)

## 🐛 Troubleshooting

### Cards Not Appearing
- Ensure you copied the entire snippet including `<style>` and `<script>` tags
- Check that Elementor's HTML widget is set to "Before/After" mode if needed

### Animation Not Working
- Clear browser cache
- Check if JavaScript is enabled in your browser
- Verify no CSS conflicts with your theme

### Cards Too Wide on Mobile
- The responsive design should activate automatically at 768px
- Check if your theme has conflicting media queries

### Scrolling Too Fast/Slow
- Adjust the animation duration in the CSS (see Customization Guide)

## 💡 Tips

1. **Test Locally**: Always test the full HTML file in a browser before adding to Elementor
2. **Backup**: Save a copy of your customized code before making major changes
3. **Performance**: The code uses CSS animations for optimal performance
4. **Browser Support**: Works in all modern browsers (Chrome, Firefox, Safari, Edge)
5. **Infinite Loop**: Keep the duplicated cards for seamless scrolling effect

## 📊 Example API Data

The snippet includes 3 example APIs:

1. **User Auth API** - Live status, 45ms response
2. **Payment API** - v2.0, 120ms response
3. **Analytics API** - Beta status, 230ms response

Replace these with your actual API data and metrics.

## 🔗 Related Resources

- [Elementor HTML Widget Documentation](https://elementor.com/help/html-widget/)
- [CSS Animations Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)

---

**Created for Elementor HTML Widget**
Version: 1.0
Last Updated: 2025-12-17
