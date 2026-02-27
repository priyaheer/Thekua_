# 🎉 Royal Bengal Thekua - Premium Product Website

A premium, production-ready, mobile-first product website for selling traditional Bihar Thekua online. Built with pure HTML5, CSS3, and Vanilla JavaScript - no frameworks required!

## 🌟 Features

### ✨ Design & UI
- **Premium Traditional Theme** - Brown, Gold, and Cream color palette
- **Mobile-First Responsive** - Perfect on all devices
- **Smooth Animations** - Scroll animations, hover effects, and transitions
- **Modern Layout** - Flexbox and CSS Grid
- **Elegant Typography** - Playfair Display + Poppins fonts
- **Professional Spacing** - Consistent hierarchy and visual flow

### 🛠️ Functionality
- **Sticky Navigation** - Always accessible menu
- **Mobile Hamburger Menu** - Touch-friendly navigation
- **Scroll Animations** - Elements fade in on scroll
- **3D Product Rotation** - Interactive 360° view
- **Shopping Cart System** - LocalStorage-based cart
- **WhatsApp Integration** - Direct ordering via WhatsApp
- **Lazy Loading** - Optimized image loading
- **Back to Top Button** - Quick navigation
- **Smooth Scrolling** - Enhanced user experience
- **SEO Optimized** - Meta tags and semantic HTML

### 📱 Sections Included
1. Sticky Navbar
2. Hero Section with CTA buttons
3. Trust & Location (with Google Maps)
4. Products Grid (6 product cards)
5. Product Video Section
6. Marketplace Integration (Amazon, Flipkart, Meesho, WhatsApp)
7. 3D Product View
8. Customer Reviews (6 testimonials)
9. Why Choose Us (6 features)
10. Sticky Bottom Buy Bar (Mobile)
11. Comprehensive Footer
12. Back to Top Button

## 📂 Project Structure

```
thekua/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling (Mobile-first)
├── js/
│   └── script.js       # Interactive features
├── images/             # Product images (add your images here)
└── README.md           # Documentation
```

## 🚀 Quick Start

### 1. Setup
Simply open `index.html` in your web browser. No build process required!

```bash
# Using Python's built-in server
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Or just open the file directly
# Open index.html in your browser
```

### 2. Customization

#### Update Contact Information
In `index.html`, replace all instances of:
- Phone: `+919876543210`
- Email: `info@royalbengalthekua.com`
- WhatsApp link: Update the phone number in all WhatsApp URLs

#### Add Your Product Images
Replace placeholder images in `index.html`:
```html
<!-- Find and replace these URLs -->
<img src="https://via.placeholder.com/400x400/8B4513/FFFFFF?text=Classic+Thekua"
     alt="Classic Thekua">
```

With your actual product images:
```html
<img src="images/classic-thekua.jpg" alt="Classic Thekua">
```

#### Update Colors
In `css/styles.css`, modify the CSS variables:
```css
:root {
    --primary-brown: #8B4513;
    --gold: #FFD700;
    --cream: #FFF8DC;
    /* Customize these colors */
}
```

#### Update Google Maps
In `index.html`, replace the Google Maps embed URL (line ~246):
```html
<iframe src="YOUR_GOOGLE_MAPS_EMBED_URL"></iframe>
```

#### Update YouTube Video
Replace the video embed URL (line ~387):
```html
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID"></iframe>
```

## 🎨 Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Primary Brown | `#8B4513` | Main brand color |
| Dark Brown | `#654321` | Text, headers |
| Gold | `#FFD700` | Accents, CTAs |
| Dark Gold | `#DAA520` | Hover states |
| Cream | `#FFF8DC` | Backgrounds |
| Light Cream | `#FFFAF0` | Alternate sections |

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1023px
- **Desktop**: ≥ 1024px

## 🔧 JavaScript Features

### Shopping Cart
```javascript
// Add to cart (automatic on button click)
// View cart in console
window.getCart();

// Clear cart
window.clearCart();
```

### WhatsApp Integration
```javascript
// Open WhatsApp with product details
window.openWhatsAppWithProduct('Product Name', 'Price');
```

## 📊 Performance Optimization

- ✅ Lazy loading images
- ✅ Minified icon library (Font Awesome CDN)
- ✅ Optimized animations (CSS instead of JS)
- ✅ Intersection Observer for scroll animations
- ✅ LocalStorage for cart persistence
- ✅ Semantic HTML for SEO

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 Dependencies

### External Resources (CDN)
- **Google Fonts**: Playfair Display & Poppins
- **Font Awesome**: v6.4.0 (Icons)

No build tools or package managers required!

## 🛒 E-commerce Integration

### Current Setup
- LocalStorage-based cart
- WhatsApp direct ordering
- Marketplace links (Amazon, Flipkart, Meesho)

### Future Integration Options
- **Payment Gateway**: Razorpay, PayU, Instamojo
- **Backend**: Node.js + Express, PHP
- **Database**: MongoDB, MySQL
- **CMS**: WordPress with WooCommerce

## 📈 SEO Checklist

