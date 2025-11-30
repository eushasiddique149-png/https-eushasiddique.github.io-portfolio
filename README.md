<!-- Multi‑Page Portfolio Website for Md. Eusha Siddique -->
<!-- All pages included in one document as separate sections -->

<!-- ========================= index.html ========================= -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Md. Eusha Siddique | Portfolio</title>
<link rel="stylesheet" href="style.css" />
</head>
<body>
<header>
  <nav class="navbar">
    <a href="index.html" class="logo">Eusha</a>
    <ul class="nav-links">
      <li><a href="experience.html">Experience</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="certifications.html">Certifications</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <div class="hero-text">
    <h1>Md. Eusha Siddique</h1>
    <p>Operations & Supply Chain Enthusiast | Logistics | Data‑Driven Workflow</p>
    <a href="Eusha_CV.pdf" class="btn">Download CV</a>
  </div>
  <div class="hero-img">
    <img src="suit-photo-main.jpg" alt="Eusha" />
  </div>
</section>

<footer>
  <p>© 2025 Md. Eusha Siddique</p>
</footer>
</body>
</html>


<!-- ========================= experience.html ========================= -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Experience | Eusha</title>
<link rel="stylesheet" href="style.css" />
</head>
<body>
<header>
  <nav class="navbar">
    <a href="index.html" class="logo">Eusha</a>
    <ul class="nav-links">
      <li><a href="experience.html" class="active">Experience</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="certifications.html">Certifications</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="page">
  <h1>Professional Experience</h1>

  <div class="card">
    <img src="redx-farewell.jpg" class="exp-photo" />
    <h2>Intern – RedX Logistics</h2>
    <p>Worked on operational coordination, communication workflows, client support, and data handling under logistics operations.</p>
  </div>
</section>

<footer>
  <p>© 2025 Md. Eusha Siddique</p>
</footer>
</body>
</html>


<!-- ========================= certifications.html ========================= -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Certifications | Eusha</title>
<link rel="stylesheet" href="style.css" />
</head>
<body>
<header>
  <nav class="navbar">
    <a href="index.html" class="logo">Eusha</a>
    <ul class="nav-links">
      <li><a href="experience.html">Experience</a></li>
      <li><a href="skills.html">Skills</a></li>
      <li><a href="projects.html">Projects</a></li>
      <li><a href="certifications.html" class="active">Certifications</a></li>
      <li><a href="contact.html">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="page">
  <h1>Certifications</h1>

  <div class="cert-card">
    <img src="aiub-exhibition.jpg" class="cert-img" />
    <h3>Business Plan Exhibition – Spring 2024–2025</h3>
    <p>Recognized for participation in the AIUB Business Plan Exhibition.</p>
  </div>
</section>

<footer>
  <p>© 2025 Md. Eusha Siddique</p>
</footer>
</body>
</html>


<!-- ========================= style.css (All Styling) ========================= -->
<style>
body { margin:0; font-family:Arial; background:#f5f5f5; }
.navbar { display:flex; justify-content:space-between; padding:20px; background:#4b2cc0; }
.navbar a { color:white; text-decoration:none; margin:0 15px; }
.hero { display:flex; padding:60px; background:linear-gradient(135deg,#4b2cc0,#7b50ff); color:white; }
.hero-img img { width:300px; border-radius:12px; }
.card, .cert-card { background:white; padding:25px; margin:20px 0; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.1); }
.exp-photo, .cert-img { width:100%; max-width:500px; border-radius:10px; }
footer { padding:20px; text-align:center; background:#4b2cc0; color:white; margin-top:30px; }
</style>
