// ===== EDIT YOUR PROJECTS HERE =====
// cat: "ads", "vsl" or "story". image and video are optional file names, e.g. "ad1.jpg"
const projects = [
  { cat: "ads",   icon: "🛍️", title: "[Product ad title]", desc: "[Goal, audience and your role]", tools: "[Tools]", image: "", video: "" },
  { cat: "vsl",   icon: "🗣️", title: "[VSL project title]", desc: "[Goal, audience and your role]", tools: "[Tools]", image: "", video: "" },
  { cat: "story", icon: "✨", title: "[Story project title]", desc: "[Premise and your role]", tools: "[Tools]", image: "", video: "" }
];

const $ = id => document.getElementById(id);
let current = 0;

function thumb(p) {
  const box = document.createElement("div");
  box.className = "thumb";
  if (p.image) {
    const img = new Image();
    img.src = p.image;
    img.alt = p.title;
    box.append(img);
  } else box.textContent = p.icon;
  return box;
}

projects.forEach((p, i) => {
  const card = document.createElement("button");
  card.className = "card";
  const title = document.createElement("h3");
  title.textContent = p.title;
  card.append(thumb(p), title);
  card.onclick = () => { show(i); $("popup").showModal(); };
  // 3D tilt that follows the mouse
  card.onpointermove = e => {
    const r = card.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width - 0.5;
    const y = (e.clientY - r.top) / r.height - 0.5;
    card.style.transform = `perspective(700px) rotateY(${x * 12}deg) rotateX(${-y * 12}deg)`;
  };
  card.onpointerleave = () => card.style.transform = "";
  document.querySelector(`[data-cat="${p.cat}"]`).append(card);
});

function show(i) {
  current = (i + projects.length) % projects.length;
  const p = projects[current];
  let media = thumb(p);
  if (p.video) {
    media = document.createElement("video");
    media.src = p.video;
    media.controls = true;
    media.playsInline = true;
    if (p.image) media.poster = p.image;
  }
  $("media").replaceChildren(media);
  $("title").textContent = p.title;
  $("desc").textContent = p.desc;
  $("used").textContent = p.tools;
}

$("prev").onclick = () => show(current - 1);
$("next").onclick = () => show(current + 1);
$("close").onclick = () => $("popup").close();
$("popup").onclose = () => $("media").replaceChildren(); // stops the video
$("popup").onclick = e => { if (e.target === $("popup")) $("popup").close(); };

// Mascot reactions
const lines = ["Hi there! 👋", "Lights, camera, create!", "That tickles!", "Go peek at the projects!"];
let n = 0;
$("mascot").onclick = () => {
  $("bubble").textContent = lines[n++ % lines.length];
  $("mascot").classList.remove("happy");
  void $("mascot").offsetWidth; // restarts the jump
  $("mascot").classList.add("happy");
};
$("mascot").onanimationend = () => $("mascot").classList.remove("happy");

// Eyes follow the pointer
document.addEventListener("pointermove", e => {
  document.querySelectorAll(".eye i").forEach(eye => {
    const r = eye.parentElement.getBoundingClientRect();
    const a = Math.atan2(e.clientY - r.y - r.height / 2, e.clientX - r.x - r.width / 2);
    eye.style.transform = `translate(${Math.cos(a) * 6}px, ${Math.sin(a) * 6}px)`;
  });
});

// Floating decorations
["🌸", "⭐", "💜", "🎬", "☁️", "✨"].forEach((s, i) => {
  const d = document.createElement("span");
  d.className = "deco";
  d.textContent = s;
  d.setAttribute("aria-hidden", "true");
  d.style.cssText = `left:${5 + i * 17}%;top:${15 + (i % 3) * 30}%;animation-delay:-${i}s`;
  document.body.append(d);
});
