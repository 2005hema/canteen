# canteen

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Campus Canteen</title>
  <style>
    body {
      margin: 0;
      font-family: Verdana, sans-serif;
      background: #fff8f0;
    }
    header {
      background: #ff6f00;
      color: white;
      padding: 15px;
      text-align: center;
      font-size: 24px;
      font-weight: bold;
    }
    nav {
      background: #ff9800;
      display: flex;
      justify-content: center;
      padding: 10px;
    }
    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .section {
      background: white;
      margin: 20px auto;
      padding: 20px;
      max-width: 800px;
      border-radius: 8px;
      box-shadow: 0 0 8px rgba(0,0,0,0.1);
    }
    h2 {
      color: #ff6f00;
      text-align: center;
    }
    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      margin-top: 15px;
    }
    .item {
      background: #fff3e0;
      padding: 10px;
      border-radius: 5px;
      text-align: center;
      border: 1px solid #ddd;
    }
    .item img {
      width: 100%;
      border-radius: 5px;
    }
    footer {
      background: #ff6f00;
      color: white;
      text-align: center;
      padding: 10px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    🍴 Campus Canteen
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#menu">Menu</a>
    <a href="#contact">Contact</a>
  </nav>

  <div class="section" id="about">
    <h2>Welcome</h2>
    <p>Welcome to our campus canteen! We offer fresh, affordable, and delicious meals for students and staff. Come and enjoy a healthy break during your busy day.</p>
  </div>

  <div class="section" id="menu">
    <h2>Menu</h2>
    <div class="menu-grid">
      <div class="item">
        <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836" alt="Burger">
        <p><b>Burger</b> – ₹60</p>
      </div>
      <div class="item">
        <img src="https://images.unsplash.com/photo-1572441710524-1f0c1e91d3e8" alt="Pasta">
        <p><b>Pasta</b> – ₹70</p>
      </div>
      <div class="item">
        <img src="https://images.unsplash.com/photo-1592155931584-27e1df50a63c" alt="Juice">
        <p><b>Fresh Juice</b> – ₹40</p>
      </div>
      <div class="item">
        <img src="https://images.unsplash.com/photo-1555992336-cbf7e27d3ef3" alt="Samosa">
        <p><b>Samosa</b> – ₹15</p>
      </div>
    </div>
  </div>

  <div class="section" id="contact">
    <h2>Contact</h2>
    <p><b>Email:</b> campuscanteen@college.com</p>
    <p><b>Phone:</b> +91 9876543210</p>
  </div>

  <footer>
    &copy; 2025 Campus Canteen | All Rights Reserved
  </footer>

</body>
</html>
