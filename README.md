# JB-Cleaning-Services
Cleaning Services 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JB Cleaning Services</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box}
body{margin:0;font-family:'Inter',sans-serif;background:#f5f8fb;color:#0f172a}

header{background:white;box-shadow:0 2px 10px rgba(0,0,0,0.05);position:sticky;top:0;z-index:100}
.nav{max-width:1200px;margin:auto;display:flex;justify-content:space-between;align-items:center;padding:18px}
.logo{font-size:22px;font-weight:700;color:#1e3a8a}
.nav a{text-decoration:none;color:#0f172a;margin-left:20px;font-weight:600}

.hero{padding:90px 20px;text-align:center;background:linear-gradient(180deg,#eaf2ff,#ffffff)}
.hero h1{font-size:44px;margin-bottom:10px}
.hero p{font-size:20px;color:#475569;margin-bottom:25px}
.btn{background:#2563eb;color:white;padding:14px 26px;border-radius:8px;text-decoration:none;font-weight:600;display:inline-block}

.section{padding:70px 20px}
.container{max-width:1100px;margin:auto}
.section h2{text-align:center;font-size:32px;margin-bottom:40px}

.services{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:25px}
.card{background:white;padding:30px;border-radius:14px;box-shadow:0 10px 25px rgba(0,0,0,0.08);transition:transform .2s}
.card:hover{transform:translateY(-5px)}
.card h3{margin-top:0;color:#1e3a8a}

.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:25px;text-align:center}
.step{background:white;padding:25px;border-radius:12px;box-shadow:0 6px 18px rgba(0,0,0,0.07)}

.testimonials{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.review{background:white;padding:25px;border-radius:12px;box-shadow:0 6px 18px rgba(0,0,0,0.08)}

.booking{background:#1e3a8a;color:white;text-align:center;padding:70px 20px}
.booking form{max-width:520px;margin:auto;display:grid;gap:12px;text-align:left}
.booking input,.booking select,.booking textarea{padding:12px;border-radius:8px;border:none}
.booking button{padding:14px;border:none;border-radius:8px;background:#2563eb;color:white;font-size:16px;font-weight:600;cursor:pointer}

.service-area{background:#eef4ff;text-align:center;padding:60px 20px}

footer{background:#0f172a;color:white;text-align:center;padding:25px}

</style>
</head>
<body>

<header>
<div class="nav">
<div class="logo">JB Cleaning Services</div>
<div>
<a href="#services">Services</a>
<a href="#how">How It Works</a>
<a href="#reviews">Reviews</a>
<a href="#book">Book</a>
</div>
</div>
</header>

<section class="hero">
<h1>Professional Cleaning You Can Trust</h1>
<p>Windows • Car Detailing • Gutter Cleaning</p>
<a class="btn" href="#book">Book a Cleaning</a>
</section>

<section id="services" class="section">
<div class="container">
<h2>Our Services</h2>

<div class="services">

<div class="card">
<h3>Window Cleaning</h3>
<p>We leave your windows crystal clear using professional tools and streak-free techniques.</p>
</div>

<div class="card">
<h3>Car Detailing</h3>
<p>Interior and exterior detailing that makes your vehicle shine like new.</p>
</div>

<div class="card">
<h3>Gutter Cleaning</h3>
<p>Remove leaves and debris so your gutters flow properly and protect your home.</p>
</div>

</div>

</div>
</section>

<section id="how" class="section">
<div class="container">
<h2>How It Works</h2>

<div class="steps">

<div class="step">
<h3>1. Book Online</h3>
<p>Fill out our quick booking form in under a minute.</p>
</div>

<div class="step">
<h3>2. We Confirm</h3>
<p>We'll contact you to confirm the details and schedule.</p>
</div>

<div class="step">
<h3>3. We Clean</h3>
<p>Our team arrives ready to make your property shine.</p>
</div>

</div>

</div>
</section>

<section id="reviews" class="section">
<div class="container">
<h2>Customer Reviews</h2>

<div class="testimonials">

<div class="review">
<p>"Amazing window cleaning. Super professional and fast!"</p>
<strong>★★★★★</strong>
</div>

<div class="review">
<p>"My car looked brand new after the detailing."</p>
<strong>★★★★★</strong>
</div>

<div class="review">
<p>"They cleaned my gutters quickly and for a great price."</p>
<strong>★★★★★</strong>
</div>

</div>

</div>
</section>

<section id="book" class="booking">
<h2>Book Your Cleaning</h2>
<p>Request a quote and we will contact you shortly.</p>

<form>

<input type="text" placeholder="Full Name" required>

<input type="tel" placeholder="Phone Number" required>

<select>
<option>Select Service</option>
<option>Window Cleaning</option>
<option>Car Detailing</option>
<option>Gutter Cleaning</option>
<option>Multiple Services</option>
</select>

<input type="date">

<textarea placeholder="Describe the job"></textarea>

<button type="submit">Request Booking</button>

</form>

</section>

<section class="service-area">
<h2>Service Area</h2>
<p>Proudly serving Meridian, Boise, and surrounding Idaho communities.</p>
</section>

<footer>
<p>© 2026 JB Cleaning Services</p>
</footer>

</body>
</html>
