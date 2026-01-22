<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Joseph Asase Foundation</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Joseph Asase Foundation – Inspiring education, hope, and opportunity for children in underserved communities.">
  
  <style>
    :root {
      --primary: #2c5f2d;
      --secondary: #97bc62;
      --dark: #1c1c1c;
      --light: #f7f9f7;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Segoe UI", Tahoma, sans-serif;
    }

    body {
      background: var(--light);
      color: #333;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(rgba(0,0,0,.6), rgba(0,0,0,.6)),
      url('https://images.unsplash.com/photo-1523580846011-d3a5bc25702b') center/cover;
      color: #fff;
      padding: 90px 20px;
      text-align: center;
    }

    header h1 {
      font-size: 2.8rem;
      margin-bottom: 10px;
    }

    header p {
      font-size: 1.2rem;
      max-width: 700px;
      margin: auto;
    }

    nav {
      background: var(--primary);
      padding: 12px;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
    }

    nav li {
      margin: 8px 15px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: 600;
    }

    section {
      padding: 60px 20px;
      max-width: 1100px;
      margin: auto;
    }

    section h2 {
      text-align: center;
      margin-bottom: 30px;
      color: var(--primary);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .card {
      background: #fff;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      transition: transform 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .highlight {
      background: var(--secondary);
      color: #000;
      padding: 40px 20px;
      text-align: center;
      border-radius: 10px;
    }

    .highlight strong {
      font-size: 1.2rem;
    }

    .donate {
      background: var(--primary);
      color: #fff;
      border-radius: 12px;
      padding: 40px 20px;
      text-align: center;
    }

    .donate h3 {
      margin-bottom: 15px;
    }

    footer {
      background: #111;
      color: #ccc;
      padding: 30px 20px;
      text-align: center;
    }

    footer p {
      margin: 6px 0;
      font-size: 0.95rem;
    }
  </style>
</head>

<body>

<header>
  <h1>Joseph Asase Foundation</h1>
  <p>Restoring hope, promoting education, and inspiring purpose among children in underserved rural communities.</p>
</header>

<nav>
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#focus">Our Focus</a></li>
    <li><a href="#events">Programs</a></li>
    <li><a href="#donate">Donate</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<section id="about">
  <h2>About Us</h2>
  <p style="text-align:center; max-width:800px; margin:auto;">
    Joseph Asase Foundation is a faith-based, non-profit organisation committed to supporting education and nurturing hope among children in disadvantaged communities. We believe that every child deserves encouragement, recognition, and opportunity to succeed regardless of background.
  </p>
</section>

<section id="focus">
  <h2>Our Core Focus Areas</h2>
  <div class="grid">
    <div class="card">
      <h3>📘 Education Support</h3>
      <p>Provision of learning materials, school supplies, and motivation for pupils in rural schools.</p>
    </div>
    <div class="card">
      <h3>🏆 Motivation & Recognition</h3>
      <p>Speech and prize giving events to reward excellence and improvement from Nursery to JHS 3.</p>
    </div>
    <div class="card">
      <h3>🤝 Community Engagement</h3>
      <p>Working with parents and local leaders to promote the value of education.</p>
    </div>
  </div>
</section>

<section id="events">
  <h2>Current Initiative</h2>
  <div class="highlight">
    <p>
      Our upcoming <strong>Speech and Prize Giving Day</strong> at <strong>Dendo D/A Basic School</strong> aims to reduce dropout rates by motivating pupils, rewarding discipline and effort, and inspiring hope for the future.
    </p>
    <p style="margin-top:10px;">
      Awards will cover pupils from <strong>Nursery to JHS 3</strong>.
    </p>
  </div>
</section>

<section id="donate">
  <div class="donate">
    <h3>Support This Cause</h3>
    <p>Your donation helps us provide prizes, educational materials, and event logistics.</p>
    <p style="margin-top:15px;">
      <strong>MTN Mobile Money</strong><br>
      Number: <strong>054103115</strong><br>
      Name: <strong>Joseph Asase Foundation</strong>
    </p>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p style="text-align:center;">
    📞 0507433142<br>
    📧 josephasasefoundation@gmail.com
  </p>
</section>

<footer>
  <p>&copy; 2026 Joseph Asase Foundation</p>
  <p>Inspiring education • Restoring hope • Building futures</p>
</footer>

</body>
</html>
