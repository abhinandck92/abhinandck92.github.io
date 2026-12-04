<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<meta name="description" content="Personal portfolio of ABHINAND. C. K">
<title>ABHINAND. C. K | Portfolio</title>

<style>
:root {
  --bg: #0d1523;
  --panel: #152238;
  --text: #f4f7fb;
  --muted: #aebbd0;
  --accent: #8db7ff;
  --line: rgba(255,255,255,.12);
}

* { box-sizing: border-box; }

html {
  scroll-behavior: smooth;
  scroll-padding-top: 85px;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font: 16px/1.7 system-ui, sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(1050px, calc(100% - 36px));
  margin: auto;
}

header {
  position: sticky;
  top: 0;
  z-index: 5;
  background: rgba(13,21,35,.94);
  border-bottom: 1px solid var(--line);
}

nav {
  min-height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.logo {
  font-weight: 850;
  letter-spacing: .04em;
}

.logo span { color: var(--accent); }

.links {
  display: flex;
  gap: 24px;
  color: var(--muted);
}

.links a:hover { color: var(--accent); }

.menu {
  display: none;
  background: var(--panel);
  color: var(--text);
  border: 1px solid var(--line);
  border-radius: 9px;
  padding: 8px 12px;
}

.hero {
  min-height: 590px;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 35px;
  padding: 75px 0;
}

.eyebrow {
  color: var(--accent);
  font-size: .78rem;
  font-weight: 800;
  letter-spacing: .15em;
  text-transform: uppercase;
}

h1 {
  font-size: clamp(2.8rem, 7vw, 5.4rem);
  line-height: 1.06;
  letter-spacing: -.055em;
  margin: 18px 0;
}

.gradient { color: var(--accent); }

.intro {
  color: var(--muted);
  font-size: 1.1rem;
  max-width: 620px;
}

.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 28px;
}

.btn {
  display: inline-block;
  padding: 11px 19px;
  border: 1px solid var(--line);
  border-radius: 8px;
  font-weight: 700;
}

.btn.primary {
  background: var(--accent);
  color: #101827;
  border-color: var(--accent);
}

.profile {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 22px;
  padding: 34px;
  text-align: center;
}

.avatar {
  width: 140px;
  height: 140px;
  margin: 0 auto 20px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: var(--accent);
  color: #101827;
  font-size: 2.5rem;
  font-weight: 900;
}

.profile h2 { margin: 0; }

.profile p { color: var(--muted); }

section { padding: 62px 0; }

.section-head {
  max-width: 680px;
  margin-bottom: 27px;
}

h2 {
  font-size: clamp(2rem, 4vw, 3rem);
  line-height: 1.15;
}

h3 { margin: 0 0 8px; }

.muted, .card p { color: var(--muted); }

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 17px;
}

.card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 18px;
  padding: 23px;
}

