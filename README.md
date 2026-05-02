<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Delicious Bites Restaurant</title>
  <style>
    body { margin:0; font-family: Arial, sans-serif; }
    header { background:#b22222; color:white; padding:20px; text-align:center; }
    nav { background:#333; display:flex; justify-content:center; }
    nav a { color:white; padding:14px 20px; text-decoration:none; }
    nav a:hover { background:#575757; }
    section { padding:40px; }
    h2 { color:#b22222; }
    .menu-item { border-bottom:1px solid #ddd; padding:10px 0; }
    .gallery img { width:200px; margin:10px; border-radius:8px; }
    form { max-width:400px; margin:auto; display:flex; flex-direction:column; }
    form input, form textarea { margin:10px 0; padding:10px; }
    form button { background:#b22222; color:white; padding:10px; border:none; cursor:pointer; }
    footer { background:#333; color:white; text-align:center; padding:20px; }
  </style>
</head>
<body>
  <header>
    <h1>Delicious Bites</h1>
    <p>Where flavor meets passion</p>
  </header>
  <nav>
    <a href="#menu">Menu</a>
    <a href="#gallery">Gallery</a>
    <a href="#reservation">Reservation</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="menu">
    <h2>Our Menu</h2>
    <div class="menu-item"><strong>Paneer Butter Masala</strong> - ₹250</div>
    <div class="menu-item"><strong>Chicken Biryani</strong> - ₹300</div>
    <div class="menu-item"><strong>Veg Thali</strong> - ₹200</div>
  </section>

  <section id="gallery">
    <h2>Gallery</h2>
    <div class="gallery">
      <img src="https://via.placeholder.com/200" alt="Dish 1">
      <img src="https://via.placeholder.com/200" alt="Dish 2">
      <img src="https://via.placeholder.com/200" alt="Dish 3">
    </div>
  </section>

  <section id="reservation">
    <h2>Book a Table</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <input type="date" required>
      <input type="time" required>
      <button type="submit">Reserve Now</button>
    </form>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>📍 123 Food Street, Gorakhpur, UP</p>
    <p>📞 9876543210</p>
    <p>⏰ Mon–Sun, 11 AM – 11 PM</p>
  </section>

  <footer>
    <p>&copy; 2026 Delicious Bites Restaurant | Follow us on Instagram & Facebook</p>
  </footer>
</body>
</html>