✅ Semantic HTML5 elements  
✅ Meta description and keywords  
✅ Open Graph tags for social sharing  
✅ Alt text on all images  
✅ Proper heading hierarchy (H1, H2, H3)  
✅ Fast loading time  
✅ Mobile-responsive  
✅ Clean URL structure  

### Additional SEO Improvements
Add these files to improve SEO:
- `robots.txt`
- `sitemap.xml`
- Schema markup for products
- Analytics (Google Analytics)

## 🔐 Security Best Practices

- ✅ No inline JavaScript
- ✅ External scripts at end of body
- ✅ HTTPS recommended for production
- ✅ Content Security Policy (add in production)
- ✅ Input validation (for future forms)

## 📝 Content Management

### Adding New Products
1. Copy a product card block in `index.html`
2. Update image, name, price, weight, description
3. Set unique `data-product` and `data-price` attributes

Example:
```html
<div class="product-card animate-on-scroll">
    <div class="product-image">
        <img src="images/new-product.jpg" alt="New Product">
        <div class="product-badge">New</div>
    </div>
    <div class="product-info">
        <h3 class="product-name">New Product Name</h3>
        <div class="product-price">
            <span class="price">₹299</span>
            <span class="weight">500g</span>
        </div>
        <p class="product-description">Description here</p>
        <button class="buy-btn" data-product="New Product" data-price="299">
            <i class="fas fa-shopping-cart"></i> Add to Cart
        </button>
    </div>
</div>
```

### Adding Customer Reviews
Copy a review card and update details:
```html
<div class="review-card animate-on-scroll">
    <div class="review-header">
        <div class="reviewer-info">
            <div class="reviewer-avatar">
                <i class="fas fa-user"></i>
            </div>
            <div>
                <h4 class="reviewer-name">Customer Name</h4>
                <p class="reviewer-location">City, State</p>
            </div>
        </div>
        <div class="rating">
            <i class="fas fa-star"></i>
            <i class="fas fa-star"></i>
            <i class="fas fa-star"></i>
            <i class="fas fa-star"></i>
            <i class="fas fa-star"></i>
        </div>
    </div>
    <p class="review-text">Customer testimonial text here...</p>
    <div class="review-date">Date</div>
</div>
```

## 🚀 Deployment

### Option 1: Static Hosting (Recommended)
- **Netlify**: Drag and drop folder
- **Vercel**: Connect GitHub repo
- **GitHub Pages**: Push to gh-pages branch
- **Firebase Hosting**: `firebase deploy`

### Option 2: Traditional Hosting
- Upload all files via FTP
- Ensure proper file permissions
- Configure domain and SSL

### Deployment Checklist
- [ ] Update all contact information
- [ ] Replace placeholder images
- [ ] Update Google Maps embed
- [ ] Add YouTube video
- [ ] Test on mobile devices
- [ ] Test all links (WhatsApp, marketplaces)
- [ ] Set up analytics
- [ ] Configure custom domain
- [ ] Enable SSL/HTTPS

## 🧪 Testing

### Manual Testing Checklist
- [ ] Mobile menu opens/closes
- [ ] All navigation links work
- [ ] Scroll animations trigger
- [ ] Product cards hover effects
- [ ] Add to cart notifications
- [ ] WhatsApp links open correctly
- [ ] 3D product rotation works
- [ ] Video embeds load
- [ ] Marketplace links work
- [ ] Back to top button appears
- [ ] Footer links functional

### Browser Testing
Test on:
- Chrome (Desktop & Mobile)
- Firefox
- Safari (Desktop & iOS)
- Edge
- Samsung Internet (Android)

## 📞 Support & Updates

### Update Marketplace Links
In `index.html`, find the marketplace section and update:
```html
<a href="YOUR_AMAZON_STORE_LINK" class="marketplace-card">
<a href="YOUR_FLIPKART_STORE_LINK" class="marketplace-card">
<a href="YOUR_MEESHO_STORE_LINK" class="marketplace-card">
```

### Adding Social Media Links
In the footer, update social links:
```html
<a href="https://facebook.com/yourpage" target="_blank">
<a href="https://instagram.com/yourprofile" target="_blank">
<a href="https://twitter.com/yourhandle" target="_blank">
```

## 💡 Tips & Best Practices

1. **Images**: Use WebP format for better compression
2. **Performance**: Compress images before uploading
3. **SEO**: Update meta descriptions for each page
4. **Analytics**: Add Google Analytics or similar
5. **Testing**: Test on real mobile devices
6. **Backup**: Keep regular backups of your content
7. **Updates**: Keep external libraries (Font Awesome) updated

## 📄 License

This is a custom-built website. Feel free to modify and use for your business.

## 🙏 Credits

- **Design & Development**: Custom built for Royal Bengal Thekua
- **Fonts**: Google Fonts (Playfair Display, Poppins)
- **Icons**: Font Awesome
- **Images**: Replace with your actual product photos

## 📞 Need Help?

For customization or technical support:
- Email: info@royalbengalthekua.com
- Phone: +91 98765 43210
- WhatsApp: [Contact Support](https://wa.me/919876543210)

---

**Made with ❤️ for Royal Bengal Thekua**

🎉 Traditional Taste, Modern Technology 🎉