.about {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.facts {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.fact {
  background: rgba(255,255,255,.045);
  border-radius: 12px;
  padding: 14px;
}

.fact strong { display: block; }

.fact span {
  color: var(--muted);
  font-size: .9rem;
}

.project {
  padding: 0;
  overflow: hidden;
}

.project-icon {
  height: 125px;
  display: grid;
  place-items: center;
  font-size: 2.6rem;
  background: rgba(141,183,255,.15);
}

.project-body { padding: 21px; }

.tag {
  color: var(--accent);
  font-size: .85rem;
  font-weight: 750;
}

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill {
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: 8px 15px;
  color: var(--muted);
}

.timeline-item {
  display: grid;
  grid-template-columns: 130px 1fr;
  gap: 18px;
  padding: 17px 0;
  border-bottom: 1px solid var(--line);
}

.timeline-item:last-child { border-bottom: 0; }

.date {
  color: var(--accent);
  font-weight: 800;
}

.contact {
  text-align: center;
  padding: 45px 24px;
}

.contact p {
  max-width: 560px;
  margin: 0 auto 22px;
  color: var(--muted);
}

.socials {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
  margin-top: 22px;
  color: var(--muted);
}

footer {
  border-top: 1px solid var(--line);
  padding: 22px 0;
  color: var(--muted);
}

footer .container {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

@media (max-width: 780px) {
  .hero { grid-template-columns: 1fr; }
  .grid { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 620px) {
  nav { flex-wrap: wrap; padding: 12px 0; }

  .menu { display: block; }

  .links {
    display: none;
    width: 100%;
    flex-direction: column;
    gap: 12px;
    padding: 8px 0 12px;
  }

  .links.open { display: flex; }

  .grid, .about { grid-template-columns: 1fr; }

  section { padding: 46px 0; }

  .timeline-item {
    grid-template-columns: 1fr;
    gap: 3px;
  }
}
</style>
</head>

<body>

<header>
<nav class="container">
  <a class="logo" href="#home">ABHINAND<span>. C. K</span></a>

  <button class="menu" id="menu">☰ Menu</button>

  <div class="links" id="links">
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#skills">Skills</a>
    <a href="#journey">Journey</a>
    <a href="#contact">Contact</a>
  </div>
</nav>
</header>

<main>

<section class="hero container" id="home">
  <div>
    <div class="eyebrow">Welcome to my portfolio</div>

    <h1>Hello, I'm<br>
    <span class="gradient">ABHINAND. C. K</span></h1>

    <p class="intro">
      I'm a curious learner interested in technology,
      creativity and building useful things.
      This website is where I share my interests,
      skills and projects as I continue learning.
    </p>

    <div class="actions">
      <a class="btn primary" href="#projects">Explore my work ↗</a>
      <a class="btn" href="#contact">Contact</a>
    </div>
  </div>

  <aside class="profile">
    <div class="avatar">ACK</div>
    <h2>ABHINAND. C. K</h2>
    <p>Student · Learner · Creator</p>
  </aside>
</section>

<section class="container" id="about">
  <div class="section-head">
    <div class="eyebrow">01 / About me</div>
    <h2>A little about me.</h2>
    <p class="muted">A short introduction and the things that motivate me.</p>
  </div>

  <div class="about">
    <article class="card">
      <h3>Who I am</h3>

      <p>
        Hello! I'm ABHINAND. C. K.
        I enjoy learning new things, exploring technology
        and developing my creative skills.
        I believe that every project is an opportunity
        to learn, improve and try something new.
      </p>

      <p>
        I'm working on building my knowledge step by step
        and turning ideas into practical projects.
        This portfolio will grow as I gain more experience.
      </p>
    </article>

    <div class="card facts">
      <div class="fact">
        <strong>🎓 Focus</strong>
        <span>Learning and growth</span>
      </div>

      <div class="fact">
        <strong>💡 Interests</strong>
        <span>Technology and creativity</span>
      </div>

      <div class="fact">
        <strong>🧩 Approach</strong>
        <span>Curious and practical</span>
      </div>

      <div class="fact">
        <strong>🚀 Goal</strong>
        <span>Keep improving</span>
      </div>
    </div>
  </div>
</section>

<section class="container" id="projects">
  <div class="section-head">
    <div class="eyebrow">02 / My work</div>
    <h2>Projects and learning.</h2>
    <p class="muted">
      Sample sections you can update with your real projects.
    </p>
  </div>

  <div class="grid">

    <article class="card project">
      <div class="project-icon">🌐</div>
      <div class="project-body">
        <h3>Personal Portfolio</h3>
        <p>A responsive personal website built to introduce myself and share my work.</p>
        <span class="tag">HTML · CSS · RESPONSIVE DESIGN</span>
      </div>
    </article>

    <article class="card project">
      <div class="project-icon">💻</div>
      <div class="project-body">
        <h3>Web Development Practice</h3>
        <p>Small practice activities to understand how websites are structured and styled.</p>
        <span class="tag">WEB DEVELOPMENT</span>
      </div>
    </article>

    <article class="card project">
      <div class="project-icon">📘</div>
      <div class="project-body">
        <h3>Learning Notes</h3>
        <p>A growing collection of useful notes, ideas and things I discover while learning.</p>
        <span class="tag">CONTINUOUS LEARNING</span>
      </div>
    </article>

  </div>
</section>

<section class="container" id="skills">
  <div class="section-head">
    <div class="eyebrow">03 / Skills</div>
    <h2>Skills and interests.</h2>
    <p class="muted">
      Keep only the skills that describe you accurately.
    </p>
  </div>

  <div class="skills">
    <span class="skill">HTML</span>
    <span class="skill">CSS</span>
    <span class="skill">JavaScript — learning</span>
    <span class="skill">Computer Skills</span>
    <span class="skill">Communication</span>
    <span class="skill">Problem Solving</span>
    <span class="skill">Creative Thinking</span>
    <span class="skill">Teamwork</span>
  </div>
</section>

<section class="container" id="journey">
  <div class="section-head">
    <div class="eyebrow">04 / My journey</div>
    <h2>Learning step by step.</h2>
  </div>

  <div class="card">

    <div class="timeline-item">
      <div class="date">Now</div>
      <div>
        <h3>Learning and practising</h3>
        <p class="muted">Developing new skills and exploring creative ideas.</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="date">Recently</div>
      <div>
        <h3>Building a portfolio</h3>
        <p class="muted">Creating a personal website and learning how to publish it online.</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="date">Next goal</div>
      <div>
        <h3>Creating more projects</h3>
        <p class="muted">Applying what I learn to new and useful projects.</p>
      </div>
    </div>

  </div>
</section>

<section class="container" id="contact">
  <div class="card contact">
    <div class="eyebrow">05 / Contact</div>
    <h2>Thank you for visiting.</h2>

    <p>
      I'm continuing to learn and build new things.
      You can add your public contact or social profile links here when you're ready.
    </p>

    <div class="socials">
      <a href="https://github.com/" target="_blank"
         rel="noopener noreferrer">GitHub ↗</a>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="container">
    <span>© <span id="year"></span> ABHINAND. C. K</span>
    <span>Personal Portfolio</span>
  </div>
</footer>

<script>
document.getElementById("year").textContent =
  new Date().getFullYear();

const menu = document.getElementById("menu");
const links = document.getElementById("links");

menu.addEventListener("click", () => {
  const isOpen = links.classList.toggle("open");
  menu.setAttribute("aria-expanded", String(isOpen));
  menu.textContent = isOpen ? "✕ Close" : "☰ Menu";
});

links.querySelectorAll("a").forEach(link => {
  link.addEventListener("click", () => {
    links.classList.remove("open");
    menu.setAttribute("aria-expanded", "false");
    menu.textContent = "☰ Menu";
  });
});
</script>

</body>
</html>
