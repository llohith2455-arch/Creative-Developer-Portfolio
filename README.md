<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      padding: 0;
      line-height: 1.6;
      background: #f9f9f9;
      color: #333;
    }

    header {
      background: #222;
      color: #fff;
      padding: 1rem;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .nav-links {
      list-style: none;
      display: flex;
      gap: 1rem;
    }

    .nav-links a {
      color: #fff;
      text-decoration: none;
      transition: color 0.3s;
    }

    .nav-links a:hover {
      color: #ff9800;
    }

    .hero {
      text-align: center;
      padding: 3rem 1rem;
      background: linear-gradient(to right, #ff9800, #ff5722);
      color: #fff;
    }

    .profile-pic {
      width: 150px;
      border-radius: 50%;
      margin-bottom: 1rem;
    }

    .btn {
      display: inline-block;
      margin-top: 1rem;
      padding: 0.7rem 1.5rem;
      background: #fff;
      color: #ff5722;
      border-radius: 5px;
      text-decoration: none;
      transition: background 0.3s;
    }

    .btn:hover {
      background: #ffccbc;
    }

    section {
      padding: 2rem;
      max-width: 900px;
      margin: auto;
    }

    .skills-grid {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .skill {
      background: #eee;
      padding: 1rem;
      border-radius: 5px;
      flex: 1;
      text-align: center;
    }

    .project-card {
      background: #fff;
      padding: 1.5rem;
      margin: 1rem 0;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    form {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    input, textarea, button {
      padding: 0.8rem;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-family: inherit;
    }

    button {
      background: #ff5722;
      color: #fff;
      border: none;
      cursor: pointer;
      transition: background 0.3s;
    }

    button:hover {
      background: #e64a19;
    }

    footer {
      text-align: center;
      padding: 1rem;
      background: #222;
      color: #fff;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <nav>
      <h1 class="logo">My Portfolio</h1>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <img src="C:\Users\Anjugowda\OneDrive\Pictures\Camera Roll\WhatsApp Image 2026-01-30 at 9.47.40 AM.jpeg" alt="Profile Picture" class="profile-pic">
    <h2>Hello, I'm Lohith</h2>
    <p>Creative coder blending storytelling with interactive design.</p>
    <a href="#projects" class="btn">View My Work</a>
  </section>

  <!-- About -->
  <section id="about">
    <h2>About Me</h2>
    <p>I’m passionate about crafting memorable digital experiences with HTML, CSS, and JavaScript. My projects combine creativity, interactivity, and modern design trends.</p>
  </section>

  <!-- Skills -->
  <section id="skills">
    <h2>Skills</h2>
    <div class="skills-grid">
      <div class="skill">HTML5</div>
      <div class="skill">CSS3</div>
      <div class="skill">JavaScript</div>
      <div class="skill">Animations</div>
      <div class="skill">UI/UX Design</div>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects">
    <h2>Projects</h2>
    <div class="project-card">
      <h3>Interactive Birthday Page</h3>
      <p>A surprise webpage with balloons, confetti, and music.</p>
      <a href="#">View Project</a>
    </div>
    <div class="project-card">
      <h3>Animated Portfolio</h3>
      <p>Modern portfolio with smooth transitions and playful UI effects.</p>
      <a href="#">View Project</a>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2>Contact Me</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea placeholder="Your Message"></textarea>
      <button type="submit">Send</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 Lohith | Designed with ❤️</p>
  </footer>

  <script>
    // Smooth scroll effect
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener("click", function(e) {
        e.preventDefault();
        document.querySelector(this.getAttribute("href")).scrollIntoView({
          behavior: "smooth"
        });
      });
    });

    // Simple form submission alert
    document.querySelector("form").addEventListener("submit", function(e) {
      e.preventDefault();
      alert("Thank you for reaching out! I'll get back to you soon.");
    });
  </script>
</body>
</html>

To upload your portfolio to GitHub and make it visible to the world, you first need to understand how the "anatomy" of your code works. GitHub doesn't just host the file; it acts as a server that reads your HTML, CSS, and JavaScript to build a live website.

Here is a breakdown of your code structure and the steps to get it online.

1. Code Breakdown (How it works)
Your file is a Single Page Application (SPA) style layout. It contains three main layers:

The Skeleton (HTML): Uses semantic tags like <header>, <section>, and <footer>. This is great for SEO and accessibility.

The Skin (CSS): Located inside the <style> tags. It uses a Flexbox layout (display: flex) to make your navigation and skills grid align side-by-side. It also uses a Linear Gradient for that orange-to-red "Hero" section.

The Brain (JavaScript): Located at the bottom. It handles two "events":

Smooth Scroll: Prevents the "jumpy" feeling when clicking nav links.

Form Interception: Prevents the page from refreshing when you click "Send," showing a thank-you alert instead.

2. Crucial Fix Before Uploading
Before you push this to GitHub, you must fix your image path. GitHub cannot "see" your C: drive.

Place your image in the same folder as your index.html.

Rename the image to something simple like profile.jpg.

Change your code from:
<img src="C:\Users\Anjugowda\..." ...>
to:
<img src="profile.jpg" alt="Profile Picture" class="profile-pic">

3. Steps to Upload to GitHub (GitHub Pages)
GitHub Pages is a free service that will turn your code into a live URL (e.g., lohith.github.io).

Step	Action
1. Create Repository	Log into GitHub, click New, and name it my-portfolio. Keep it Public.
2. Rename File	Ensure your HTML file is named exactly index.html. GitHub looks for this specific name to start the site.
3. Upload	Drag and drop index.html and your profile.jpg into the GitHub upload box. Click Commit changes.
4. Activate	Go to Settings > Pages. Under "Branch," select main and click Save.
4. How the Files Connect
When you upload, GitHub creates a virtual environment that connects your files like this:

Note: If you want to add more projects later, you should create a folder called /images and a folder called /css to keep things organized as your portfolio grows!

Would you like me to rewrite the CSS to make it "Responsive" so it looks just as good on a mobile phone as it does on a laptop?
