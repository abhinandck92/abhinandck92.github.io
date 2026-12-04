<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b1020">
<title>Your Name | Portfolio</title>

<style>
:root {
  --bg: #0b1020;
  --panel: #151f35;
  --text: #f5f7ff;
  --muted: #aab5cc;
  --blue: #9aaaff;
  --mint: #72e2c2;
  --line: rgba(255,255,255,.13);
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 80px;
}

body {
  margin: 0;
  background: radial-gradient(ellipse at 10% 0%, #27345d, transparent 35rem),
              radial-gradient(ellipse at 90% 40%, #123b3a, transparent 28rem),
              var(--bg);
  color: var(--text);
  font: 16px/1.7 system-ui, sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

.container {
  width: min(calc(100% - 36px), 1050px);
  margin: auto;
}

header {
  position: sticky;
  top: 0;
  z-index: 5;
  background: rgba(11,16,32,.9);
  border-bottom: 1px solid var(--line);
}

nav {
  min-height: 70px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.logo {
  font-weight: 900;
  letter-spacing: .06em;
}

.logo span {
  color: var(--mint);
}

.links {
  display: flex;
  gap: 23px;
  color: var(--muted);
}

.links a:hover {
  color: var(--mint);
}

.menu {
  display: none;
  background: var(--panel);
  color: var(--text);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 9px 13px;
}

.hero {
  min-height: 650px;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 35px;
  padding-block: 75px;
}

.eyebrow {
  color: var(--mint);
  font-size: .78rem;
  font-weight: 800;
  letter-spacing: .16em;
  text-transform: uppercase;
}

h1 {
  font-size: clamp(3rem, 8vw, 6rem);
  line-height: 1;
  letter-spacing: -.06em;
  margin: 18px 0;
}

.gradient {
  color: transparent;
  background: linear-gradient(100deg, var(--blue), var(--mint));
  background-clip: text;
}

.intro {
  color: var(--muted);
  font-size: 1.12rem;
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
  border-radius: 999px;
  font-weight: 750;
}

.btn.primary {
  color: #07131a;
  background: linear-gradient(100deg, var(--blue), var(--mint));
  border: 0;
}

.profile {
  background: linear-gradient(145deg, rgba(154,170,255,.16), rgba(114,226,194,.08)), var(--panel);
  border: 1px solid var(--line);
  border-radius: 28px;
  padding: 35px;
  text-align: center;
}

.avatar {
  width: 145px;
  height: 145px;
  margin: 0 auto 20px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: linear-gradient(130deg, var(--blue), var(--mint));
  color: #09131d;
  font-size: 3.5rem;
  font-weight: 900;
}

.profile h2 {
  margin: 0;
}

.profile p {
  color: var(--muted);
}

section {
  padding-block: 65px;
}

.section-head {
  max-width: 680px;
  margin-bottom: 28px;
}

h2 {
  font-size: clamp(2rem, 4vw, 3rem);
  line-height: 1.15;
}

.muted {
  color: var(--muted);
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 17px;
}

.card {
  background: rgba(21,31,53,.9);
  border: 1px solid var(--line);
  border-radius: 20px;
  padding: 24px;
}

.card p {
  color: var(--muted);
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
  background: #1b2943;
  border-radius: 14px;
  padding: 16px;
}

.fact strong {
  display: block;
}

.fact span {
  color: var(--muted);
  font-size: .9rem;
}

.project {
  padding: 0;
  overflow: hidden;
}

.project-icon {
  height: 135px;
  display: grid;
  place-items: center;
  font-size: 2.8rem;
  background: linear-gradient(135deg, rgba(154,170,255,.25), rgba(114,226,194,.16));
}

.project-body {
  padding: 21px;
}

.tag {
  color: var(--mint);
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
  grid-template-columns: 140px 1fr;
  gap: 18px;
  padding: 18px 0;
  border-bottom: 1px solid var(--line);
}

.date {
  color: var(--mint);
  font-weight: 800;
}

.contact {
  text-align: center;
  padding: 48px 25px;
  background: var(--panel);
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
  padding: 24px 0;
  color: var(--muted);
}

@media(max-width:780px) {
  .hero {
    grid-template-columns: 1fr;
    min-height: auto;
  }

  .grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media(max-width:620px) {
  nav {
    flex-wrap: wrap;
    padding: 12px 0;
  }

  .menu {
    display: block;
  }

  .links {
    display: none;
    width: 100%;
    flex-direction: column;
  }

  .links.open {
    display: flex;
  }

  .hero {
    padding-block: 60px;
  }

  .grid, .about {
    grid-template-columns: 1fr;
  }

  section {
    padding-block: 48px;
  }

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
  <a class="logo" href="#home">YOUR<span>NAME</span>.</a>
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
    <div class="eyebrow">Hello, welcome to my website</div>

    <h1>I'm <span class="gradient">Your Name.</span><br>
    Curious by nature.</h1>

    <p class="intro">
      I'm a student, creator, and lifelong learner interested in
      technology, creativity, and discovering new ideas.
      This is my space to share what I do and what I'm learning.
    </p>

    <div class="actions">
      <a class="btn primary" href="#projects">Explore my work ↗</a>
      <a class="btn" href="#contact">Get in touch</a>
    </div>
  </div>

  <aside class="profile">
    <div class="avatar">YN</div>
    <h2>Your Name</h2>
    <p>Student · Creator · Learner</p>
  </aside>
</section>

<section class="container" id="about">
  <div class="section-head">
    <div class="eyebrow">01 / About me</div>
    <h2>A little introduction.</h2>
    <p class="muted">A few words about who I am and what inspires me.</p>
  </div>

  <div class="about">
    <article class="card">
      <p>
        Hi! I'm Your Name. I enjoy learning how things work,
        exploring technology, and turning ideas into projects.
        I believe curiosity is a great starting point for learning.
      </p>
      <p>
        Outside of my projects, I enjoy adding new skills and
        exploring creative ideas. My goal is to keep improving
        and create work that I'm proud of.
      </p>
    </article>

    <div class="card facts">
      <div class="fact"><strong>📍 Location</strong><span>Your city</span></div>
      <div class="fact"><strong>🎓 Focus</strong><span>Learning & growth</span></div>
      <div class="fact"><strong>💡 Interests</strong><span>Tech & creativity</span></div>
      <div class="fact"><strong>🚀 Goal</strong><span>Build great things</span></div>
    </div>
  </div>
</section>

<section class="container" id="projects">
  <div class="section-head">
    <div class="eyebrow">02 / My work</div>
    <h2>Projects & experiments.</h2>
    <p class="muted">Here are some things I'm learning and creating.</p>
  </div>

  <div class="grid">
    <article class="card project">
      <div class="project-icon">🌐</div>
      <div class="project-body">
        <h3>Personal Website</h3>
        <p>A responsive website made with HTML and CSS.</p>
        <span class="tag">HTML · CSS</span>
      </div>
    </article>

    <article class="card project">
      <div class="project-icon">💡</div>
      <div class="project-body">
        <h3>Creative Ideas</h3>
        <p>A collection of experiments, designs, and ideas.</p>
        <span class="tag">CREATIVITY</span>
      </div>
    </article>

    <article class="card project">
      <div class="project-icon">📚</div>
      <div class="project-body">
        <h3>Learning Journal</h3>
        <p>Notes and small projects from the skills I'm learning.</p>
        <span class="tag">LEARNING</span>
      </div>
    </article>
  </div>
</section>

<section class="container" id="skills">
  <div class="section-head">
    <div class="eyebrow">03 / Skills & interests</div>
    <h2>Things I enjoy learning.</h2>
  </div>

  <div class="skills">
    <span class="skill">HTML</span>
    <span class="skill">CSS</span>
    <span class="skill">JavaScript</span>
    <span class="skill">Web Design</span>
    <span class="skill">Problem Solving</span>
    <span class="skill">Creative Thinking</span>
    <span class="skill">Technology</span>
    <span class="skill">Communication</span>
  </div>
</section>

<section class="container" id="journey">
  <div class="section-head">
    <div class="eyebrow">04 / My journey</div>
    <h2>Learning one step at a time.</h2>
  </div>

  <div class="card">
    <div class="timeline-item">
      <div class="date">Currently</div>
      <div>
        <h3>Learning and creating</h3>
        <p>Practising new skills and experimenting with projects.</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="date">Recently</div>
      <div>
        <h3>Started web development</h3>
        <p>Learning how to build websites and publish them online.</p>
      </div>
    </div>

    <div class="timeline-item">
      <div class="date">Next goal</div>
      <div>
        <h3>Build something new</h3>
        <p>Choose a goal you are excited to work towards.</p>
      </div>
    </div>
  </div>
</section>

<section class="container" id="contact">
  <div class="card contact">
    <div class="eyebrow">05 / Contact</div>
    <h2>Let's connect.</h2>

    <p>
      Have a question, an idea, or want to say hello?
      You can find me on a social platform.
    </p>

    <a class="btn primary" href="mailto:hello@example.com">
      ✉ Send me an email
    </a>

    <div class="socials">
      <a href="https://github.com/" target="_blank">GitHub ↗</a>
      <a href="https://www.linkedin.com/" target="_blank">LinkedIn ↗</a>
      <a href="https://www.instagram.com/" target="_blank">Instagram ↗</a>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="container">
    <span>© <span id="year"></span> Your Name.</span>
    <span>Made with curiosity · HTML, CSS & JavaScript</span>
  </div>
</footer>

<script>
document.getElementById("year").textContent =
  new Date().getFullYear();

const menu = document.getElementById("menu");
const links = document.getElementById("links");

menu.addEventListener("click", () => {
  const open = links.classList.toggle("open");
  menu.textContent = open ? "✕ Close" : "☰ Menu";
});

links.querySelectorAll("a").forEach(a => {
  a.addEventListener("click", () => {
    links.classList.remove("open");
    menu.textContent = "☰ Menu";
  });
});
</script>

</body>
</html>
