<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>JANARTHANA R • Portfolio</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" integrity="sha512-DTOQO9RWCH3ppGqcWaEA1BIZOC6xxalwEsw9c2QQeAIftl+Vegovlnee1c9QX4TctnWMn13TZye+giMm8e2LwA==" crossorigin="anonymous" referrerpolicy="no-referrer" />
  
  <style>
    :root {
      --primary: #6366f1;
      --primary-dark: #4f46e5;
      --text: #1e293b;
      --text-light: #64748b;
      --bg: #f8fafc;
      --card: #ffffff;
      --border: #e2e8f0;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacOSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* HEADER / HERO */
    header {
      min-height: 100vh;
      display: flex;
      align-items: center;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      position: relative;
    }

    .hero-content {
      max-width: 720px;
    }

    .hero-content h1 {
      font-size: clamp(3.2rem, 8vw, 5.5rem);
      font-weight: 800;
      line-height: 1.05;
      margin-bottom: 1.5rem;
    }

    .hero-content h2 {
      font-size: 1.6rem;
      font-weight: 400;
      opacity: 0.9;
      margin-bottom: 2rem;
    }

    .social-links a {
      color: white;
      font-size: 1.8rem;
      margin-right: 1.5rem;
      transition: all 0.3s;
      display: inline-block;
    }

    .social-links a:hover {
      transform: translateY(-4px);
      color: #e0f2fe;
    }

    /* SECTIONS */
    section {
      padding: 120px 0;
    }

    h2.section-title {
      font-size: 3.2rem;
      font-weight: 800;
      text-align: center;
      margin-bottom: 4rem;
      background: linear-gradient(to right, var(--primary), var(--primary-dark));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    /* ABOUT */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: center;
    }

    .about-img {
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 20px 40px rgba(0,0,0,0.12);
    }

    .about-img img {
      width: 100%;
      height: auto;
      display: block;
    }

    /* PROJECTS */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
      gap: 2.5rem;
    }

    .project-card {
      background: var(--card);
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 10px 30px rgba(0,0,0,0.08);
      transition: all 0.35s ease;
    }

    .project-card:hover {
      transform: translateY(-12px);
      box-shadow: 0 20px 50px rgba(99,102,241,0.18);
    }

    .project-img {
      height: 240px;
      background: #e2e8f0;
      position: relative;
    }

    .project-img img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .project-content {
      padding: 1.8rem 2rem 2.2rem;
    }

    .project-content h3 {
      font-size: 1.5rem;
      margin-bottom: 0.8rem;
    }

    .project-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      margin-top: 1.2rem;
    }

    .tag {
      background: #e0e7ff;
      color: var(--primary-dark);
      padding: 0.35rem 0.9rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
    }

    /* CONTACT */
    .contact-content {
      max-width: 680px;
      margin: 0 auto;
      text-align: center;
    }

    .contact-content h3 {
      font-size: 2.2rem;
      margin-bottom: 1.5rem;
    }

    .email-link {
      display: inline-block;
      font-size: 1.5rem;
      color: var(--primary);
      text-decoration: none;
      font-weight: 600;
      margin: 1.5rem 0 2.5rem;
      padding: 0.8rem 2rem;
      border: 2px solid var(--primary);
      border-radius: 50px;
      transition: all 0.3s;
    }

    .email-link:hover {
      background: var(--primary);
      color: white;
    }

    /* FOOTER */
    footer {
      background: var(--text);
      color: white;
      text-align: center;
      padding: 3rem 0 2rem;
      font-size: 0.95rem;
    }

    @media (max-width: 768px) {
      .about-grid {
        grid-template-columns: 1fr;
        gap: 3rem;
      }
      
      .hero-content h1 {
        font-size: 3.8rem;
      }
      
      h2.section-title {
        font-size: 2.6rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container">
      <div class="hero-content">
        <h1>Hi, I'm JANARTHANAN</h1>
        <h2>Beginner Developer & Editor</h2>
        
        <div class="social-links">
          <a href="https://github.com" target=""><i class="fab fa-github"></i></a>
          <a href="https://linkedin.com" target="_blank"><i class="fab fa-linkedin"></i></a>
          <a href="https://twitter.com" target="_blank"><i class="fab fa-x-twitter"></i></a>
          <a href="https://dribbble.com" target="_blank"><i class="fab fa-dribbble"></i></a>
        </div>
      </div>
    </div>
  </header>

  <!-- ABOUT -->
  <section id="about">
    <div class="container">
      <h2 class="section-title">About Me</h2>
      
      <div class="about-grid">
        <div>
          <p>I create clean, modern and user-centered digital experiences. With 5+ years of experience, I specialize in building responsive web applications using modern technologies.</p><br>
          <p>Currently focused on React, Next.js, TypeScript, Tailwind CSS and building accessible, performant interfaces that people love to use.</p>
        </div>
        
        <div class="about-img">
          <!-- Replace with your real photo -->
          <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Portrait">
        </div>
      </div>
    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects" style="background:#f1f5f9;">
    <div class="container">
      <h2 class="section-title">Selected Work</h2>
      
      <div class="projects-grid">

        <div class="project-card">
          <div class="project-img">
            <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Project 1">
          </div>
          <div class="project-content">
            <h3>Finance Dashboard</h3>
            <p>Real-time financial analytics platform with beautiful data visualizations and dark mode support.</p>
            <div class="project-tags">
              <span class="tag">React</span>
              <span class="tag">Chart.js</span>
              <span class="tag">Tailwind</span>
            </div>
          </div>
        </div>

        <div class="project-card">
          <div class="project-img">
            <img src="https://images.unsplash.com/photo-1551650975-60cb5d043c83?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Project 2">
          </div>
          <div class="project-content">
            <h3>E-commerce Redesign</h3>
            <p>Complete UI/UX overhaul for a fashion store — improved conversion rate by 38%.</p>
            <div class="project-tags">
              <span class="tag">Next.js</span>
              <span class="tag">TypeScript</span>
              <span class="tag">Framer Motion</span>
            </div>
          </div>
        </div>

        <div class="project-card">
          <div class="project-img">
            <img src="https://images.unsplash.com/photo-1555066931-bf19c81312a0?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Project 3">
          </div>
          <div class="project-content">
            <h3>Task Management App</h3>
            <p>Kanban-style productivity tool with drag & drop, dark mode and team collaboration.</p>
            <div class="project-tags">
              <span class="tag">React</span>
              <span class="tag">Redux</span>
              <span class="tag">Firebase</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">
      <div class="contact-content">
        <h2 class="section-title">Let's Work Together</h2>
        <h3>Have a project in mind? Let's talk.</h3>
        <a href="mailto:hello@yourdomain.com" class="email-link">
          hello@yourdomain.com
        </a>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <p>© 2026 Alex Rivera — Made with passion</p>
    </div>
  </footer>

</body>
</html>
