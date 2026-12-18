# Ex.07 Restaurant Website
## Date:14-12-2026
## REG NO:26017329
## NAME: M RAMYA

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Garden Restaurant</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #fdf8f2;
            color: #333;
            line-height: 1.6;
        }
        header {
            background-color: #8b1e1e;
            color: #ffffff;
            text-align: center;
            padding: 25px 15px;
        }
        header h1 {
            font-size: 32px;
            letter-spacing: 1px;
        }
        nav {
            background-color: #5c1212;
            text-align: center;
            padding: 12px;
        }
        nav a {
            color: #ffffff;
            text-decoration: none;
            margin: 0 18px;
            font-weight: 600;
        }
        nav a:hover {
            color: #ffd166;
        }
        .hero {
            background-color: #ffe8d6;
            text-align: center;
            padding: 40px 20px;
            border-bottom: 2px solid #e6ccb2;
        }
        .hero h2 {
            color: #8b1e1e;
            font-size: 26px;
            margin-bottom: 10px;
        }
        .container {
            max-width: 900px;
            margin: 30px auto;
            padding: 0 20px;
        }
        .section-title {
            text-align: center;
            color: #8b1e1e;
            margin-bottom: 20px;
            font-size: 24px;
            border-bottom: 2px solid #8b1e1e;
            display: inline-block;
            padding-bottom: 4px;
        }
        .center-box {
            text-align: center;
        }
        .grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
            margin-bottom: 35px;
        }
        .card {
            background: #ffffff;
            border: 1px solid #e6ccb2;
            border-radius: 8px;
            padding: 20px;
            width: 260px;
            box-shadow: 0 3px 8px rgba(0, 0, 0, 0.08);
            text-align: center;
        }
        .card h3 {
            color: #5c1212;
            margin-bottom: 8px;
        }
        .price {
            display: inline-block;
            margin-top: 10px;
            font-weight: bold;
            color: #2a9d8f;
            font-size: 16px;
        }
        .contact-box {
            background: #ffffff;
            border: 1px solid #e6ccb2;
            border-radius: 8px;
            padding: 20px;
            text-align: center;
        }
        footer {
            background-color: #5c1212;
            color: #ffffff;
            text-align: center;
            padding: 15px;
            margin-top: 40px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <header>
        <h1>SPICE GARDEN RESTAURANT</h1>
        <p>Authentic South Indian &amp; Multi-Cuisine Dining</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="home" class="hero">
        <h2>Fresh Ingredients, Traditional Taste</h2>
        <p>Experience freshly prepared meals served with warmth and hygiene.</p>
    </section>

    <main class="container">
        <!-- Menu Section -->
        <div class="center-box">
            <h2 id="menu" class="section-title">Signature Food Items</h2>
        </div>
        <div class="grid">
            <div class="card">
                <h3>Masala Dosa</h3>
                <p>Crispy golden crepe stuffed with spiced potato masala, served with sambar and chutneys.</p>
                <span class="price">&#8377; 120</span>
            </div>
            <div class="card">
                <h3>Paneer Butter Masala</h3>
                <p>Soft cottage cheese cubes simmered in a rich, creamy tomato and cashew gravy.</p>
                <span class="price">&#8377; 220</span>
            </div>
            <div class="card">
                <h3>Veg Dum Biryani</h3>
                <p>Fragrant basmati rice slow-cooked with garden vegetables, saffron, and aromatic spices.</p>
                <span class="price">&#8377; 180</span>
            </div>
        </div>

        <!-- Services Section -->
        <div class="center-box">
            <h2 id="services" class="section-title">Our Services</h2>
        </div>
        <div class="grid">
            <div class="card">
                <h3>Family Dine-In</h3>
                <p>Comfortable air-conditioned dining hall with cozy seating for families and groups.</p>
            </div>
            <div class="card">
                <h3>Online Delivery</h3>
                <p>Fast, hot, and hygienic doorstep delivery across the city within 30 minutes.</p>
            </div>
            <div class="card">
                <h3>Event Catering</h3>
                <p>Customized menu packages for weddings, birthdays, and corporate gatherings.</p>
            </div>
        </div>

        <!-- Contact Section -->
        <section id="contact" class="contact-box">
            <h2>Visit Us</h2>
            <p><strong>Address:</strong> 42 Anna Salai, Chennai, Tamil Nadu</p>
            <p><strong>Opening Hours:</strong> 7:00 AM &ndash; 11:00 PM (All Days)</p>
            <p><strong>Phone:</strong> +91 98765 43210</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Spice Garden Restaurant | All Rights Reserved</p>
    </footer>

</body>
</html>
~~~

## OUTPUT:
![alt text](Screenshot_19-12-2026_04355_.jpeg)



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
