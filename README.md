# shawn-website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SHAWNSALVERSON.COM | The Next Chapter</title>
<style>
* { box-sizing:border-box; margin:0; padding:0; }
html { scroll-behavior:smooth; }
body {
  background:#090d18;
  color:#f4f6ff;
  font-family:Arial,sans-serif;
  line-height:1.6;
}
header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:22px 8%;
  position:sticky;
  top:0;
  background:#090d18ed;
  backdrop-filter:blur(12px);
  z-index:10;
}
.logo {font-size:22px;font-weight:900;color:#79aaff;}
nav a {
  color:#cbd5e1;
  text-decoration:none;
  margin-left:22px;
}
nav a:hover {color:#79aaff;}
.hero {
  min-height:78vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  padding:80px 12%;
  background:radial-gradient(ellipse at 80% 40%,#17376b 0%,#090d18 60%);
}
.tag {color:#78aaff;letter-spacing:3px;font-size:13px;}
h1 {font-size:clamp(48px,8vw,90px);line-height:1.05;margin:20px 0;}
h1 span {color:#78aaff;}
.hero p {color:#aab6ca;max-width:550px;font-size:18px;}
.btn {
  display:inline-block;
  margin-top:30px;
  padding:13px 24px;
  background:#397df5;
  color:white;
  border-radius:8px;
  text-decoration:none;
  width:fit-content;
}
section {padding:85px 12%;}
h2 {font-size:36px;margin-bottom:18px;}
.sub {color:#aab6ca;margin-bottom:35px;}
.cards {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:20px;
}
.card {
  padding:25px;
  background:#111a2b;
  border:1px solid #24334d;
  border-radius:14px;
  transition:.2s;
}
.card:hover {transform:translateY(-5px);border-color:#78aaff;}
.card h3 {color:#85adff;margin-bottom:10px;}
.card p {color:#aab6ca;}
.about {background:#0d1423;}
footer {
  text-align:center;
  padding:35px;
  color:#8290a8;
  border-top:1px solid #24334d;
}
#theme {
  background:transparent;
  color:white;
  border:1px solid #78aaff;
  padding:8px 12px;
  border-radius:8px;
  cursor:pointer;
}
body.light {
  background:#f2f5fb;color:#172033;
}
body.light header {background:#f2f5fbee;}
body.light nav a {color:#26334b;}
body.light .about {background:#e6edf9;}
body.light .card {background:white;border-color:#d0d9e8;}
body.light .card p,body.light .sub,body.light .hero p {color:#526078;}
body.light footer {border-color:#d0d9e8;}
@media(max-width:600px) {
  header {padding:16px 5%;flex-wrap:wrap;gap:12px;}
  nav a {margin-left:10px;font-size:13px;}
  section {padding:65px 7%;}
  .hero {padding:65px 7%;}
}
</style>
</head>
<body>

<header>
  <div class="logo">SHAWN.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#interests">Interests</a>
    <button id="theme" onclick="toggleTheme()">☀️</button>
  </nav>
</header>

<main>
<div class="hero" id="home">
  <div class="tag">WELCOME TO MY WORLD</div>
  <h1>I'm Shawn.<br><span>Just Getting Started.</span></h1>
  <p>
    Welcome to my personal website. This is where
    I share my interests, goals, projects, and
    everything I'm working toward.
  </p>
  <a class="btn" href="#about">Discover More →</a>
</div>

<section class="about" id="about">
  <div class="tag">01 / ABOUT ME</div>
  <h2>My Story.</h2>
  <p class="sub">
    I'm Shawn, the owner of this website.
    I'm always looking to learn new things,
    explore new opportunities, and build something
    meaningful for my future.
  </p>
</section>

<section id="interests">
  <div class="tag">02 / WHAT I LIKE</div>
  <h2>My Interests.</h2>
  <p class="sub">A few things that make me who I am.</p>
  <div class="cards">
    <div class="card">
      <h3>🚀 Technology</h3>
      <p>Exploring technology, computers, and new ideas.</p>
    </div>
    <div class="card">
      <h3>📈 Investing</h3>
      <p>Learning about businesses, stocks, and the market.</p>
    </div>
    <div class="card">
      <h3>🏈 Sports</h3>
      <p>Following sports, competition, and teamwork.</p>
    </div>
    <div class="card">
      <h3>🎯 My Future</h3>
      <p>Setting goals and working toward new opportunities.</p>
    </div>
  </div>
</section>

<section class="about" id="goals">
  <div class="tag">03 / LOOKING AHEAD</div>
  <h2>The Next Chapter.</h2>
  <p class="sub">
    Every great journey starts somewhere.
    This website is a place to document the journey,
    celebrate progress, and keep moving forward.
  </p>
</section>
</main>

<footer>
  <p>© 2026 Shawn. All rights reserved.</p>
  <p>Built for the next chapter.</p>
</footer>

<script>
function toggleTheme() {
  document.body.classList.toggle("light");
  document.getElementById("theme").textContent =
    document.body.classList.contains("light") ? "🌙" : "☀️";
}
</script>
</body>
</html>
