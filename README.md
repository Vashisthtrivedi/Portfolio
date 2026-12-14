<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vashisth Trivedi | Video Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;900&display=swap" rel="stylesheet">
<style>
:root { --bg:#0b0b0d; --red:#e11d48; --text:#f5f5f5; --muted:#a3a3a3; }
* { box-sizing:border-box; margin:0; padding:0; }
html { scroll-behavior:smooth; }
body { background:var(--bg); color:var(--text); font-family:'Inter',system-ui,sans-serif; overflow-x:hidden; }
a { color:inherit; text-decoration:none; }
/* Top nav */
.nav { position:fixed; top:0; left:0; right:0; z-index:50; display:flex; align-items:center; gap:28px; padding:16px 4%; background:linear-gradient(180deg,rgba(0,0,0,.85),transparent); transition:background .3s; }
.nav.solid { background:#0b0b0d; }
.brand { font-weight:900; font-size:22px; letter-spacing:-.5px; color:var(--red); white-space:nowrap; }
.brand span { color:var(--text); font-weight:500; }
.nav-links { display:flex; gap:20px; font-size:14px; color:#e5e5e5; overflow-x:auto; scrollbar-width:none; }
.nav-links::-webkit-scrollbar { display:none; }
.nav-links a { white-space:nowrap; opacity:.85; }
.nav-links a:hover { opacity:1; color:#fff; }
.nav-cta { margin-left:auto; background:var(--red); color:#fff; font-weight:700; font-size:13px; padding:8px 16px; border-radius:4px; white-space:nowrap; }
/* Hero billboard */
.hero { position:relative; height:min(88vh,820px); min-height:520px; overflow:hidden; }
.hero-bg { position:absolute; inset:0; background:#111 center/cover no-repeat; transform:scale(1.05); transition:opacity .4s; }
.hero-shade { position:absolute; inset:0; background:linear-gradient(90deg,rgba(11,11,13,.95) 0%,rgba(11,11,13,.6) 40%,rgba(11,11,13,0) 75%), linear-gradient(0deg,var(--bg) 0%,rgba(11,11,13,0) 35%); }
.hero-info { position:absolute; left:4%; bottom:18%; max-width:560px; z-index:2; }
.hero-tag { display:inline-flex; align-items:center; gap:8px; font-size:13px; font-weight:700; letter-spacing:3px; color:var(--muted); text-transform:uppercase; margin-bottom:12px; }
.hero-tag b { color:var(--red); font-size:20px; letter-spacing:0; }
.hero-title { font-size:clamp(32px,5vw,58px); font-weight:900; line-height:1.02; letter-spacing:-1px; margin-bottom:14px; text-shadow:0 2px 12px rgba(0,0,0,.6); }
.hero-desc { font-size:clamp(14px,1.4vw,18px); color:#ddd; line-height:1.45; margin-bottom:22px; text-shadow:0 1px 6px rgba(0,0,0,.6); }
.btns { display:flex; gap:12px; flex-wrap:wrap; }
.btn { display:inline-flex; align-items:center; gap:10px; font-weight:700; font-size:17px; padding:11px 26px; border-radius:4px; border:0; cursor:pointer; font-family:inherit; }
.btn-play { background:#fff; color:#000; }
.btn-play:hover { background:rgba(255,255,255,.8); }
.btn-more { background:rgba(109,109,110,.7); color:#fff; }
.btn-more:hover { background:rgba(109,109,110,.5); }
.btn svg { width:22px; height:22px; }
/* Player inside the hero */
.player { position:absolute; inset:0; z-index:3; background:#000; display:none; align-items:center; justify-content:center; padding-top:64px; }
.player.on { display:flex; }
.player-frame { width:min(92vw,calc((88vh - 140px) * 16 / 9)); aspect-ratio:16/9; background:#000; }
.player-frame.tall { width:auto; height:calc(100% - 70px); aspect-ratio:9/16; max-width:92vw; }
.player-frame iframe { width:100%; height:100%; border:0; display:block; }
.player-bar { position:absolute; left:4%; right:4%; bottom:14px; display:flex; align-items:center; gap:16px; font-size:14px; color:var(--muted); }
.player-bar strong { color:#fff; font-size:16px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.player-bar a { margin-left:auto; white-space:nowrap; color:#fff; text-decoration:underline; text-underline-offset:3px; }
.player-close { position:absolute; top:76px; right:4%; z-index:4; background:rgba(0,0,0,.6); color:#fff; border:1px solid rgba(255,255,255,.4); width:40px; height:40px; border-radius:50%; font-size:20px; cursor:pointer; }
/* Rows */
.rows { position:relative; z-index:5; margin-top:-90px; padding-bottom:40px; }
.row { margin-bottom:38px; scroll-margin-top:80px; }
.row h2 { font-size:clamp(17px,1.6vw,22px); font-weight:700; padding:0 4%; margin-bottom:10px; display:flex; align-items:baseline; gap:12px; }
.row h2 small { font-size:12px; font-weight:500; color:var(--muted); }
.track { display:flex; gap:8px; overflow-x:auto; padding:18px 4% 22px; scroll-snap-type:x mandatory; scrollbar-width:none; }
.track::-webkit-scrollbar { display:none; }
.card { flex:0 0 clamp(220px,22vw,320px); aspect-ratio:16/9; position:relative; border-radius:6px; overflow:hidden; cursor:pointer; background:#1f1f23; border:0; padding:0; color:#fff; font-family:inherit; text-align:left; scroll-snap-align:start; transition:transform .3s ease, box-shadow .3s ease; }
.card:hover, .card:focus-visible { transform:scale(1.08); z-index:2; box-shadow:0 14px 30px rgba(0,0,0,.7); outline:none; }
.card img { width:100%; height:100%; object-fit:cover; display:block; }
.card .poster { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; font-weight:900; font-size:28px; letter-spacing:-1px; }
.card .meta { position:absolute; left:0; right:0; bottom:0; padding:28px 12px 10px; background:linear-gradient(0deg,rgba(0,0,0,.92),rgba(0,0,0,0)); }
.card .meta b { display:block; font-size:14px; line-height:1.25; }
.card .meta span { font-size:11px; color:var(--muted); letter-spacing:1px; text-transform:uppercase; }
.card .badge { position:absolute; top:8px; left:8px; background:var(--red); font-size:10px; font-weight:900; letter-spacing:1px; padding:3px 6px; border-radius:2px; }
.card .num { position:absolute; top:6px; right:10px; font-weight:900; font-size:13px; color:rgba(255,255,255,.75); }
.card .playicon { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; opacity:0; transition:opacity .25s; background:rgba(0,0,0,.25); }
.card:hover .playicon, .card:focus-visible .playicon { opacity:1; }
.card .playicon i { width:48px; height:48px; border-radius:50%; border:2px solid #fff; background:rgba(0,0,0,.5); display:flex; align-items:center; justify-content:center; font-style:normal; font-size:18px; padding-left:3px; }
.card.tall { flex-basis:clamp(150px,13vw,190px); aspect-ratio:9/16; }
/* Contact + footer */
.contact { text-align:center; padding:50px 4% 30px; border-top:1px solid #222; }
.contact h3 { font-size:clamp(22px,3vw,34px); font-weight:900; margin-bottom:10px; }
.contact p { color:var(--muted); margin-bottom:22px; }
.foot { display:flex; justify-content:center; gap:28px; padding:20px 4% 50px; font-size:13px; color:var(--muted); }
.foot a:hover { color:#fff; }
@media (max-width:700px) {
  .nav { gap:14px; } .nav-links { display:none; } .brand { font-size:18px; }
  .hero { height:78vh; min-height:480px; } .hero-info { bottom:16%; right:4%; }
  .btn { font-size:15px; padding:9px 18px; }
  .rows { margin-top:-60px; }
  .player-frame { width:100vw; } .player-close { top:70px; }
}
</style>
</head>
<body>
<nav class="nav" id="nav">
  <div class="brand">VASHISTH<span>&nbsp;TRIVEDI</span></div>
  <div class="nav-links" id="navLinks"></div>
  <a class="nav-cta" href="mailto:3vedivashisth@gmail.com">Hire Me</a>
</nav>
<header class="hero" id="hero">
  <div class="hero-bg" id="heroBg"></div>
  <div class="hero-shade"></div>
  <div class="hero-info">
    <div class="hero-tag"><b>V</b> <span id="heroCat">Featured</span></div>
    <h1 class="hero-title" id="heroTitle"></h1>
    <p class="hero-desc" id="heroDesc"></p>
    <div class="btns">
      <button class="btn btn-play" id="heroPlay"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M6 4l15 8-15 8z"/></svg>Play</button>
      <a class="btn btn-more" href="#rows"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 11v6M12 7.5v.5"/></svg>Browse all work</a>
    </div>
  </div>
  <div class="player" id="player">
    <button class="player-close" id="playerClose" aria-label="Close player">&#10005;</button>
    <div class="player-frame" id="playerFrame"></div>
    <div class="player-bar"><strong id="playerTitle"></strong><span id="playerCat"></span><a id="playerLink" target="_blank" rel="noopener">Open original &#8599;</a></div>
  </div>
</header>
<main class="rows" id="rows"></main>
<section class="contact">
  <h3>Broadcast journalist, video producer &amp; AI workflow creator.</h3>
  <p>10+ years across CBC News, SGI, India film and social content. Let's make something.</p>
  <a class="btn btn-play" href="mailto:3vedivashisth@gmail.com">Hire Me</a>
</section>
<footer class="foot">
  <a href="https://www.instagram.com/storywithcamera/" target="_blank" rel="noopener">Instagram</a>
  <a href="https://www.linkedin.com/in/vashisth-trivedi-61369a69/" target="_blank" rel="noopener">LinkedIn</a>
  <a href="mailto:3vedivashisth@gmail.com">Email</a>
</footer>
<script>
/* ===== EDIT YOUR WORK HERE =====
   Each category becomes a row. Each item: title, url (YouTube, Vimeo, Instagram reel or profile).
   Items with a blank url are hidden. "featured: true" puts that video in the big banner on load. */
var CATEGORIES = [
  { id: "cbc", name: "CBC Highlights", sub: "CBC News production", items: [
    { title: "Iqaluit Girls Hockey", url: "https://www.youtube.com/watch?v=h1bbwAwPPFI", featured: true, desc: "A CBC News story from Iqaluit: shot, produced and edited in the field." },
    { title: "Saskatchewan Local Stories", url: "https://www.youtube.com/watch?v=y7lXbQFy-3w" },
    { title: "Big River News", url: "https://www.youtube.com/watch?v=IxD6LyKJKSw" },
    { title: "History of Northern Sask", url: "https://youtu.be/388BuSc71wI" } ] },
  { id: "cbcweb", name: "CBC Social & Web Editing", sub: "Digital packaging for web & social", items: [
    { title: "How Facebook's News Ban Helped a Regina Garbage Company (Just Bins)", url: "https://www.youtube.com/watch?v=2_8Cade2Yg8" },
    { title: "Why Saskatchewan Is Looking to Build a Small Modular Reactor", url: "https://www.youtube.com/watch?v=Avo_rkLQGEc" } ] },
  { id: "catalyst", name: "Catalyst // AI Graphics", sub: "Short-form reels with AI-generated graphics", items: [
    { title: "Catalyst AI Graphics Reel 01", url: "https://www.instagram.com/reel/Dd7Zd63zAwT/" },
    { title: "Catalyst AI Graphics Reel 02", url: "https://www.instagram.com/reel/DYvhpQdJq7k/" } ] },
  { id: "sgi", name: "SGI Digital Media", sub: "Saskatchewan Government Insurance", items: [
    { title: "Digital Transformation", url: "https://vimeo.com/790500275" },
    { title: "Butler Buyers Insurance", url: "https://vimeo.com/790508023" },
    { title: "E-Inspection Showcase", url: "https://vimeo.com/791283811" },
    { title: "Marketing Creative", url: "https://vimeo.com/437240696" },
    { title: "Community Impact Project", url: "https://vimeo.com/499659867" },
    { title: "Rural Road Safety (STARS)", url: "https://www.youtube.com/watch?v=cWKeXFl74f0" },
    { title: "SGI FYI Motorcycle", url: "https://www.youtube.com/watch?v=STkA4IFzbOc" } ] },
  { id: "india", name: "India Projects", sub: "Film, music video & commercial work", items: [
    { title: "Music Video Portfolio", url: "https://www.youtube.com/watch?v=7bOpbHsEeEA" },
    { title: "Commercial Reels", url: "https://www.youtube.com/watch?v=comot2PoYQY" },
    { title: "Documentary Work", url: "https://www.youtube.com/watch?v=ey7XGdPC2nw" },
    { title: "Assistant Director Work", url: "https://www.youtube.com/watch?v=wuHSD8YVw1A" } ] },
  { id: "npo", name: "Non-Profit", sub: "Community storytelling", items: [
    { title: "Regina Museum Series", url: "https://www.youtube.com/watch?v=eZqw9Os2FE4" },
    { title: "The Caring Place Archive", url: "https://www.youtube.com/@thecaringplacetcp5890" } ] },
  { id: "social", name: "Social Channels I Manage", sub: "Content & strategy", items: [
    { title: "Agave Authentic Mexican Grill", url: "https://www.instagram.com/agavemexigrill/", label: "RESTAURANT" },
    { title: "Catalyst Accelerated Learning", url: "https://www.instagram.com/catalyst.accelerated.learning/", label: "EDUCATION" },
    { title: "Pendu Hunter Events SK", url: "", label: "EVENTS" },
    { title: "Regina Dolphins", url: "", label: "SPORT" } ] }
];
/* ===== END OF EDITABLE AREA ===== */
(function () {
  var POSTERS = ["linear-gradient(135deg,#7f1d1d,#111)", "linear-gradient(135deg,#312e81,#111)", "linear-gradient(135deg,#065f46,#111)", "linear-gradient(135deg,#9a3412,#111)", "linear-gradient(135deg,#581c87,#111)"];
  function info(u) {
    var m;
    if ((m = u.match(/(?:youtube\.com\/watch\?v=|youtu\.be\/|youtube\.com\/shorts\/)([\w-]{6,})/i))) return { kind: "YouTube", embed: "https://www.youtube.com/embed/" + m[1] + "?autoplay=1&rel=0", thumb: "https://i.ytimg.com/vi/" + m[1] + "/hqdefault.jpg", big: "https://i.ytimg.com/vi/" + m[1] + "/maxresdefault.jpg", tall: /shorts/.test(u) };
    if ((m = u.match(/vimeo\.com\/(\d+)/i))) return { kind: "Vimeo", embed: "https://player.vimeo.com/video/" + m[1] + "?autoplay=1", thumb: "https://vumbnail.com/" + m[1] + ".jpg", big: "https://vumbnail.com/" + m[1] + "_large.jpg" };
    if ((m = u.match(/instagram\.com\/(?:reel|reels|p|tv)\/([\w-]+)/i))) return { kind: "Instagram Reel", embed: "https://www.instagram.com/reel/" + m[1] + "/embed/", tall: true };
    if (/instagram\.com/i.test(u)) return { kind: "Instagram", link: true };
    if (/youtube\.com\/@/i.test(u)) return { kind: "YouTube Channel", link: true };
    return { kind: "Link", link: true };
  }
  function el(t, c, x) { var e = document.createElement(t); if (c) e.className = c; if (x != null) e.textContent = x; return e; }
  var rows = document.getElementById("rows"), navLinks = document.getElementById("navLinks");
  var featured = null, current = null;
  CATEGORIES.forEach(function (cat, ci) {
    var items = cat.items.filter(function (it) { return it.url && it.url.trim(); });
    if (!items.length) return;
    var row = el("section", "row"); row.id = cat.id;
    var h = el("h2", null, cat.name); if (cat.sub) h.appendChild(el("small", null, cat.sub)); row.appendChild(h);
    var a = el("a", null, cat.name); a.href = "#" + cat.id; navLinks.appendChild(a);
    var track = el("div", "track");
    items.forEach(function (it, i) {
      var d = info(it.url.trim()); it._d = d; it._cat = cat.name;
      if (!featured && it.featured && !d.link) featured = it;
      var card = el("button", "card" + (d.tall ? " tall" : "")); card.type = "button";
      card.setAttribute("aria-label", (d.link ? "Open " : "Play ") + it.title);
      if (d.thumb) {
        var img = el("img"); img.loading = "lazy"; img.alt = ""; img.src = d.thumb;
        img.onerror = function () { img.remove(); card.style.background = POSTERS[(ci + i) % POSTERS.length]; };
        card.appendChild(img);
      } else {
        card.style.background = POSTERS[(ci + i) % POSTERS.length];
        card.appendChild(el("div", "poster", d.tall ? "AI GFX" : (it.label || "@")));
      }
      if (cat.id === "catalyst") card.appendChild(el("div", "badge", "AI"));
      card.appendChild(el("div", "num", String(i + 1).padStart(2, "0")));
      var meta = el("div", "meta"); meta.appendChild(el("b", null, it.title)); meta.appendChild(el("span", null, d.link ? (it.label ? it.label + " · " : "") + d.kind + " ↗" : d.kind)); card.appendChild(meta);
      var pi = el("div", "playicon"); pi.appendChild(el("i", null, d.link ? "↗" : "▶")); card.appendChild(pi);
      card.onclick = function () { if (d.link) { window.open(it.url.trim(), "_blank", "noopener"); } else { setHero(it); play(it); } };
      track.appendChild(card);
    });
    row.appendChild(track); rows.appendChild(row);
  });
  if (!featured) CATEGORIES.some(function (c) { return c.items.some(function (it) { if (it._d && !it._d.link) { featured = it; return true; } }); });
  var player = document.getElementById("player"), frame = document.getElementById("playerFrame");
  function setHero(it) {
    current = it;
    var bg = document.getElementById("heroBg");
    bg.style.backgroundImage = it._d.big ? "url('" + it._d.big + "'), url('" + (it._d.thumb || "") + "')" : "linear-gradient(135deg,#7f1d1d,#0b0b0d)";
    document.getElementById("heroCat").textContent = it._cat;
    document.getElementById("heroTitle").textContent = it.title;
    document.getElementById("heroDesc").textContent = it.desc || ("From " + it._cat + ". Press play to watch it here.");
  }
  function play(it) {
    frame.innerHTML = "";
    frame.className = "player-frame" + (it._d.tall ? " tall" : "");
    var f = document.createElement("iframe");
    f.src = it._d.embed; f.title = it.title;
    f.allow = "autoplay; encrypted-media; picture-in-picture; fullscreen; clipboard-write"; f.setAttribute("allowfullscreen", "");
    frame.appendChild(f);
    document.getElementById("playerTitle").textContent = it.title;
    document.getElementById("playerCat").textContent = it._cat;
    document.getElementById("playerLink").href = it.url.trim();
    player.classList.add("on");
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
  function closePlayer() { player.classList.remove("on"); frame.innerHTML = ""; }
  document.getElementById("playerClose").onclick = closePlayer;
  document.addEventListener("keydown", function (e) { if (e.key === "Escape") closePlayer(); });
  document.getElementById("heroPlay").onclick = function () { if (current) play(current); };
  if (featured) setHero(featured);
  var nav = document.getElementById("nav");
  window.addEventListener("scroll", function () { nav.classList.toggle("solid", window.scrollY > 40); });
})();
</script>
</body>
</html>
