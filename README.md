<think>
The user wants a website for "Megha Malhar Dosa Restaurant".
The website needs to include:
1.  **Menu**: Accessible via QR code (conceptually, or a section displaying the menu).
2.  **Contact Us**: Phone number 9825375673.
3.  **About Us**: Email fenilgondaliya175@gmail.com.
4.  **Social Media**: Instagram ID.
5.  **Location**: Needs to be included.
6.  **Pictures**: Needs placeholders for images.

I need to generate HTML, CSS, and a bit of JavaScript to create a responsive, single-page website.

**Structure:** 
*   **Header**: Restaurant Name, Navigation (Home, Menu, About, Contact).
*   **Hero Section**: Attractive background image, Welcome message, "Order Now" or "View Menu" CTA.
*   **About Section**: Description of the restaurant, history, specialty.
*   **Menu Section**: Grid of popular items with images and prices. Since the user mentioned "menu by qr code", I should probably display the menu textually as well for the website version, but maybe add a feature to "Download Menu as QR".
*   **Gallery/Pictures Section**: Placeholders for food images.
*   **Contact/Footer**: Address, Phone, Email, Instagram link, Google Map placeholder.

**Specific Details to Incorporate:**
*   Phone: 9825375673
*   Email: fenilgondaliya175@gmail.com
*   Instagram: (User didn't provide the specific ID, just said "insta id aand location etc". I will use a placeholder like `@meghamalhardosa` or ask the user to fill it in, but since I must generate code, I'll use a generic placeholder and instruct them to change it).
*   Location: (User didn't provide specific address coordinates. I will use a placeholder text and a Google Maps embed iframe pointing to a generic location or just a static map placeholder).

**Design Style:**
*   Colors: Warm colors (Orange/Red/Yellow) typical for Indian restaurants/Dosa points.
*   Typography: Clean sans-serif fonts.
*   Responsive: Must work on mobile (since they mentioned QR code).

**Drafting the Content:**
*   *Hero*: "Welcome to Megha Malhar Dosa - The Taste of South India".
*   *About*: "Serving authentic dosas and south indian snacks..."
*   *Menu Items*: Masala Dosa, Onion Dosa, Idli Sambar, Vada, etc.

**Code Structure:**
*   `index.html`: Structure.
*   `style.css`: Styling (embedded in HTML for single file convenience or separate blocks).
*   `script.js`: Simple functionality (smooth scrolling, maybe a mobile menu toggle).

Let's refine the "QR Code" requirement. Usually, a website *is* the digital menu. If they want a QR code *to* the website, that's one thing. If they want a QR code *on* the website to download a PDF menu, that's another. I will assume they want a website that serves as the digital menu, but I will add a section where users can "Scan to Order" or "View on Mobile" which simulates a QR code feature, or simply make the site mobile-friendly so scanning a QR code (which points to this site) works perfectly.

Let's write the code.

**Plan:**
1.  **HTML5 Boilerplate**.
2.  **CSS**: Flexbox/Grid for layout, responsive media queries.
3.  **Sections**:
    *   Navbar (Sticky).
    *   Hero (Image background).
    *   About (Text + Image).
    *   Menu (Grid of cards).
    *   Gallery (Grid of images).
    *   Contact (Form + Info).
    *   Footer.
4.  **Placeholders**: Use `via.placeholder.com` or Unsplash source URLs for images so the user sees something immediately.

**Specifics:**
*   Phone link: `tel:9825375673`
*   Email link: `mailto:fenilgondaliya175@gmail.com`
*   Instagram: `https://instagram.com/` (Need to ask/assume ID. I'll use `#` or a common name).

Let's assemble the response. I will provide a single HTML file containing CSS and JS for ease of use.

**Refining the "QR Code" aspect:**
The user said "menu by qr code". This usually means "I want people to scan a code to see the menu". I will build the website so it looks good on mobile, effectively acting as the digital menu accessed via QR.

**Images:**
I will use generic food images from Unsplash source URLs.

**Location:**
I will put a placeholder Google Maps iframe.

**Let's write the code.**

*   **Title**: Megha Malhar Dosa Restaurant
*   **Color Scheme**: Saffron/Orange (#ff9933), White, Dark Grey.

(Self-Correction during drafting): The user mentioned "insta id aand location etc". I will leave clear comments where they need to paste their specific Instagram handle and exact Google Maps embed link.

**Final Output Structure:**
1.  Introduction.
2.  The Code (HTML/CSS/JS combined).
3.  Instructions on how to use it (hosting, replacing images/links).

Let's generate the HTML.

*   **Header**: Logo (Text), Nav Links.
*   **Hero**: "Authentic South Indian Taste".
*   **Menu**: Categories (Dosa, Idli, Beverages).
*   **Contact**: 9825375673, fenilgondaliya175@gmail.com.

Okay, ready to generate.

</think>Here is a complete, responsive website template for **Megha Malhar Dosa Restaurant**.

This code includes a modern design, a menu section, contact details, and placeholders for your pictures and location map.

### How to use this:
1.  Copy the code below.
2.  Save it as an `index.html` file on your computer.
3.  Open it in any web browser to see the result.
4.  To put this online, you can use free hosting like **Netlify** or **GitHub Pages**.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Megha Malhar Dosa Restaurant</title>
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary-color: #ff9933; /* Saffron/Orange */
            --secondary-color: #333;
            --text-color: #555;
            --white: #fff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: var(--text-color);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        /* Header & Navigation */
        header {
            background: var(--white);
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--secondary-color);
        }

        .logo span {
            color: var(--primary-color);
        }

        .nav-links {
            display: flex;
            gap: 20px;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://source.unsplash.com/1600x900/?dosa,food');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: var(--white);
            padding: 0 20px;
            margin-top: 60px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        .btn {
            background: var(--primary-color);
            color: var(--white);
            padding: 10px 30px;
            border-radius: 5px;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: #e68a00;
        }

        /* Sections General */
        section {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2rem;
            color: var(--secondary-color);
        }

        .section-title span {
            border-bottom: 3px solid var(--primary-color);
        }

        /* About Section */
        .about-container {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 2rem;
        }

        .about-img, .about-text {
            flex: 1;
            min-width: 300px;
        }

        .about-img img {
            width: 100%;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        /* Menu Section */
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: var(--white);
            border: 1px solid #eee;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .menu-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .menu-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .menu-info {
            padding: 1rem;
            text-align: center;
        }

        .menu-info h3 {
            color: var(--secondary-color);
            margin-bottom: 0.5rem;
        }

        .price {
            color: var(--primary-color);
            font-weight: bold;
            font-size: 1.1rem;
        }

        /* Gallery Section */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }

        .gallery-grid img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 5px;
            cursor: pointer;
            transition: 0.3s;
        }

        .gallery-grid img:hover {
            opacity: 0.8;
        }

        /* Contact Section */
        .contact-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
        }

        .contact-info, .contact-form {
            flex: 1;
            min-width: 300px;
        }

        .info-item {
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .info-icon {
            background: var(--primary-color);
            color: var(--white);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        /* Footer */
        footer {
            background: var(--secondary-color);
            color: var(--white);
            text-align: center;
            padding: 2rem;
            margin-top: 2rem;
        }

        .social-links {
            margin-top: 1rem;
        }

        .social-links a {
            color: var(--white);
            margin: 0 10px;
            font-size: 1.2rem;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .nav-links { display: none; } /* Simple hide for mobile, can add hamburger menu */
        }
    </style>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <div class="logo">Megha Malhar <span>Dosa</span></div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <h1>Welcome to Megha Malhar Dosa</h1>
        <p>Authentic South Indian Taste & Fresh Ingredients.</p>
        <a href="#menu" class="btn">View Menu</a>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title"><span>About Us</span></h2>
        <div class="about-container">
            <div class="about-img">
                <!-- Placeholder for Restaurant Interior Image -->
                <img src="https://source.unsplash.com/600x400/?restaurant,interior" alt="Restaurant Interior">
            </div>
            <div class="about-text">
                <h3>Serving the Best Dosa in Town</h3>
                <p>Welcome to Megha Malhar Dosa Restaurant. We are dedicated to serving authentic, crispy, and delicious South Indian snacks. From our famous Masala Dosa to soft Idlis, we use only the freshest ingredients to bring the traditional taste to your table.</p>
                <br>
                <p><strong>Visit us for a memorable culinary experience!</strong></p>
            </div>
        </div>
    </section>

    <!-- Menu Section -->
    <section id="menu">
        <h2 class="section-title"><span>Our Menu</span></h2>
        <div class="menu-grid">
            <!-- Item 1 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?masala,dosa" alt="Masala Dosa">
                <div class="menu-info">
                    <h3>Masala Dosa</h3>
                    <p class="price">₹60</p>
                </div>
            </div>
            <!-- Item 2 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?onion,dosa" alt="Onion Dosa">
                <div class="menu-info">
                    <h3>Onion Dosa</h3>
                    <p class="price">₹70</p>
                </div>
            </div>
            <!-- Item 3 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?idli,sambar" alt="Idli Sambar">
                <div class="menu-info">
                    <h3>Idli Sambar</h3>
                    <p class="price">₹50</p>
                </div>
            </div>
            <!-- Item 4 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?vada" alt="Medu Vada">
                <div class="menu-info">
                    <h3>Medu Vada</h3>
                    <p class="price">₹40</p>
                </div>
            </div>
            <!-- Item 5 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?uttapam" alt="Uttapam">
                <div class="menu-info">
                    <h3>Mix Veg Uttapam</h3>
                    <p class="price">₹80</p>
                </div>
            </div>
            <!-- Item 6 -->
            <div class="menu-item">
                <img src="https://source.unsplash.com/400x300/?lemon,rice" alt="Lemon Rice">
                <div class="menu-info">
                    <h3>Lemon Rice</h3>
                    <p class="price">₹60</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <h2 class="section-title"><span>Gallery</span></h2>
        <div class="gallery-grid">
            <img src="https://source.unsplash.com/400x300/?south,indian,food" alt="Food 1">
            <img src="https://source.unsplash.com/400x300/?dosa,chutney" alt="Food 2">
            <img src="https://source.unsplash.com/400x300/?indian,thali" alt="Food 3">
            <img src="https://source.unsplash.com/400x300/?cooking,food" alt="Food 4">
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <h2 class="section-title"><span>Contact Us</span></h2>
        <div class="contact-container">
            <div class="contact-info">
                <div class="info-item">
                    <div class="info-icon"><i class="fas fa-phone"></i></div>
                    <div>
                        <h4>Phone</h4>
                        <p><a href="tel:9825375673">98253 75673</a></p>
                    </div>
                </div>
                <div
