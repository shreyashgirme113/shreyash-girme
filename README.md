<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GreenLeaf Organics</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f6fbf7;
      color: #2e3d2f;
    }
    header {
      background: linear-gradient(135deg, #4caf50, #2e7d32);
      color: white;
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 { margin: 0; }
    nav a {
      color: white;
      margin-left: 1rem;
      text-decoration: none;
      font-weight: 500;
    }
    .hero {
      padding: 4rem 2rem;
      text-align: center;
      background: url('https://images.unsplash.com/photo-1501004318641-b39e6451bec6') center/cover no-repeat;
      color: white;
    }
    .hero h2 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
    }
    .hero button {
      background-color: #66bb6a;
      border: none;
      padding: 0.8rem 1.5rem;
      font-size: 1rem;
      color: white;
      border-radius: 25px;
      cursor: pointer;
    }
    section {
      padding: 3rem 2rem;
      max-width: 1100px;
      margin: auto;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
    }
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.08);
      padding: 1.5rem;
      text-align: center;
    }
    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 10px;
    }
    .card h3 { margin: 1rem 0 0.5rem; }
    .card p { font-size: 0.95rem; }
    footer {
      background-color: #2e7d32;
      color: white;
      text-align: center;
      padding: 1.5rem;
      margin-top: 3rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>GreenLeaf Organics</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#products">Products</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero" id="home">
    <h2>Pure. Fresh. Organic.</h2>
    <p>Healthy food grown naturally for a healthier you</p>
    <button>Shop Now</button>
  </div>

  <section id="products">
    <h2>Our Organic Products</h2>
    <div class="products">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1567306226416-28f0efdc88ce" alt="Organic Vegetables">
        <h3>Fresh Vegetables</h3>
        <p>Locally grown, pesticide-free seasonal vegetables.</p>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1506806732259-39c2d0268443" alt="Organic Fruits">
        <h3>Organic Fruits</h3>
        <p>Sweet and juicy fruits grown without chemicals.</p>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1604908177522-4322b0c7e3b5" alt="Organic Grains">
        <h3>Whole Grains</h3>
        <p>Nutritious grains rich in fiber and minerals.</p>
      </div>
    </div>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>
      GreenLeaf Organics is dedicated to providing high-quality organic food sourced directly from trusted farmers.
      We believe in sustainability, health, and environmental responsibility.
    </p>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>Email: info@greenleaforganics.com</p>
    <p>Phone: +1 234 567 890</p>
  </section>

  <footer>
    <p>&copy; 2026 GreenLeaf Organics. All rights reserved.</p>
  </footer>

</body>
</html>
