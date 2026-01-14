# portfolioo.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Eraj Pasha Portfolio</title>
  <style>
    /* Reset */
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #0f172a; /* dark navy */
      color: #e2e8f0; /* light gray text */
      line-height: 1.6;
    }

    /* Header */
    header {
      background: linear-gradient(135deg, #0f766e, #14b8a6); /* teal gradient */
      color: white;
      padding: 100px 20px;
      text-align: center;
    }
    header h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }
    header p {
      font-size: 1.2rem;
    }

    /* Navbar */
    nav {
      background: #1e293b; /* dark gray */
      padding: 15px 30px;
      position: sticky;
      top: 0;
      z-index: 1000;
      display: flex;
      justify-content: center;
    }
    nav a {
      margin: 0 20px;
      text-decoration: none;
      color: #14b8a6;
      font-weight: 600;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #0f766e;
    }

    /* Sections */
    section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: auto;
    }
    h2 {
      text-align: center;
      font-size: 2rem;
      color: #14b8a6;
      margin-bottom: 30px;
      position: relative;
    }
    h2::after {
      content: "";
      display: block;
      width: 60px;
      height: 4px;
      background: #0f766e;
      margin: 10px auto 0;
      border-radius: 2px;
    }

    /* About */
    #about p {
      text-align: center;
      font-size: 1.1rem;
      max-width: 800px;
      margin: auto;
    }

    /* Services */
    #services ul {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      list-style: none;
    }
    #services li {
      background: #1e293b;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      flex: 1 1 250px;
      transition: transform 0.3s, background 0.3s;
    }
    #services li:hover {
      transform: translateY(-5px);
      background: #0f766e;
      color: white;
    }

    /* Skills */
    .skills-bar {
      background: #334155;
      border-radius: 20px;
      overflow: hidden;
      margin-bottom: 15px;
    }
    .skills-bar span {
      display: block;
      background: linear-gradient(90deg, #0f766e, #14b8a6);
      height: 22px;
      color: white;
      text-align: right;
      padding-right: 10px;
      line-height: 22px;
      font-size: 0.9rem;
      transition: width 1s ease-in-out;
    }

    /* Projects */
    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }
    .projects div {
      background: #1e293b;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
      padding: 15px;
      transition: transform 0.3s, background 0.3s;
    }
    .projects div:hover {
      transform: translateY(-5px);
      background: #0f766e;
      color: white;
    }
    .projects img {
      width: 100%;
      border-radius: 10px;
      margin-bottom: 10px;
    }
    .projects h3 {
      margin-bottom: 10px;
      color: #14b8a6;
    }

    /* Contact */
    #contact p {
      text-align: center;
      font-size: 1.1rem;
      margin-bottom: 10px;
    }
    #contact a {
      color: #14b8a6;
      text-decoration: none;
      font-weight: bold;
    }
    #contact a:hover {
      color: #0f766e;
    }

    /* Footer */
    footer {
      background: #0f766e;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

<header>
  <h1>Hi, I'm Eraj Pasha</h1>
  <p>Web Developer & Graphic Designer</p>
  <p><em>Passionate about building modern web apps</em></p>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#services">Services</a>
  <a href="#skills">Skills</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
</nav>

<section id="about">
  <h2>About Me</h2>
  <p>I am Eraj Pasha, a creative professional with 2 years of experience in graphic design and strong skills in web development. I specialize in crafting visually appealing designs and building modern, responsive web applications. My goal is to combine creativity with technology to deliver impactful digital experiences.</p>
</section>

<section id="services">
  <h2>Services</h2>
  <ul>
    <li><strong>Web Development:</strong><br/>Modern, responsive websites and web apps.</li>
    <li><strong>Graphic Designing:</strong><br/>Logos, banners, and social media designs.</li>
    <li><strong>App Designing:</strong><br/>User-friendly mobile and desktop applications.</li>
  </ul>
</section>

<section id="skills">
  <h2>Skills</h2>
  <div class="skills-bar"><span style="width: 90%;">HTML - 90%</span></div>
  <div class="skills-bar"><span style="width: 85%;">CSS - 85%</span></div>
  <div class="skills-bar"><span style="width: 80%;">JavaScript - 80%</span></div>
  <div class="skills-bar"><span style="width: 75%;">React - 75%</span></div>
  <div class="skills-bar"><span style="width: 70%;">Python - 70%</span></div>
  <div class="skills-bar"><span style="width: 65%;">C - 65%</span></div>
  <div class="skills-bar"><span style="width: 65%;">C++ - 65%</span></div>
</section>

<section id="projects">
  <h2>Projects</h2>
  <div class="projects">
    <div>
      <img src="https://via.placeholder.com/400x200?text=Portfolio+Website" alt="Portfolio Website" />
      <h3>Portfolio Website</h3>
      <p>A personal portfolio showcasing my skills and projects.</p>
    </div>
    <div>
      <img src="https://via.placeholder.com/400x200?text=E-commerce+App" alt="E-commerce App" />
      <h3>E-commerce App</h3>
      <p>An online store with product listings, cart, and checkout.</p>
    </div>
    <div>
      <img src="https://via.placeholder.com/400x200?text=Blog+Platform" alt="Blog Platform" />
      <h3>Blog Platform</h3>
      <p>A blogging platform with user authentication and post management.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2>Contact Me</h2>
  <p>Email: <a href="mailto:erajpasha26@gmail.com">erajpasha26@gmail.com</a></p>
  <p>Phone: 0318-088352</p>
  <p>
    <a href="https://www.instagram.com/_itx_pasha" target="_blank">Instagram</a> |
    <a href="https://www.linkedin.com/in/" target="_blank">LinkedIn</
