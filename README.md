<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Frameza – Professional Video Editing That Converts</title>
<meta name="description" content="Frameza specializes in high-performing advertising videos for businesses, brands, and online stores. Turn views into customers."/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
  :root {
    --black: #080808;
    --dark: #111111;
    --dark2: #1a1a1a;
    --dark3: #242424;
    --mid: #3a3a3a;
    --light: #b0b0b0;
    --white: #f5f3ef;
    --gold: #c9a84c;
    --gold2: #e8c97a;
    --gold-light: rgba(201,168,76,0.12);
    --gold-border: rgba(201,168,76,0.25);
    --font-display: 'Cormorant Garamond', serif;
    --font-body: 'DM Sans', sans-serif;
    --transition: 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }
  [data-lang="ar"] { direction: rtl; }
  *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--black);
    color: var(--white);
    font-family: var(--font-body);
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }
  ::selection { background: var(--gold); color: var(--black); }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--black); }
  ::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 2px; }

  /* NOISE OVERLAY */
  body::before {
    content:'';
    position:fixed;
    inset:0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events:none;
    z-index:9999;
    opacity:0.4;
  }

  /* TYPOGRAPHY */
  h1,h2,h3,h4 { font-family: var(--font-display); font-weight: 300; line-height: 1.15; }
  h1 { font-size: clamp(2.8rem, 7vw, 6rem); letter-spacing: -0.02em; }
  h2 { font-size: clamp(2rem, 4.5vw, 3.8rem); letter-spacing: -0.01em; }
  h3 { font-size: clamp(1.2rem, 2vw, 1.6rem); }
  p { font-size: 0.95rem; color: var(--light); }

  /* LAYOUT */
  .container { max-width: 1200px; margin: 0 auto; padding: 0 2rem; }
  section { padding: 7rem 0; }

  /* GOLD LINE ACCENT */
  .gold-line {
    display: inline-block; width: 3rem; height: 1px;
    background: var(--gold); margin-bottom: 1.5rem; vertical-align: middle;
  }
  .section-label {
    font-family: var(--font-body);
    font-size: 0.7rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: 1.2rem;
  }

  /* ── HEADER ── */
  header {
    position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
    padding: 1.4rem 0;
    transition: background var(--transition), padding var(--transition);
  }
  header.scrolled {
    background: rgba(8,8,8,0.92);
    backdrop-filter: blur(20px);
    padding: 1rem 0;
    border-bottom: 1px solid var(--gold-border);
  }
  header .container {
    display: flex; align-items: center; justify-content: space-between;
  }
  .logo {
    font-family: var(--font-display);
    font-size: 1.7rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    color: var(--white);
    text-decoration: none;
    display: flex; align-items: center; gap: 0.5rem;
  }
  .logo span { color: var(--gold); }
  nav { display: flex; align-items: center; gap: 2.5rem; }
  nav a {
    font-size: 0.78rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--light);
    text-decoration: none;
    transition: color var(--transition);
    position: relative;
  }
  nav a::after {
    content:''; position:absolute; bottom:-4px; left:0; right:0; height:1px;
    background: var(--gold); transform: scaleX(0); transform-origin: right;
    transition: transform var(--transition);
  }
  nav a:hover { color: var(--white); }
  nav a:hover::after { transform: scaleX(1); transform-origin: left; }
  .header-right { display: flex; align-items: center; gap: 1.5rem; }
  .ig-btn-header {
    color: var(--gold); text-decoration: none;
    transition: opacity var(--transition); opacity: 0.8;
  }
  .ig-btn-header:hover { opacity: 1; }
  .ig-btn-header svg { width: 18px; height: 18px; }

  /* Language Switcher */
  .lang-switcher { position: relative; }
  .lang-btn {
    background: var(--gold-light);
    border: 1px solid var(--gold-border);
    color: var(--gold);
    font-family: var(--font-body);
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.45rem 0.9rem;
    cursor: pointer;
    border-radius: 2px;
    display: flex; align-items: center; gap: 0.4rem;
    transition: all var(--transition);
  }
  .lang-btn:hover { background: rgba(201,168,76,0.2); }
  .lang-dropdown {
    position: absolute; top: calc(100% + 0.6rem); right: 0;
    background: var(--dark2); border: 1px solid var(--gold-border);
    border-radius: 4px; min-width: 160px;
    display: none; z-index: 200;
    box-shadow: 0 20px 60px rgba(0,0,0,0.6);
  }
  .lang-dropdown.open { display: block; animation: fadeIn 0.2s ease; }
  .lang-dropdown button {
    display: block; width: 100%; padding: 0.6rem 1rem;
    background: none; border: none; color: var(--light);
    font-family: var(--font-body); font-size: 0.82rem;
    text-align: left; cursor: pointer;
    transition: all 0.2s;
  }
  .lang-dropdown button:hover { background: var(--gold-light); color: var(--gold); }
  .lang-dropdown button.active { color: var(--gold); }

  /* CTA BUTTON */
  .btn-primary {
    display: inline-flex; align-items: center; gap: 0.6rem;
    background: var(--gold);
    color: var(--black);
    font-family: var(--font-body);
    font-size: 0.78rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    font-weight: 500;
    padding: 0.9rem 2rem;
    border: none; cursor: pointer;
    text-decoration: none;
    transition: all var(--transition);
    position: relative; overflow: hidden;
    border-radius: 2px;
  }
  .btn-primary::after {
    content:''; position:absolute; inset:0;
    background: var(--gold2);
    transform: translateX(-100%);
    transition: transform 0.35s ease;
  }
  .btn-primary:hover::after { transform: translateX(0); }
  .btn-primary span { position: relative; z-index: 1; }
  .btn-outline {
    display: inline-flex; align-items: center; gap: 0.6rem;
    background: transparent;
    color: var(--gold);
    border: 1px solid var(--gold-border);
    font-family: var(--font-body);
    font-size: 0.78rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    font-weight: 500;
    padding: 0.9rem 2rem;
    cursor: pointer;
    text-decoration: none;
    transition: all var(--transition);
    border-radius: 2px;
  }
  .btn-outline:hover { background: var(--gold-light); }
  .hamburger {
    display: none; background: none; border: none;
    color: var(--white); cursor: pointer; flex-direction: column; gap: 5px;
  }
  .hamburger span {
    display: block; width: 24px; height: 1.5px;
    background: var(--white); transition: all 0.3s;
  }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: flex; align-items: center;
    position: relative; overflow: hidden;
    padding: 0;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 60% 40%, rgba(201,168,76,0.06) 0%, transparent 70%),
      radial-gradient(ellipse 60% 80% at 20% 80%, rgba(201,168,76,0.04) 0%, transparent 60%),
      linear-gradient(135deg, #080808 0%, #111111 50%, #0d0d0d 100%);
  }
  /* Animated grid lines */
  .hero-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 80px 80px;
    mask-image: radial-gradient(ellipse 80% 80% at center, black 0%, transparent 100%);
    animation: gridMove 20s linear infinite;
  }
  @keyframes gridMove {
    0% { transform: translate(0,0); }
    100% { transform: translate(80px, 80px); }
  }
  /* Floating orbs */
  .orb {
    position: absolute; border-radius: 50%;
    background: radial-gradient(circle, rgba(201,168,76,0.12) 0%, transparent 70%);
    animation: orbFloat 8s ease-in-out infinite;
    pointer-events: none;
  }
  .orb1 { width: 500px; height: 500px; top: -100px; right: -100px; animation-delay: 0s; }
  .orb2 { width: 300px; height: 300px; bottom: 50px; left: -50px; animation-delay: -3s; }
  @keyframes orbFloat {
    0%,100% { transform: translate(0,0) scale(1); }
    50% { transform: translate(20px,-30px) scale(1.05); }
  }
  .hero-content {
    position: relative; z-index: 2;
    max-width: 800px;
    padding-top: 6rem;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 0.8rem;
    background: var(--gold-light);
    border: 1px solid var(--gold-border);
    padding: 0.5rem 1.2rem;
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    border-radius: 2px;
    margin-bottom: 2.5rem;
    animation: fadeUp 0.8s ease both;
  }
  .hero-badge::before {
    content:''; width: 6px; height: 6px;
    background: var(--gold); border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%,100% { opacity:1; transform:scale(1); }
    50% { opacity:0.4; transform:scale(0.8); }
  }
  .hero-content h1 {
    animation: fadeUp 0.8s ease 0.15s both;
    margin-bottom: 1.8rem;
  }
  .hero-content h1 em { font-style: italic; color: var(--gold); }
  .hero-content p {
    font-size: 1.05rem;
    max-width: 560px;
    margin-bottom: 3rem;
    animation: fadeUp 0.8s ease 0.3s both;
  }
  .hero-cta {
    display: flex; gap: 1.2rem; flex-wrap: wrap;
    animation: fadeUp 0.8s ease 0.45s both;
  }
  .hero-stats {
    display: flex; gap: 3rem; margin-top: 5rem;
    animation: fadeUp 0.8s ease 0.6s both;
    padding-top: 3rem;
    border-top: 1px solid rgba(255,255,255,0.06);
  }
  .hero-stats .stat-num {
    font-family: var(--font-display);
    font-size: 2.2rem;
    font-weight: 600;
    color: var(--white);
    display: block;
    line-height: 1;
  }
  .hero-stats .stat-label {
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--light);
    margin-top: 0.3rem;
  }
  .hero-right {
    position: absolute; right: 0; top: 0; bottom: 0;
    width: 42%; z-index: 1;
    display: flex; align-items: center; justify-content: center;
  }
  .hero-visual {
    width: 100%; height: 80%;
    position: relative;
    animation: fadeIn 1.2s ease 0.5s both;
  }
  .hero-film-strip {
    position: absolute; inset: 0;
    display: flex; flex-direction: column; gap: 8px;
    opacity: 0.15;
    overflow: hidden;
  }
  .film-row {
    display: flex; gap: 8px;
    animation: filmScroll 15s linear infinite;
  }
  .film-row:nth-child(even) { animation-direction: reverse; animation-duration: 18s; }
  @keyframes filmScroll {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }
  .film-cell {
    flex-shrink: 0; width: 80px; height: 55px;
    background: var(--dark3);
    border: 1px solid var(--mid);
    border-radius: 2px;
    display: flex; align-items: center; justify-content: center;
  }
  .film-cell::before {
    content:''; width: 20px; height: 14px;
    border: 1px solid var(--gold);
    border-radius: 2px; opacity: 0.5;
  }
  .hero-frame {
    position: absolute; inset: 20%;
    border: 1px solid var(--gold-border);
    border-radius: 4px;
    display: flex; align-items: center; justify-content: center;
  }
  .play-icon {
    width: 64px; height: 64px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: var(--gold);
    animation: playPulse 3s ease-in-out infinite;
  }
  @keyframes playPulse {
    0%,100% { box-shadow: 0 0 0 0 rgba(201,168,76,0.3); }
    50% { box-shadow: 0 0 0 20px rgba(201,168,76,0); }
  }

  /* ── ABOUT ── */
  #about { background: var(--dark); }
  .about-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 6rem; align-items: center;
  }
  .about-visual {
    position: relative;
    aspect-ratio: 4/5;
  }
  .about-card {
    background: var(--dark2);
    border: 1px solid var(--gold-border);
    border-radius: 4px;
    padding: 2.5rem;
    height: 100%;
    display: flex; flex-direction: column; justify-content: flex-end;
    position: relative; overflow: hidden;
  }
  .about-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .about-pattern {
    position: absolute; top: 2rem; right: 2rem;
    width: 120px; height: 120px;
    background-image: radial-gradient(circle, var(--gold) 1px, transparent 1px);
    background-size: 16px 16px;
    opacity: 0.15;
  }
  .about-number {
    font-family: var(--font-display);
    font-size: 8rem;
    font-weight: 300;
    color: var(--gold);
    opacity: 0.08;
    position: absolute; top: 1rem; left: 2rem;
    line-height: 1;
  }
  .about-text { position: relative; z-index: 1; }
  .about-text h3 { margin-bottom: 0.8rem; font-size: 1.4rem; }
  .about-text p { font-size: 0.88rem; }
  .about-content h2 { margin-bottom: 2rem; }
  .about-content p { margin-bottom: 1.5rem; }
  .about-pillars {
    display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 2.5rem;
  }
  .pillar {
    padding: 1.2rem;
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 4px;
    transition: border-color var(--transition);
  }
  .pillar:hover { border-color: var(--gold-border); }
  .pillar-icon { color: var(--gold); margin-bottom: 0.6rem; font-size: 1.2rem; }
  .pillar h4 { font-family: var(--font-body); font-size: 0.82rem; font-weight: 500; letter-spacing: 0.05em; margin-bottom: 0.3rem; }
  .pillar p { font-size: 0.78rem; }

  /* ── SERVICES ── */
  #services { background: var(--black); }
  .services-header { text-align: center; margin-bottom: 4rem; }
  .services-header h2 { margin-bottom: 1rem; }
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5px;
    background: var(--dark3);
    border: 1.5px solid var(--dark3);
  }
  .service-card {
    background: var(--black);
    padding: 2.5rem 2rem;
    position: relative; overflow: hidden;
    cursor: default;
    transition: background var(--transition);
  }
  .service-card::after {
    content:''; position:absolute; bottom:0; left:0; right:0; height:2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    transform: scaleX(0); transform-origin: center;
    transition: transform var(--transition);
  }
  .service-card:hover { background: var(--dark); }
  .service-card:hover::after { transform: scaleX(1); }
  .service-icon {
    width: 50px; height: 50px; margin-bottom: 1.5rem;
    border: 1px solid var(--gold-border);
    border-radius: 4px;
    display: flex; align-items: center; justify-content: center;
    color: var(--gold);
    transition: all var(--transition);
  }
  .service-card:hover .service-icon {
    background: var(--gold-light);
    border-color: var(--gold);
  }
  .service-card h3 {
    font-family: var(--font-body); font-size: 0.95rem; font-weight: 500;
    margin-bottom: 0.8rem; letter-spacing: 0.03em;
  }
  .service-card p { font-size: 0.83rem; line-height: 1.6; }
  .service-card .service-num {
    position:absolute; bottom:1.5rem; right:1.5rem;
    font-family: var(--font-display); font-size: 3rem;
    font-weight: 300; color: var(--gold); opacity: 0.06;
    line-height: 1;
  }

  /* ── PORTFOLIO ── */
  #portfolio { background: var(--dark); }
  .portfolio-header { text-align: center; margin-bottom: 4rem; }
  .portfolio-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5px;
    background: var(--dark3);
    border: 1.5px solid var(--dark3);
  }
  .portfolio-item {
    background: var(--dark2);
    aspect-ratio: 16/10;
    position: relative; overflow: hidden; cursor: pointer;
  }
  .portfolio-item:first-child { grid-column: span 2; aspect-ratio: auto; min-height: 280px; }
  .portfolio-thumb {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .portfolio-thumb-bg {
    position: absolute; inset: 0;
    transition: transform 0.6s ease;
  }
  .portfolio-item:hover .portfolio-thumb-bg { transform: scale(1.06); }
  /* Color-coded portfolio placeholders */
  .pt1 { background: linear-gradient(135deg, #1a1208 0%, #2d1f0a 100%); }
  .pt2 { background: linear-gradient(135deg, #0a1218 0%, #0d2030 100%); }
  .pt3 { background: linear-gradient(135deg, #120a1a 0%, #1e0f2e 100%); }
  .pt4 { background: linear-gradient(135deg, #0d1a0e 0%, #142818 100%); }
  .pt5 { background: linear-gradient(135deg, #1a0e0a 0%, #2e1510 100%); }
  .portfolio-pattern {
    position: absolute; inset: 0;
    opacity: 0.4;
  }
  .portfolio-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.95) 0%, transparent 60%);
    opacity: 0; transition: opacity 0.4s;
    display: flex; align-items: flex-end;
    padding: 1.5rem;
  }
  .portfolio-item:hover .portfolio-overlay { opacity: 1; }
  .portfolio-info h4 {
    font-family: var(--font-display); font-size: 1.2rem;
    margin-bottom: 0.3rem;
  }
  .portfolio-info p { font-size: 0.78rem; color: var(--light); }
  .portfolio-play {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
  }
  .p-play-btn {
    width: 50px; height: 50px;
    background: rgba(201,168,76,0.15);
    border: 1px solid var(--gold-border);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: var(--gold);
    opacity: 0; transform: scale(0.8);
    transition: all 0.35s ease;
  }
  .portfolio-item:hover .p-play-btn { opacity: 1; transform: scale(1); }
  .portfolio-tag {
    position: absolute; top: 1rem; left: 1rem;
    background: var(--gold-light); border: 1px solid var(--gold-border);
    color: var(--gold); font-size: 0.65rem; letter-spacing: 0.15em;
    text-transform: uppercase; padding: 0.3rem 0.8rem; border-radius: 2px;
  }

  /* ── LIGHTBOX ── */
  .lightbox {
    position: fixed; inset: 0; z-index: 9000;
    background: rgba(0,0,0,0.96);
    display: flex; align-items: center; justify-content: center;
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s;
    backdrop-filter: blur(10px);
  }
  .lightbox.active { opacity: 1; pointer-events: all; }
  .lightbox-content { max-width: 800px; width: 90%; position: relative; }
  .lightbox-video-wrapper {
    aspect-ratio: 16/9;
    background: var(--dark3);
    border: 1px solid var(--gold-border);
    display: flex; align-items: center; justify-content: center;
    border-radius: 4px;
    overflow: hidden;
  }
  .lightbox-video-placeholder {
    text-align: center;
    padding: 3rem;
  }
  .lightbox-video-placeholder .lv-icon { font-size: 3rem; color: var(--gold); margin-bottom: 1rem; }
  .lightbox-title {
    font-family: var(--font-display); font-size: 1.6rem;
    margin-top: 1.5rem; text-align: center;
  }
  .lightbox-close {
    position: absolute; top: -2.5rem; right: 0;
    background: none; border: none; color: var(--light);
    font-size: 1.5rem; cursor: pointer; transition: color 0.2s;
  }
  .lightbox-close:hover { color: var(--gold); }

  /* ── FORM SECTION ── */
  #contact { background: var(--black); position: relative; overflow: hidden; }
  #contact::before {
    content:''; position:absolute; top:0; left:0; right:0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold-border), transparent);
  }
  .contact-grid { display: grid; grid-template-columns: 1fr 1.6fr; gap: 5rem; align-items: start; }
  .contact-info h2 { margin-bottom: 1.5rem; }
  .contact-info p { margin-bottom: 2.5rem; }
  .contact-detail {
    display: flex; align-items: center; gap: 1rem;
    padding: 1rem 0;
    border-bottom: 1px solid rgba(255,255,255,0.06);
  }
  .contact-detail-icon {
    width: 36px; height: 36px;
    border: 1px solid var(--gold-border);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: var(--gold); flex-shrink: 0;
  }
  .contact-detail span { font-size: 0.85rem; }
  .ig-contact-link {
    display: inline-flex; align-items: center; gap: 0.8rem;
    color: var(--gold); text-decoration: none;
    margin-top: 2rem;
    font-size: 0.82rem; letter-spacing: 0.1em;
    border: 1px solid var(--gold-border);
    padding: 0.8rem 1.5rem; border-radius: 2px;
    transition: all var(--transition);
  }
  .ig-contact-link:hover { background: var(--gold-light); }

  /* FORM */
  .form-wrapper {
    background: var(--dark);
    border: 1px solid var(--gold-border);
    border-radius: 4px;
    padding: 3rem;
    position: relative;
  }
  .form-wrapper::before {
    content:''; position:absolute; top:0; left:0; right:0; height:2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; }
  .form-group { margin-bottom: 1.5rem; }
  .form-group label {
    display: block; font-size: 0.72rem; letter-spacing: 0.15em;
    text-transform: uppercase; color: var(--gold); margin-bottom: 0.6rem;
  }
  .form-group input,
  .form-group textarea,
  .form-group select {
    width: 100%; padding: 0.85rem 1rem;
    background: var(--dark2); border: 1px solid rgba(255,255,255,0.08);
    border-radius: 2px; color: var(--white);
    font-family: var(--font-body); font-size: 0.88rem;
    transition: border-color var(--transition), box-shadow var(--transition);
    appearance: none; -webkit-appearance: none;
    outline: none;
  }
  .form-group input:focus,
  .form-group textarea:focus,
  .form-group select:focus {
    border-color: var(--gold-border);
    box-shadow: 0 0 0 3px rgba(201,168,76,0.07);
  }
  .form-group textarea { resize: vertical; min-height: 100px; }
  .form-group select { cursor: pointer; }
  .form-group select option { background: var(--dark2); }
  .radio-group { display: flex; gap: 1rem; flex-wrap: wrap; }
  .radio-option {
    flex: 1; min-width: 180px;
    display: flex; align-items: center; gap: 0.6rem;
    padding: 0.7rem 1rem;
    background: var(--dark2); border: 1px solid rgba(255,255,255,0.08);
    border-radius: 2px; cursor: pointer;
    transition: all var(--transition);
  }
  .radio-option:hover { border-color: var(--gold-border); }
  .radio-option input[type="radio"] { display: none; }
  .radio-option input[type="radio"]:checked + .radio-label { color: var(--gold); }
  .radio-option:has(input:checked) {
    border-color: var(--gold);
    background: var(--gold-light);
  }
  .radio-circle {
    width: 14px; height: 14px;
    border: 1px solid var(--mid); border-radius: 50%;
    flex-shrink: 0; position: relative;
    transition: border-color 0.2s;
  }
  .radio-option:has(input:checked) .radio-circle {
    border-color: var(--gold);
  }
  .radio-option:has(input:checked) .radio-circle::after {
    content:''; position:absolute; inset:3px;
    background: var(--gold); border-radius: 50%;
  }
  .radio-label { font-size: 0.83rem; }
  .submit-btn {
    width: 100%; margin-top: 1rem;
    padding: 1.1rem;
    background: var(--gold);
    border: none; cursor: pointer;
    color: var(--black);
    font-family: var(--font-body);
    font-size: 0.8rem; font-weight: 500;
    letter-spacing: 0.2em; text-transform: uppercase;
    border-radius: 2px;
    transition: all var(--transition);
    position: relative; overflow: hidden;
    display: flex; align-items: center; justify-content: center; gap: 0.7rem;
  }
  .submit-btn::after {
    content:''; position:absolute; inset:0;
    background: var(--gold2);
    transform: translateX(-100%); transition: transform 0.35s;
  }
  .submit-btn:hover::after { transform: translateX(0); }
  .submit-btn span, .submit-btn svg { position: relative; z-index: 1; }

  /* ── FOOTER ── */
  footer {
    background: var(--dark);
    border-top: 1px solid var(--gold-border);
    padding: 4rem 0 2.5rem;
  }
  .footer-grid {
    display: grid; grid-template-columns: 2fr 1fr 1fr; gap: 4rem;
    padding-bottom: 3rem; margin-bottom: 3rem;
    border-bottom: 1px solid rgba(255,255,255,0.06);
  }
  .footer-brand .logo { font-size: 1.5rem; text-decoration: none; margin-bottom: 1rem; display: block; }
  .footer-brand p { font-size: 0.83rem; max-width: 280px; margin-top: 0.8rem; }
  .footer-ig {
    display: inline-flex; align-items: center; gap: 0.6rem;
    color: var(--gold); text-decoration: none;
    font-size: 0.78rem; letter-spacing: 0.1em;
    margin-top: 1.5rem;
    border: 1px solid var(--gold-border);
    padding: 0.5rem 1rem; border-radius: 2px;
    transition: all var(--transition);
  }
  .footer-ig:hover { background: var(--gold-light); }
  .footer-col h5 {
    font-family: var(--font-body); font-size: 0.7rem;
    letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--gold); margin-bottom: 1.5rem;
  }
  .footer-col ul { list-style: none; }
  .footer-col ul li { margin-bottom: 0.7rem; }
  .footer-col ul li a {
    font-size: 0.83rem; color: var(--light); text-decoration: none;
    transition: color 0.2s;
  }
  .footer-col ul li a:hover { color: var(--gold); }
  .footer-bottom {
    display: flex; align-items: center; justify-content: space-between;
    font-size: 0.75rem; color: rgba(176,176,176,0.5);
  }

  /* ── MOBILE STICKY CTA ── */
  .mobile-cta {
    display: none;
    position: fixed; bottom: 1.5rem; left: 1rem; right: 1rem;
    z-index: 900;
    border-radius: 4px; overflow: hidden;
  }
  .mobile-cta a {
    display: flex; align-items: center; justify-content: center; gap: 0.6rem;
    background: var(--gold);
    color: var(--black);
    font-family: var(--font-body); font-size: 0.8rem;
    font-weight: 500; letter-spacing: 0.15em; text-transform: uppercase;
    padding: 1rem; text-decoration: none;
    box-shadow: 0 8px 30px rgba(201,168,76,0.35);
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  .reveal {
    opacity: 0; transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.visible { opacity: 1; transform: none; }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  /* ── MOBILE ── */
  .mobile-menu {
    display: none; position: fixed; inset: 0;
    background: rgba(8,8,8,0.98); backdrop-filter: blur(20px);
    z-index: 999; flex-direction: column;
    align-items: center; justify-content: center; gap: 2rem;
  }
  .mobile-menu.open { display: flex; animation: fadeIn 0.3s ease; }
  .mobile-menu a {
    font-family: var(--font-display); font-size: 2.2rem; font-weight: 300;
    color: var(--white); text-decoration: none; letter-spacing: 0.05em;
    transition: color 0.2s;
  }
  .mobile-menu a:hover { color: var(--gold); }
  .mobile-menu-close {
    position: absolute; top: 1.5rem; right: 1.5rem;
    background: none; border: none; color: var(--light);
    font-size: 1.5rem; cursor: pointer;
  }

  @media (max-width: 1024px) {
    .about-grid { grid-template-columns: 1fr; gap: 3rem; }
    .about-visual { max-width: 400px; }
    .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
    .hero-right { display: none; }
    .portfolio-grid { grid-template-columns: 1fr 1fr; }
    .portfolio-item:first-child { grid-column: span 2; }
  }
  @media (max-width: 768px) {
    nav, .header-right .btn-primary { display: none; }
    .hamburger { display: flex; }
    .portfolio-grid { grid-template-columns: 1fr; }
    .portfolio-item:first-child { grid-column: span 1; }
    .form-row { grid-template-columns: 1fr; }
    .footer-grid { grid-template-columns: 1fr; gap: 2rem; }
    .footer-bottom { flex-direction: column; gap: 1rem; text-align: center; }
    .mobile-cta { display: block; }
    .hero-stats { gap: 2rem; flex-wrap: wrap; }
    section { padding: 5rem 0; }
    .form-wrapper { padding: 2rem 1.5rem; }
    .services-grid { grid-template-columns: 1fr; }
    .about-pillars { grid-template-columns: 1fr; }
  }

  /* RTL overrides */
  [dir="rtl"] .section-label { flex-direction: row-reverse; }
  [dir="rtl"] .hero-stats { flex-direction: row-reverse; }
  [dir="rtl"] .lang-dropdown { right: auto; left: 0; }
  [dir="rtl"] .lang-dropdown button { text-align: right; }
</style>
</head>
<body>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <button class="mobile-menu-close" onclick="closeMobileMenu()">✕</button>
  <a href="#about" onclick="closeMobileMenu()" data-i18n="nav_about">About</a>
  <a href="#services" onclick="closeMobileMenu()" data-i18n="nav_services">Services</a>
  <a href="#portfolio" onclick="closeMobileMenu()" data-i18n="nav_portfolio">Portfolio</a>
  <a href="#contact" onclick="closeMobileMenu()" data-i18n="nav_contact">Contact</a>
</div>

<!-- HEADER -->
<header id="mainHeader">
  <div class="container">
    <a href="#" class="logo">Frame<span>za</span></a>
    <nav>
      <a href="#about" data-i18n="nav_about">About</a>
      <a href="#services" data-i18n="nav_services">Services</a>
      <a href="#portfolio" data-i18n="nav_portfolio">Portfolio</a>
      <a href="#contact" data-i18n="nav_contact">Contact</a>
    </nav>
    <div class="header-right">
      <a href="https://www.instagram.com/frameza_1?igsh=Z2U0eGhta3I2bnNq" target="_blank" class="ig-btn-header" aria-label="Instagram">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1.5" fill="currentColor" stroke="none"/></svg>
      </a>
      <div class="lang-switcher">
        <button class="lang-btn" onclick="toggleLangDropdown()" id="langBtnLabel">
          <span id="currentLangLabel">EN</span>
          <svg width="10" height="6" viewBox="0 0 10 6" fill="none"><path d="M1 1l4 4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>
        </button>
        <div class="lang-dropdown" id="langDropdown"></div>
      </div>
      <a href="#contact" class="btn-primary"><span data-i18n="hero_cta">Start Your Project</span></a>
    </div>
    <button class="hamburger" onclick="openMobileMenu()" aria-label="Menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="container" style="position:relative;z-index:2;">
    <div class="hero-content">
      <div class="hero-badge" data-i18n="hero_badge">Premium Video Production</div>
      <h1 data-i18n="hero_h1">Professional Video Editing That Turns <em>Views</em> Into Customers</h1>
      <p data-i18n="hero_p">We create high-quality advertising videos designed to attract attention, build trust, and convert viewers into real customers.</p>
      <div class="hero-cta">
        <a href="#contact" class="btn-primary"><span data-i18n="hero_cta">Start Your Project</span></a>
        <a href="#portfolio" class="btn-outline" data-i18n="hero_cta2">See Our Work</a>
      </div>
      <div class="hero-stats">
        <div>
          <span class="stat-num">500+</span>
          <span class="stat-label" data-i18n="stat1">Videos Delivered</span>
        </div>
        <div>
          <span class="stat-num">98%</span>
          <span class="stat-label" data-i18n="stat2">Client Satisfaction</span>
        </div>
        <div>
          <span class="stat-num">50+</span>
          <span class="stat-label" data-i18n="stat3">Brand Partners</span>
        </div>
      </div>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-visual">
      <div class="hero-film-strip">
        <div class="film-row">
          <div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div>
        </div>
        <div class="film-row">
          <div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div>
        </div>
        <div class="film-row">
          <div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div>
        </div>
        <div class="film-row">
          <div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div>
        </div>
        <div class="film-row">
          <div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div><div class="film-cell"></div>
        </div>
      </div>
      <div class="hero-frame">
        <div class="play-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-visual reveal">
        <div class="about-card">
          <div class="about-number">F</div>
          <div class="about-pattern"></div>
          <div class="about-text">
            <h3 data-i18n="about_card_h">Where Creativity Meets Strategy</h3>
            <p data-i18n="about_card_p">Every frame is crafted with purpose — to capture attention and drive action.</p>
          </div>
        </div>
      </div>
      <div class="about-content">
        <div class="section-label reveal"><span class="gold-line"></span><span data-i18n="section_about">About Frameza</span></div>
        <h2 class="reveal reveal-delay-1" data-i18n="about_h2">We Are More Than Editors. We Are <em style="font-style:italic;color:var(--gold)">Storytellers.</em></h2>
        <p class="reveal reveal-delay-2" data-i18n="about_p1">Frameza is a premium video production studio specializing in high-converting advertising content for businesses, brands, online stores, and social media marketing.</p>
        <p class="reveal reveal-delay-2" data-i18n="about_p2">We understand that a great video is not just beautiful — it needs to perform. Every project is approached with deep marketing insight, refined creative execution, and an obsession with quality.</p>
        <div class="about-pillars reveal reveal-delay-3">
          <div class="pillar">
            <div class="pillar-icon">◈</div>
            <h4 data-i18n="pillar1_h">Premium Quality</h4>
            <p data-i18n="pillar1_p">Cinematic-grade editing on every project.</p>
          </div>
          <div class="pillar">
            <div class="pillar-icon">◎</div>
            <h4 data-i18n="pillar2_h">Strategic Approach</h4>
            <p data-i18n="pillar2_p">Content engineered to convert viewers.</p>
          </div>
          <div class="pillar">
            <div class="pillar-icon">◇</div>
            <h4 data-i18n="pillar3_h">Fast Delivery</h4>
            <p data-i18n="pillar3_p">Professional turnaround without delays.</p>
          </div>
          <div class="pillar">
            <div class="pillar-icon">◉</div>
            <h4 data-i18n="pillar4_h">Full Support</h4>
            <p data-i18n="pillar4_p">Script, voice over, and editing covered.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="container">
    <div class="services-header">
      <div class="section-label reveal" style="justify-content:center"><span class="gold-line"></span><span data-i18n="section_services">Our Services</span></div>
      <h2 class="reveal reveal-delay-1" data-i18n="services_h2">Everything Your Brand Needs<br>to <em style="font-style:italic;color:var(--gold)">Stand Out</em></h2>
    </div>
    <div class="services-grid reveal reveal-delay-2">
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M15 10l4.553-2.07A1 1 0 0121 8.87v6.26a1 1 0 01-1.447.9L15 14M3 8a2 2 0 012-2h10a2 2 0 012 2v8a2 2 0 01-2 2H5a2 2 0 01-2-2V8z"/></svg>
        </div>
        <h3 data-i18n="s1_h">Advertising Videos</h3>
        <p data-i18n="s1_p">High-impact ads designed to stop the scroll and drive conversions across all platforms.</p>
        <span class="service-num">01</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M7 3h10a2 2 0 012 2v14a2 2 0 01-2 2H7a2 2 0 01-2-2V5a2 2 0 012-2z"/><path d="M9 7h6M9 11h6M9 15h4"/></svg>
        </div>
        <h3 data-i18n="s2_h">Social Media Ads</h3>
        <p data-i18n="s2_p">Platform-optimized content for Facebook, TikTok, YouTube and more.</p>
        <span class="service-num">02</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><path d="M17.5 6.5h.01"/></svg>
        </div>
        <h3 data-i18n="s3_h">Instagram Reels Editing</h3>
        <p data-i18n="s3_p">Vertical-format reels with hooks, transitions, and music for maximum reach.</p>
        <span class="service-num">03</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M20 7H4a2 2 0 00-2 2v6a2 2 0 002 2h16a2 2 0 002-2V9a2 2 0 00-2-2z"/><path d="M12 7V5a2 2 0 00-4 0v2"/></svg>
        </div>
        <h3 data-i18n="s4_h">Product Advertisement Videos</h3>
        <p data-i18n="s4_p">Showcase your product with cinematic quality that elevates perceived value.</p>
        <span class="service-num">04</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
        </div>
        <h3 data-i18n="s5_h">Brand Promotion Videos</h3>
        <p data-i18n="s5_p">Compelling brand stories that build recognition and emotional connection.</p>
        <span class="service-num">05</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M3 3h18v18H3z"/><path d="M9 9h6v6H9z"/><path d="M3 9h6M15 9h6M3 15h6M15 15h6M9 3v6M9 15v6M15 3v6M15 15v6"/></svg>
        </div>
        <h3 data-i18n="s6_h">E-commerce Video Ads</h3>
        <p data-i18n="s6_p">Sales-focused videos for online stores designed to reduce hesitation and boost orders.</p>
        <span class="service-num">06</span>
      </div>
      <div class="service-card">
        <div class="service-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/></svg>
        </div>
        <h3 data-i18n="s7_h">Business Marketing Videos</h3>
        <p data-i18n="s7_p">Professional corporate content that positions your business as an industry leader.</p>
        <span class="service-num">07</span>
      </div>
    </div>
  </div>
</section>

<!-- PORTFOLIO -->
<section id="portfolio">
  <div class="container">
    <div class="portfolio-header">
      <div class="section-label reveal" style="justify-content:center"><span class="gold-line"></span><span data-i18n="section_portfolio">Our Work</span></div>
      <h2 class="reveal reveal-delay-1" data-i18n="portfolio_h2">Results That Speak<br>For <em style="font-style:italic;color:var(--gold)">Themselves</em></h2>
    </div>
    <div class="portfolio-grid reveal reveal-delay-2">
      <!-- Item 1 -->
      <div class="portfolio-item" onclick="openLightbox('Fashion Brand Campaign','Premium fashion brand launch campaign with cinematic transitions and luxury aesthetics.')">
        <div class="portfolio-thumb">
          <div class="portfolio-thumb-bg pt1">
            <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.1" viewBox="0 0 400 300"><defs><pattern id="g1" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse"><circle cx="20" cy="20" r="1" fill="#c9a84c"/></pattern></defs><rect width="400" height="300" fill="url(#g1)"/></svg>
          </div>
        </div>
        <div class="portfolio-play"><div class="p-play-btn"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div></div>
        <div class="portfolio-overlay">
          <div class="portfolio-info"><h4>Fashion Brand Campaign</h4><p data-i18n="p1_desc">Luxury Brand · Advertising Video</p></div>
        </div>
        <span class="portfolio-tag" data-i18n="tag_brand">Brand</span>
      </div>
      <!-- Item 2 -->
      <div class="portfolio-item" onclick="openLightbox('E-Commerce Product Ad','High-converting product advertisement for a leading online store, featuring dynamic cuts and call-to-action sequences.')">
        <div class="portfolio-thumb">
          <div class="portfolio-thumb-bg pt2">
            <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.15" viewBox="0 0 300 200"><defs><pattern id="g2" x="0" y="0" width="30" height="30" patternUnits="userSpaceOnUse"><path d="M0 0 L30 30 M30 0 L0 30" stroke="#c9a84c" stroke-width="0.5"/></pattern></defs><rect width="300" height="200" fill="url(#g2)"/></svg>
          </div>
        </div>
        <div class="portfolio-play"><div class="p-play-btn"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div></div>
        <div class="portfolio-overlay">
          <div class="portfolio-info"><h4>E-Commerce Product Ad</h4><p data-i18n="p2_desc">Online Store · Product Video</p></div>
        </div>
        <span class="portfolio-tag" data-i18n="tag_ecom">E-Commerce</span>
      </div>
      <!-- Item 3 -->
      <div class="portfolio-item" onclick="openLightbox('Social Media Reels Pack','A collection of 10 viral-ready reels for a growing Instagram brand with 2M+ followers.')">
        <div class="portfolio-thumb">
          <div class="portfolio-thumb-bg pt3">
            <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.12" viewBox="0 0 300 200"><defs><pattern id="g3" x="0" y="0" width="20" height="20" patternUnits="userSpaceOnUse"><rect x="9" y="9" width="2" height="2" fill="#c9a84c"/></pattern></defs><rect width="300" height="200" fill="url(#g3)"/></svg>
          </div>
        </div>
        <div class="portfolio-play"><div class="p-play-btn"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div></div>
        <div class="portfolio-overlay">
          <div class="portfolio-info"><h4>Social Media Reels Pack</h4><p data-i18n="p3_desc">Instagram · Reels Editing</p></div>
        </div>
        <span class="portfolio-tag">Social</span>
      </div>
      <!-- Item 4 -->
      <div class="portfolio-item" onclick="openLightbox('Restaurant Brand Video','Mouth-watering food brand video that drove 300% increase in online orders.')">
        <div class="portfolio-thumb">
          <div class="portfolio-thumb-bg pt4">
            <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.1" viewBox="0 0 300 200"><defs><radialGradient id="rg4" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#c9a84c" stop-opacity="0.3"/><stop offset="100%" stop-color="#c9a84c" stop-opacity="0"/></radialGradient></defs><ellipse cx="150" cy="100" rx="120" ry="80" fill="url(#rg4)"/></svg>
          </div>
        </div>
        <div class="portfolio-play"><div class="p-play-btn"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div></div>
        <div class="portfolio-overlay">
          <div class="portfolio-info"><h4>Restaurant Brand Video</h4><p data-i18n="p4_desc">F&B · Brand Promotion</p></div>
        </div>
        <span class="portfolio-tag" data-i18n="tag_brand">Brand</span>
      </div>
      <!-- Item 5 -->
      <div class="portfolio-item" onclick="openLightbox('Tech Startup Launch','Sleek, modern product launch video for a B2B SaaS company.')">
        <div class="portfolio-thumb">
          <div class="portfolio-thumb-bg pt5">
            <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.15" viewBox="0 0 300 200"><defs><pattern id="g5" x="0" y="0" width="60" height="60" patternUnits="userSpaceOnUse"><path d="M30 0 L60 30 L30 60 L0 30 Z" fill="none" stroke="#c9a84c" stroke-width="0.5"/></pattern></defs><rect width="300" height="200" fill="url(#g5)"/></svg>
          </div>
        </div>
        <div class="portfolio-play"><div class="p-play-btn"><svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div></div>
        <div class="portfolio-overlay">
          <div class="portfolio-info"><h4>Tech Startup Launch</h4><p data-i18n="p5_desc">Tech · Business Marketing</p></div>
        </div>
        <span class="portfolio-tag">Tech</span>
      </div>
    </div>
  </div>
</section>

<!-- LIGHTBOX -->
<div class="lightbox" id="lightbox" onclick="closeLightbox(event)">
  <div class="lightbox-content" onclick="event.stopPropagation()">
    <button class="lightbox-close" onclick="closeLightbox()">✕</button>
    <div class="lightbox-video-wrapper">
      <div class="lightbox-video-placeholder">
        <div class="lv-icon">▶</div>
        <h3 id="lightboxTitle" style="font-family:var(--font-display);font-size:1.4rem;margin-bottom:0.5rem;"></h3>
        <p id="lightboxDesc" style="font-size:0.85rem;margin-bottom:1.5rem;"></p>
        <a href="#contact" class="btn-primary" onclick="closeLightbox()" style="display:inline-flex"><span data-i18n="hero_cta">Start a Similar Project</span></a>
      </div>
    </div>
  </div>
</div>

<!-- CONTACT / FORM -->
<section id="contact">
  <div class="container">
    <div class="contact-grid">
      <div class="contact-info">
        <div class="section-label reveal"><span class="gold-line"></span><span data-i18n="section_contact">Start a Project</span></div>
        <h2 class="reveal reveal-delay-1" data-i18n="contact_h2">Let's Create Something <em style="font-style:italic;color:var(--gold)">Extraordinary</em></h2>
        <p class="reveal reveal-delay-2" data-i18n="contact_p">Fill in your project details and we'll connect with you on WhatsApp immediately.</p>
        <div class="contact-detail reveal reveal-delay-2">
          <div class="contact-detail-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.126 1.533 5.862L.073 23.927l6.217-1.432A11.946 11.946 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.8 9.8 0 01-5.002-1.368l-.359-.213-3.69.85.873-3.6-.234-.371A9.818 9.818 0 012.182 12C2.182 6.58 6.58 2.182 12 2.182S21.818 6.58 21.818 12 17.42 21.818 12 21.818z"/></svg>
          </div>
          <span>+212 668 667 447</span>
        </div>
        <a href="https://www.instagram.com/frameza_1?igsh=Z2U0eGhta3I2bnNq" target="_blank" class="ig-contact-link reveal reveal-delay-3">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1.5" fill="currentColor" stroke="none"/></svg>
          @frameza_1
        </a>
      </div>
      <div class="form-wrapper reveal reveal-delay-2">
        <div class="form-row">
          <div class="form-group">
            <label data-i18n="f_name">Project Name</label>
            <input type="text" id="projectName" placeholder="My Brand Campaign" />
          </div>
          <div class="form-group">
            <label data-i18n="f_num">Number of Videos</label>
            <input type="number" id="numVideos" placeholder="1" min="1" />
          </div>
        </div>
        <div class="form-group">
          <label data-i18n="f_purpose">Purpose of the Video</label>
          <input type="text" id="videoPurpose" placeholder="Product launch, brand awareness, sales..." />
        </div>
        <div class="form-group">
          <label data-i18n="f_script">Script</label>
          <div class="radio-group">
            <label class="radio-option">
              <input type="radio" name="script" value="have" id="scriptHave"/>
              <div class="radio-circle"></div>
              <span class="radio-label" data-i18n="f_script_have">I already have a script</span>
            </label>
            <label class="radio-option">
              <input type="radio" name="script" value="need" id="scriptNeed" checked/>
              <div class="radio-circle"></div>
              <span class="radio-label" data-i18n="f_script_need">I need Frameza to create it</span>
            </label>
          </div>
        </div>
        <div class="form-group">
          <label data-i18n="f_voice">Voice Over</label>
          <div class="radio-group">
            <label class="radio-option">
              <input type="radio" name="voiceover" value="have" id="voiceHave"/>
              <div class="radio-circle"></div>
              <span class="radio-label" data-i18n="f_voice_have">I already have voice over</span>
            </label>
            <label class="radio-option">
              <input type="radio" name="voiceover" value="need" id="voiceNeed" checked/>
              <div class="radio-circle"></div>
              <span class="radio-label" data-i18n="f_voice_need">I need Frameza to create it</span>
            </label>
          </div>
        </div>
        <div class="form-group">
          <label data-i18n="f_notes">Additional Details <span style="opacity:0.5;font-size:0.7rem" data-i18n="optional">(Optional)</span></label>
          <textarea id="additionalNotes" placeholder="Any specific details, references, or requirements..."></textarea>
        </div>
        <button class="submit-btn" onclick="submitToWhatsApp()">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.126 1.533 5.862L.073 23.927l6.217-1.432A11.946 11.946 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.8 9.8 0 01-5.002-1.368l-.359-.213-3.69.85.873-3.6-.234-.371A9.818 9.818 0 012.182 12C2.182 6.58 6.58 2.182 12 2.182S21.818 6.58 21.818 12 17.42 21.818 12 21.818z"/></svg>
          <span data-i18n="f_submit">Send Project on WhatsApp</span>
        </button>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#" class="logo">Frame<span>za</span></a>
        <p data-i18n="footer_about">Premium video editing studio creating high-converting advertising content for brands worldwide.</p>
        <a href="https://www.instagram.com/frameza_1?igsh=Z2U0eGhta3I2bnNq" target="_blank" class="footer-ig">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1.5" fill="currentColor" stroke="none"/></svg>
          @frameza_1
        </a>
      </div>
      <div class="footer-col">
        <h5 data-i18n="footer_nav">Navigation</h5>
        <ul>
          <li><a href="#about" data-i18n="nav_about">About</a></li>
          <li><a href="#services" data-i18n="nav_services">Services</a></li>
          <li><a href="#portfolio" data-i18n="nav_portfolio">Portfolio</a></li>
          <li><a href="#contact" data-i18n="nav_contact">Contact</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h5 data-i18n="footer_services">Services</h5>
        <ul>
          <li><a href="#contact" data-i18n="s1_h">Advertising Videos</a></li>
          <li><a href="#contact" data-i18n="s2_h">Social Media Ads</a></li>
          <li><a href="#contact" data-i18n="s3_h">Instagram Reels</a></li>
          <li><a href="#contact" data-i18n="s4_h">Product Videos</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2024 Frameza. <span data-i18n="footer_rights">All rights reserved.</span></span>
      <span data-i18n="footer_tagline">Turning Views Into Customers.</span>
    </div>
  </div>
</footer>

<!-- MOBILE STICKY CTA -->
<div class="mobile-cta">
  <a href="#contact">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.126 1.533 5.862L.073 23.927l6.217-1.432A11.946 11.946 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.8 9.8 0 01-5.002-1.368l-.359-.213-3.69.85.873-3.6-.234-.371A9.818 9.818 0 012.182 12C2.182 6.58 6.58 2.182 12 2.182S21.818 6.58 21.818 12 17.42 21.818 12 21.818z"/></svg>
    <span data-i18n="hero_cta">Start Your Project</span>
  </a>
</div>

<script>
// ── TRANSLATIONS ──
const translations = {
  en: {
    nav_about:"About", nav_services:"Services", nav_portfolio:"Portfolio", nav_contact:"Contact",
    hero_badge:"Premium Video Production",
    hero_h1:"Professional Video Editing That Turns Views Into Customers",
    hero_p:"We create high-quality advertising videos designed to attract attention, build trust, and convert viewers into real customers.",
    hero_cta:"Start Your Project", hero_cta2:"See Our Work",
    stat1:"Videos Delivered", stat2:"Client Satisfaction", stat3:"Brand Partners",
    section_about:"About Frameza", section_services:"Our Services", section_portfolio:"Our Work", section_contact:"Start a Project",
    about_card_h:"Where Creativity Meets Strategy", about_card_p:"Every frame is crafted with purpose — to capture attention and drive action.",
    about_h2:"We Are More Than Editors. We Are Storytellers.",
    about_p1:"Frameza is a premium video production studio specializing in high-converting advertising content for businesses, brands, online stores, and social media marketing.",
    about_p2:"We understand that a great video is not just beautiful — it needs to perform. Every project is approached with deep marketing insight, refined creative execution, and an obsession with quality.",
    pillar1_h:"Premium Quality", pillar1_p:"Cinematic-grade editing on every project.",
    pillar2_h:"Strategic Approach", pillar2_p:"Content engineered to convert viewers.",
    pillar3_h:"Fast Delivery", pillar3_p:"Professional turnaround without delays.",
    pillar4_h:"Full Support", pillar4_p:"Script, voice over, and editing covered.",
    services_h2:"Everything Your Brand Needs to Stand Out",
    s1_h:"Advertising Videos", s1_p:"High-impact ads designed to stop the scroll and drive conversions across all platforms.",
    s2_h:"Social Media Ads", s2_p:"Platform-optimized content for Facebook, TikTok, YouTube and more.",
    s3_h:"Instagram Reels Editing", s3_p:"Vertical-format reels with hooks, transitions, and music for maximum reach.",
    s4_h:"Product Advertisement Videos", s4_p:"Showcase your product with cinematic quality that elevates perceived value.",
    s5_h:"Brand Promotion Videos", s5_p:"Compelling brand stories that build recognition and emotional connection.",
    s6_h:"E-commerce Video Ads", s6_p:"Sales-focused videos for online stores designed to reduce hesitation and boost orders.",
    s7_h:"Business Marketing Videos", s7_p:"Professional corporate content that positions your business as an industry leader.",
    portfolio_h2:"Results That Speak For Themselves",
    p1_desc:"Luxury Brand · Advertising Video", p2_desc:"Online Store · Product Video", p3_desc:"Instagram · Reels Editing", p4_desc:"F&B · Brand Promotion", p5_desc:"Tech · Business Marketing",
    tag_brand:"Brand", tag_ecom:"E-Commerce",
    contact_h2:"Let's Create Something Extraordinary", contact_p:"Fill in your project details and we'll connect with you on WhatsApp immediately.",
    f_name:"Project Name", f_num:"Number of Videos", f_purpose:"Purpose of the Video", f_script:"Script",
    f_script_have:"I already have a script", f_script_need:"I need Frameza to create it",
    f_voice:"Voice Over", f_voice_have:"I already have voice over", f_voice_need:"I need Frameza to create it",
    f_notes:"Additional Details", optional:"(Optional)", f_submit:"Send Project on WhatsApp",
    footer_about:"Premium video editing studio creating high-converting advertising content for brands worldwide.",
    footer_nav:"Navigation", footer_services:"Services", footer_rights:"All rights reserved.", footer_tagline:"Turning Views Into Customers.",
    wa_hello:"Hello Frameza,", wa_projname:"Project Name:", wa_purpose:"Purpose of the Video:", wa_numvids:"Number of Videos:", wa_script:"Script:", wa_voice:"Voice Over:", wa_notes:"Additional Details:", wa_closing:"Please contact me about this project.",
    wa_have_script:"I already have a script", wa_need_script:"I need Frameza to create it",
    wa_have_voice:"I already have voice over", wa_need_voice:"I need Frameza to create it",
  },
  ar: {
    nav_about:"عن فريمزا", nav_services:"خدماتنا", nav_portfolio:"أعمالنا", nav_contact:"ابدأ مشروعك",
    hero_badge:"إنتاج فيديو احترافي",
    hero_h1:"تحرير فيديو احترافي يحول المشاهدين إلى عملاء",
    hero_p:"نصنع مقاطع فيديو إعلانية عالية الجودة مصممة لجذب الانتباه وبناء الثقة وتحويل المشاهدين إلى عملاء حقيقيين.",
    hero_cta:"ابدأ مشروعك", hero_cta2:"شاهد أعمالنا",
    stat1:"فيديو تم تسليمه", stat2:"رضا العملاء", stat3:"شركاء العلامات التجارية",
    section_about:"عن فريمزا", section_services:"خدماتنا", section_portfolio:"أعمالنا", section_contact:"ابدأ مشروعك",
    about_card_h:"حيث يلتقي الإبداع بالاستراتيجية", about_card_p:"كل إطار مصنوع بهدف — لاستحواذ الانتباه وتحريك الجمهور.",
    about_h2:"نحن أكثر من مجرد محررين. نحن رواة قصص.",
    about_p1:"فريمزا هي استوديو إنتاج فيديو متميز متخصص في المحتوى الإعلاني عالي التحويل للشركات والعلامات التجارية والمتاجر الإلكترونية والتسويق عبر وسائل التواصل الاجتماعي.",
    about_p2:"نحن ندرك أن الفيديو الرائع ليس جميلاً فحسب — بل يجب أن يؤدي أداءً ممتازاً. كل مشروع يُقارَب بعمق في الفهم التسويقي وتنفيذ إبداعي رفيع وهوس بالجودة.",
    pillar1_h:"جودة متميزة", pillar1_p:"تحرير بجودة سينمائية في كل مشروع.",
    pillar2_h:"نهج استراتيجي", pillar2_p:"محتوى مهندَس لتحويل المشاهدين.",
    pillar3_h:"تسليم سريع", pillar3_p:"سرعة احترافية بدون تأخير.",
    pillar4_h:"دعم كامل", pillar4_p:"السيناريو والصوت والتحرير شاملة.",
    services_h2:"كل ما تحتاجه علامتك التجارية للتميز",
    s1_h:"فيديوهات إعلانية", s1_p:"إعلانات عالية التأثير مصممة لإيقاف التمرير وزيادة التحويلات.",
    s2_h:"إعلانات وسائل التواصل", s2_p:"محتوى محسَّن للمنصات: فيسبوك، تيك توك، يوتيوب وأكثر.",
    s3_h:"تحرير ريلز إنستغرام", s3_p:"ريلز عمودي بخطافات وانتقالات وموسيقى لأقصى وصول.",
    s4_h:"فيديوهات الإعلان عن المنتجات", s4_p:"اعرض منتجك بجودة سينمائية ترفع قيمته المدركة.",
    s5_h:"فيديوهات الترويج للعلامة التجارية", s5_p:"قصص علامة تجارية مقنعة تبني التعرف والارتباط العاطفي.",
    s6_h:"إعلانات فيديو التجارة الإلكترونية", s6_p:"فيديوهات تركز على المبيعات للمتاجر الإلكترونية.",
    s7_h:"فيديوهات التسويق التجاري", s7_p:"محتوى مؤسسي احترافي يضع عملك في موضع الريادة.",
    portfolio_h2:"نتائج تتحدث عن نفسها",
    p1_desc:"علامة فاخرة · فيديو إعلاني", p2_desc:"متجر إلكتروني · فيديو منتج", p3_desc:"إنستغرام · تحرير ريلز", p4_desc:"مطاعم · ترويج العلامة", p5_desc:"تقنية · تسويق الأعمال",
    tag_brand:"علامة تجارية", tag_ecom:"تجارة إلكترونية",
    contact_h2:"لنصنع شيئاً استثنائياً معاً", contact_p:"أدخل تفاصيل مشروعك وسنتواصل معك عبر واتساب فوراً.",
    f_name:"اسم المشروع", f_num:"عدد الفيديوهات", f_purpose:"الهدف من الفيديو", f_script:"السيناريو",
    f_script_have:"لدي سيناريو جاهز", f_script_need:"أحتاج فريمزا لإنشائه",
    f_voice:"التعليق الصوتي", f_voice_have:"لدي تعليق صوتي جاهز", f_voice_need:"أحتاج فريمزا لإنشائه",
    f_notes:"تفاصيل إضافية", optional:"(اختياري)", f_submit:"إرسال المشروع عبر واتساب",
    footer_about:"استوديو تحرير فيديو متميز يصنع محتوى إعلانياً عالي التحويل للعلامات التجارية حول العالم.",
    footer_nav:"التنقل", footer_services:"الخدمات", footer_rights:"جميع الحقوق محفوظة.", footer_tagline:"نحول المشاهدات إلى عملاء.",
    wa_hello:"مرحباً فريمزا،", wa_projname:"اسم المشروع:", wa_purpose:"الهدف من الفيديو:", wa_numvids:"عدد الفيديوهات:", wa_script:"السيناريو:", wa_voice:"التعليق الصوتي:", wa_notes:"تفاصيل إضافية:", wa_closing:"يرجى التواصل معي بخصوص هذا المشروع.",
    wa_have_script:"لدي سيناريو جاهز", wa_need_script:"أحتاج فريمزا لإنشائه",
    wa_have_voice:"لدي تعليق صوتي جاهز", wa_need_voice:"أحتاج فريمزا لإنشائه",
  },
  fr: {
    nav_about:"À Propos", nav_services:"Services", nav_portfolio:"Portfolio", nav_contact:"Contact",
    hero_badge:"Production Vidéo Premium",
    hero_h1:"Montage Vidéo Professionnel Qui Transforme les Vues en Clients",
    hero_p:"Nous créons des vidéos publicitaires de haute qualité conçues pour attirer l'attention, renforcer la confiance et convertir les spectateurs en clients réels.",
    hero_cta:"Démarrer Votre Projet", hero_cta2:"Voir Notre Travail",
    stat1:"Vidéos Livrées", stat2:"Satisfaction Client", stat3:"Partenaires de Marque",
    section_about:"À Propos de Frameza", section_services:"Nos Services", section_portfolio:"Notre Travail", section_contact:"Démarrer un Projet",
    about_card_h:"Où la Créativité Rencontre la Stratégie", about_card_p:"Chaque plan est conçu avec un objectif — pour capter l'attention.",
    about_h2:"Nous Sommes Plus Que des Monteurs. Nous Sommes des Conteurs.",
    about_p1:"Frameza est un studio de production vidéo premium spécialisé dans le contenu publicitaire à haute conversion.",
    about_p2:"Nous comprenons qu'une excellente vidéo ne doit pas seulement être belle — elle doit performer.",
    pillar1_h:"Qualité Premium", pillar1_p:"Montage cinématographique sur chaque projet.",
    pillar2_h:"Approche Stratégique", pillar2_p:"Contenu conçu pour convertir.",
    pillar3_h:"Livraison Rapide", pillar3_p:"Délais professionnels respectés.",
    pillar4_h:"Support Complet", pillar4_p:"Script, voix off et montage inclus.",
    services_h2:"Tout Ce Dont Votre Marque a Besoin pour Se Démarquer",
    s1_h:"Vidéos Publicitaires", s1_p:"Publicités à fort impact conçues pour augmenter les conversions.",
    s2_h:"Publicités sur les Réseaux Sociaux", s2_p:"Contenu optimisé pour Facebook, TikTok, YouTube et plus.",
    s3_h:"Montage Reels Instagram", s3_p:"Reels verticaux avec accroches et transitions.",
    s4_h:"Vidéos Produit", s4_p:"Présentez votre produit avec une qualité cinématographique.",
    s5_h:"Vidéos de Promotion de Marque", s5_p:"Histoires de marque qui renforcent la reconnaissance.",
    s6_h:"Publicités Vidéo E-commerce", s6_p:"Vidéos axées sur les ventes pour boutiques en ligne.",
    s7_h:"Vidéos Marketing Entreprise", s7_p:"Contenu corporate professionnel pour votre entreprise.",
    portfolio_h2:"Des Résultats Qui Parlent d'Eux-Mêmes",
    p1_desc:"Marque de Luxe · Vidéo Pub", p2_desc:"Boutique en Ligne · Vidéo Produit", p3_desc:"Instagram · Reels", p4_desc:"Restauration · Promotion", p5_desc:"Tech · Marketing",
    tag_brand:"Marque", tag_ecom:"E-Commerce",
    contact_h2:"Créons Quelque Chose d'Extraordinaire", contact_p:"Remplissez les détails de votre projet et nous vous contacterons sur WhatsApp.",
    f_name:"Nom du Projet", f_num:"Nombre de Vidéos", f_purpose:"Objectif de la Vidéo", f_script:"Script",
    f_script_have:"J'ai déjà un script", f_script_need:"J'ai besoin que Frameza le crée",
    f_voice:"Voix Off", f_voice_have:"J'ai déjà une voix off", f_voice_need:"J'ai besoin que Frameza la crée",
    f_notes:"Détails Supplémentaires", optional:"(Optionnel)", f_submit:"Envoyer le Projet sur WhatsApp",
    footer_about:"Studio de montage vidéo premium créant du contenu pour des marques mondiales.",
    footer_nav:"Navigation", footer_services:"Services", footer_rights:"Tous droits réservés.", footer_tagline:"Transformer les Vues en Clients.",
    wa_hello:"Bonjour Frameza,", wa_projname:"Nom du Projet :", wa_purpose:"Objectif de la Vidéo :", wa_numvids:"Nombre de Vidéos :", wa_script:"Script :", wa_voice:"Voix Off :", wa_notes:"Détails Supplémentaires :", wa_closing:"Veuillez me contacter concernant ce projet.",
    wa_have_script:"J'ai déjà un script", wa_need_script:"J'ai besoin que Frameza le crée",
    wa_have_voice:"J'ai déjà une voix off", wa_need_voice:"J'ai besoin que Frameza la crée",
  },
  es: { nav_about:"Acerca de", nav_services:"Servicios", nav_portfolio:"Portafolio", nav_contact:"Contacto", hero_badge:"Producción de Video Premium", hero_h1:"Edición de Video Profesional que Convierte Vistas en Clientes", hero_p:"Creamos videos publicitarios de alta calidad diseñados para atraer la atención, generar confianza y convertir espectadores en clientes reales.", hero_cta:"Iniciar Tu Proyecto", hero_cta2:"Ver Nuestro Trabajo", stat1:"Videos Entregados", stat2:"Satisfacción del Cliente", stat3:"Socios de Marca", section_about:"Acerca de Frameza", section_services:"Nuestros Servicios", section_portfolio:"Nuestro Trabajo", section_contact:"Iniciar un Proyecto", about_card_h:"Donde la Creatividad Encuentra la Estrategia", about_card_p:"Cada fotograma está diseñado con propósito.", about_h2:"Somos Más que Editores. Somos Narradores.", about_p1:"Frameza es un estudio de producción de video premium.", about_p2:"Entendemos que un gran video debe rendir resultados.", pillar1_h:"Calidad Premium", pillar1_p:"Edición cinematográfica en cada proyecto.", pillar2_h:"Enfoque Estratégico", pillar2_p:"Contenido diseñado para convertir.", pillar3_h:"Entrega Rápida", pillar3_p:"Plazos profesionales cumplidos.", pillar4_h:"Soporte Completo", pillar4_p:"Guión, voz en off y edición incluidos.", services_h2:"Todo lo que tu Marca Necesita para Destacar", s1_h:"Videos Publicitarios", s1_p:"Anuncios de alto impacto.", s2_h:"Anuncios en Redes Sociales", s2_p:"Contenido optimizado para plataformas.", s3_h:"Edición de Reels de Instagram", s3_p:"Reels verticales con ganchos y transiciones.", s4_h:"Videos de Producto", s4_p:"Muestra tu producto con calidad cinematográfica.", s5_h:"Videos de Promoción de Marca", s5_p:"Historias de marca convincentes.", s6_h:"Anuncios de Video E-commerce", s6_p:"Videos para tiendas online.", s7_h:"Videos de Marketing Empresarial", s7_p:"Contenido corporativo profesional.", portfolio_h2:"Resultados que Hablan por Sí Mismos", p1_desc:"Marca de Lujo · Video Pub", p2_desc:"Tienda Online · Video Producto", p3_desc:"Instagram · Reels", p4_desc:"Restauración · Promoción", p5_desc:"Tech · Marketing", tag_brand:"Marca", tag_ecom:"E-Commerce", contact_h2:"Creemos Algo Extraordinario", contact_p:"Rellena los detalles de tu proyecto y te contactaremos en WhatsApp.", f_name:"Nombre del Proyecto", f_num:"Número de Videos", f_purpose:"Propósito del Video", f_script:"Guión", f_script_have:"Ya tengo un guión", f_script_need:"Necesito que Frameza lo cree", f_voice:"Voz en Off", f_voice_have:"Ya tengo voz en off", f_voice_need:"Necesito que Frameza la cree", f_notes:"Detalles Adicionales", optional:"(Opcional)", f_submit:"Enviar Proyecto por WhatsApp", footer_about:"Estudio de edición de video premium.", footer_nav:"Navegación", footer_services:"Servicios", footer_rights:"Todos los derechos reservados.", footer_tagline:"Convirtiendo Vistas en Clientes.", wa_hello:"Hola Frameza,", wa_projname:"Nombre del Proyecto:", wa_purpose:"Propósito del Video:", wa_numvids:"Número de Videos:", wa_script:"Guión:", wa_voice:"Voz en Off:", wa_notes:"Detalles Adicionales:", wa_closing:"Por favor contáctame sobre este proyecto.", wa_have_script:"Ya tengo un guión", wa_need_script:"Necesito que Frameza lo cree", wa_have_voice:"Ya tengo voz en off", wa_need_voice:"Necesito que Frameza la cree" },
  de: { nav_about:"Über uns", nav_services:"Leistungen", nav_portfolio:"Portfolio", nav_contact:"Kontakt", hero_badge:"Premium Videoproduktion", hero_h1:"Professioneller Videoschnitt der Aufrufe in Kunden verwandelt", hero_p:"Wir erstellen hochwertige Werbevideos die Aufmerksamkeit erregen, Vertrauen aufbauen und Zuschauer in Kunden verwandeln.", hero_cta:"Projekt starten", hero_cta2:"Unsere Arbeiten", stat1:"Gelieferte Videos", stat2:"Kundenzufriedenheit", stat3:"Markenpartner", section_about:"Über Frameza", section_services:"Unsere Leistungen", section_portfolio:"Unsere Arbeiten", section_contact:"Projekt starten", about_card_h:"Wo Kreativität auf Strategie trifft", about_card_p:"Jedes Bild ist zweckorientiert gestaltet.", about_h2:"Wir Sind Mehr als Editoren. Wir Sind Geschichtenerzähler.", about_p1:"Frameza ist ein Premium-Videoproduktionsstudio.", about_p2:"Wir verstehen, dass ein großartiges Video nicht nur schön sein muss.", pillar1_h:"Premium Qualität", pillar1_p:"Cinematischer Schnitt bei jedem Projekt.", pillar2_h:"Strategischer Ansatz", pillar2_p:"Inhalte die konvertieren.", pillar3_h:"Schnelle Lieferung", pillar3_p:"Professionelle Fristen.", pillar4_h:"Volle Unterstützung", pillar4_p:"Skript, Voiceover und Schnitt inklusive.", services_h2:"Alles was Ihre Marke braucht", s1_h:"Werbevideos", s1_p:"Wirkungsstarke Anzeigen.", s2_h:"Social Media Anzeigen", s2_p:"Plattformoptimierte Inhalte.", s3_h:"Instagram Reels Schnitt", s3_p:"Vertikale Reels.", s4_h:"Produktwerbevideos", s4_p:"Cineastische Produktpräsentation.", s5_h:"Markenpromotion Videos", s5_p:"Überzeugende Markengeschichten.", s6_h:"E-Commerce Video Anzeigen", s6_p:"Verkaufsorientierte Videos.", s7_h:"Unternehmensmarketing Videos", s7_p:"Professioneller Corporate Content.", portfolio_h2:"Ergebnisse die für sich sprechen", p1_desc:"Luxusmarke · Werbevideo", p2_desc:"Online Shop · Produktvideo", p3_desc:"Instagram · Reels", p4_desc:"Gastronomie · Promotion", p5_desc:"Tech · Marketing", tag_brand:"Marke", tag_ecom:"E-Commerce", contact_h2:"Lassen Sie uns etwas Außergewöhnliches schaffen", contact_p:"Füllen Sie Ihre Projektdetails aus.", f_name:"Projektname", f_num:"Anzahl Videos", f_purpose:"Zweck des Videos", f_script:"Skript", f_script_have:"Ich habe bereits ein Skript", f_script_need:"Ich brauche ein Skript von Frameza", f_voice:"Voiceover", f_voice_have:"Ich habe bereits ein Voiceover", f_voice_need:"Ich brauche ein Voiceover von Frameza", f_notes:"Zusätzliche Details", optional:"(Optional)", f_submit:"Projekt per WhatsApp senden", footer_about:"Premium Videoschnittpräsenz weltweit.", footer_nav:"Navigation", footer_services:"Leistungen", footer_rights:"Alle Rechte vorbehalten.", footer_tagline:"Aufrufe in Kunden verwandeln.", wa_hello:"Hallo Frameza,", wa_projname:"Projektname:", wa_purpose:"Zweck des Videos:", wa_numvids:"Anzahl Videos:", wa_script:"Skript:", wa_voice:"Voiceover:", wa_notes:"Zusätzliche Details:", wa_closing:"Bitte kontaktieren Sie mich zu diesem Projekt.", wa_have_script:"Ich habe bereits ein Skript", wa_need_script:"Ich brauche ein Skript", wa_have_voice:"Ich habe bereits ein Voiceover", wa_need_voice:"Ich brauche ein Voiceover" },
  it: { nav_about:"Chi Siamo", nav_services:"Servizi", nav_portfolio:"Portfolio", nav_contact:"Contatto", hero_badge:"Produzione Video Premium", hero_h1:"Montaggio Video Professionale che Trasforma le Visualizzazioni in Clienti", hero_p:"Creiamo video pubblicitari di alta qualità progettati per attirare l'attenzione e convertire i visitatori.", hero_cta:"Inizia il Tuo Progetto", hero_cta2:"Vedi i Nostri Lavori", stat1:"Video Consegnati", stat2:"Soddisfazione Clienti", stat3:"Partner di Brand", section_about:"Chi è Frameza", section_services:"I Nostri Servizi", section_portfolio:"I Nostri Lavori", section_contact:"Inizia un Progetto", about_card_h:"Dove la Creatività Incontra la Strategia", about_card_p:"Ogni fotogramma è realizzato con uno scopo.", about_h2:"Siamo Più che Editor. Siamo Narratori.", about_p1:"Frameza è uno studio di produzione video premium.", about_p2:"Capiamo che un ottimo video deve performare.", pillar1_h:"Qualità Premium", pillar1_p:"Montaggio cinematografico.", pillar2_h:"Approccio Strategico", pillar2_p:"Contenuto per convertire.", pillar3_h:"Consegna Rapida", pillar3_p:"Tempi professionali.", pillar4_h:"Supporto Completo", pillar4_p:"Script, voce e montaggio inclusi.", services_h2:"Tutto ciò di cui il Tuo Brand ha Bisogno", s1_h:"Video Pubblicitari", s1_p:"Annunci ad alto impatto.", s2_h:"Annunci Social Media", s2_p:"Contenuto ottimizzato.", s3_h:"Montaggio Reels Instagram", s3_p:"Reels verticali.", s4_h:"Video Prodotto", s4_p:"Presenta il prodotto.", s5_h:"Video Promozione Brand", s5_p:"Storie di brand convincenti.", s6_h:"Annunci E-commerce", s6_p:"Video per negozi online.", s7_h:"Video Marketing Aziendale", s7_p:"Contenuto corporate.", portfolio_h2:"Risultati che Parlano da Soli", p1_desc:"Brand Lusso · Video Pub", p2_desc:"Negozio Online · Video Prodotto", p3_desc:"Instagram · Reels", p4_desc:"Ristorazione · Promozione", p5_desc:"Tech · Marketing", tag_brand:"Brand", tag_ecom:"E-Commerce", contact_h2:"Creiamo Qualcosa di Straordinario", contact_p:"Inserisci i dettagli del progetto.", f_name:"Nome Progetto", f_num:"Numero di Video", f_purpose:"Scopo del Video", f_script:"Script", f_script_have:"Ho già uno script", f_script_need:"Ho bisogno che Frameza lo crei", f_voice:"Voce Fuori Campo", f_voice_have:"Ho già una voce fuori campo", f_voice_need:"Ho bisogno che Frameza la crei", f_notes:"Dettagli Aggiuntivi", optional:"(Opzionale)", f_submit:"Invia Progetto su WhatsApp", footer_about:"Studio di montaggio video premium.", footer_nav:"Navigazione", footer_services:"Servizi", footer_rights:"Tutti i diritti riservati.", footer_tagline:"Trasformare le Visualizzazioni in Clienti.", wa_hello:"Ciao Frameza,", wa_projname:"Nome Progetto:", wa_purpose:"Scopo del Video:", wa_numvids:"Numero di Video:", wa_script:"Script:", wa_voice:"Voce Fuori Campo:", wa_notes:"Dettagli Aggiuntivi:", wa_closing:"Ti prego di contattarmi per questo progetto.", wa_have_script:"Ho già uno script", wa_need_script:"Ho bisogno dello script", wa_have_voice:"Ho già una voce fuori campo", wa_need_voice:"Ho bisogno della voce" },
  pt: { nav_about:"Sobre", nav_services:"Serviços", nav_portfolio:"Portfólio", nav_contact:"Contato", hero_badge:"Produção de Vídeo Premium", hero_h1:"Edição de Vídeo Profissional que Transforma Visualizações em Clientes", hero_p:"Criamos vídeos publicitários de alta qualidade projetados para atrair atenção e converter visitantes.", hero_cta:"Iniciar Projeto", hero_cta2:"Ver Nosso Trabalho", stat1:"Vídeos Entregues", stat2:"Satisfação do Cliente", stat3:"Parceiros de Marca", section_about:"Sobre a Frameza", section_services:"Nossos Serviços", section_portfolio:"Nosso Trabalho", section_contact:"Iniciar Projeto", about_card_h:"Onde Criatividade Encontra Estratégia", about_card_p:"Cada quadro é criado com propósito.", about_h2:"Somos Mais que Editores. Somos Contadores de Histórias.", about_p1:"Frameza é um estúdio de produção de vídeo premium.", about_p2:"Entendemos que um ótimo vídeo precisa performar.", pillar1_h:"Qualidade Premium", pillar1_p:"Edição cinematográfica.", pillar2_h:"Abordagem Estratégica", pillar2_p:"Conteúdo para converter.", pillar3_h:"Entrega Rápida", pillar3_p:"Prazos profissionais.", pillar4_h:"Suporte Completo", pillar4_p:"Script, voz e edição incluídos.", services_h2:"Tudo que sua Marca Precisa para se Destacar", s1_h:"Vídeos Publicitários", s1_p:"Anúncios de alto impacto.", s2_h:"Anúncios em Redes Sociais", s2_p:"Conteúdo otimizado.", s3_h:"Edição de Reels Instagram", s3_p:"Reels verticais.", s4_h:"Vídeos de Produto", s4_p:"Apresente seu produto.", s5_h:"Vídeos de Promoção de Marca", s5_p:"Histórias de marca.", s6_h:"Anúncios E-commerce", s6_p:"Vídeos para lojas online.", s7_h:"Vídeos de Marketing Empresarial", s7_p:"Conteúdo corporativo.", portfolio_h2:"Resultados que Falam por Si", p1_desc:"Marca de Luxo · Vídeo", p2_desc:"Loja Online · Produto", p3_desc:"Instagram · Reels", p4_desc:"Gastronomia · Promoção", p5_desc:"Tech · Marketing", tag_brand:"Marca", tag_ecom:"E-Commerce", contact_h2:"Vamos Criar Algo Extraordinário", contact_p:"Preencha os detalhes do projeto.", f_name:"Nome do Projeto", f_num:"Número de Vídeos", f_purpose:"Objetivo do Vídeo", f_script:"Roteiro", f_script_have:"Já tenho um roteiro", f_script_need:"Preciso que a Frameza crie", f_voice:"Voz Off", f_voice_have:"Já tenho voz off", f_voice_need:"Preciso que a Frameza crie", f_notes:"Detalhes Adicionais", optional:"(Opcional)", f_submit:"Enviar Projeto no WhatsApp", footer_about:"Estúdio de edição de vídeo premium.", footer_nav:"Navegação", footer_services:"Serviços", footer_rights:"Todos os direitos reservados.", footer_tagline:"Transformando Visualizações em Clientes.", wa_hello:"Olá Frameza,", wa_projname:"Nome do Projeto:", wa_purpose:"Objetivo do Vídeo:", wa_numvids:"Número de Vídeos:", wa_script:"Roteiro:", wa_voice:"Voz Off:", wa_notes:"Detalhes Adicionais:", wa_closing:"Por favor entre em contato sobre este projeto.", wa_have_script:"Já tenho roteiro", wa_need_script:"Preciso de roteiro", wa_have_voice:"Já tenho voz off", wa_need_voice:"Preciso de voz off" },
  tr: { nav_about:"Hakkımızda", nav_services:"Hizmetler", nav_portfolio:"Portföy", nav_contact:"İletişim", hero_badge:"Premium Video Prodüksiyon", hero_h1:"Görüntülemeleri Müşterilere Dönüştüren Profesyonel Video Düzenleme", hero_p:"İlgi çekmek, güven oluşturmak ve izleyicileri gerçek müşterilere dönüştürmek için tasarlanmış yüksek kaliteli reklam videoları oluşturuyoruz.", hero_cta:"Projenizi Başlatın", hero_cta2:"Çalışmalarımızı Görün", stat1:"Teslim Edilen Video", stat2:"Müşteri Memnuniyeti", stat3:"Marka Ortakları", section_about:"Frameza Hakkında", section_services:"Hizmetlerimiz", section_portfolio:"Çalışmalarımız", section_contact:"Proje Başlat", about_card_h:"Yaratıcılığın Stratejiyle Buluştuğu Yer", about_card_p:"Her kare bir amaçla tasarlanmıştır.", about_h2:"Sadece Editör Değiliz. Hikaye Anlatıcılarıyız.", about_p1:"Frameza premium bir video prodüksiyon stüdyosudur.", about_p2:"Harika bir videonun performans göstermesi gerektiğini anlıyoruz.", pillar1_h:"Premium Kalite", pillar1_p:"Her projede sinematik düzenleme.", pillar2_h:"Stratejik Yaklaşım", pillar2_p:"Dönüştürmek için içerik.", pillar3_h:"Hızlı Teslimat", pillar3_p:"Profesyonel süreler.", pillar4_h:"Tam Destek", pillar4_p:"Senaryo, seslendirme ve düzenleme dahil.", services_h2:"Markanızın Öne Çıkması İçin Her Şey", s1_h:"Reklam Videoları", s1_p:"Yüksek etkili reklamlar.", s2_h:"Sosyal Medya Reklamları", s2_p:"Platform optimize içerik.", s3_h:"Instagram Reels Düzenleme", s3_p:"Dikey reels.", s4_h:"Ürün Reklam Videoları", s4_p:"Ürününüzü sinematik kaliteyle sergileyin.", s5_h:"Marka Tanıtım Videoları", s5_p:"İkna edici marka hikayeleri.", s6_h:"E-ticaret Video Reklamları", s6_p:"Online mağazalar için videolar.", s7_h:"İş Pazarlama Videoları", s7_p:"Profesyonel kurumsal içerik.", portfolio_h2:"Kendisi Konuşan Sonuçlar", p1_desc:"Lüks Marka · Reklam", p2_desc:"Online Mağaza · Ürün", p3_desc:"Instagram · Reels", p4_desc:"Yeme-içme · Tanıtım", p5_desc:"Teknoloji · Pazarlama", tag_brand:"Marka", tag_ecom:"E-Ticaret", contact_h2:"Olağanüstü Bir Şey Yaratalım", contact_p:"Proje detaylarınızı doldurun.", f_name:"Proje Adı", f_num:"Video Sayısı", f_purpose:"Videonun Amacı", f_script:"Senaryo", f_script_have:"Zaten bir senaryom var", f_script_need:"Frameza'nın oluşturmasına ihtiyacım var", f_voice:"Seslendirme", f_voice_have:"Zaten bir seslendirmem var", f_voice_need:"Frameza'nın oluşturmasına ihtiyacım var", f_notes:"Ek Detaylar", optional:"(İsteğe bağlı)", f_submit:"Projeyi WhatsApp'ta Gönder", footer_about:"Küresel markalar için premium video düzenleme stüdyosu.", footer_nav:"Navigasyon", footer_services:"Hizmetler", footer_rights:"Tüm hakları saklıdır.", footer_tagline:"Görüntülemeleri Müşterilere Dönüştürmek.", wa_hello:"Merhaba Frameza,", wa_projname:"Proje Adı:", wa_purpose:"Videonun Amacı:", wa_numvids:"Video Sayısı:", wa_script:"Senaryo:", wa_voice:"Seslendirme:", wa_notes:"Ek Detaylar:", wa_closing:"Bu proje hakkında benimle iletişime geçin.", wa_have_script:"Senaryom var", wa_need_script:"Senaryo gerekiyor", wa_have_voice:"Seslendirmem var", wa_need_voice:"Seslendirme gerekiyor" },
  nl: { nav_about:"Over ons", nav_services:"Diensten", nav_portfolio:"Portfolio", nav_contact:"Contact", hero_badge:"Premium Videoproductie", hero_h1:"Professionele Videobewerking die Weergaven Omzet in Klanten", hero_p:"Wij maken hoogwaardige advertentievideo's om aandacht te trekken en bezoekers te converteren.", hero_cta:"Project Starten", hero_cta2:"Ons Werk Bekijken", stat1:"Geleverde Video's", stat2:"Klanttevredenheid", stat3:"Merkpartners", section_about:"Over Frameza", section_services:"Onze Diensten", section_portfolio:"Ons Werk", section_contact:"Project Starten", about_card_h:"Waar Creativiteit Strategie Ontmoet", about_card_p:"Elk frame is met doel gemaakt.", about_h2:"We Zijn Meer dan Editors. We Zijn Verhalenvertellers.", about_p1:"Frameza is een premium videoproductiestudio.", about_p2:"We begrijpen dat een geweldige video moet presteren.", pillar1_h:"Premium Kwaliteit", pillar1_p:"Cinematische bewerking.", pillar2_h:"Strategische Aanpak", pillar2_p:"Content om te converteren.", pillar3_h:"Snelle Levering", pillar3_p:"Professionele deadlines.", pillar4_h:"Volledige Ondersteuning", pillar4_p:"Script, voiceover en bewerking inbegrepen.", services_h2:"Alles wat uw Merk Nodig Heeft", s1_h:"Advertentievideo's", s1_p:"High-impact advertenties.", s2_h:"Social Media Advertenties", s2_p:"Platform-geoptimaliseerde content.", s3_h:"Instagram Reels Bewerking", s3_p:"Verticale reels.", s4_h:"Productvideo's", s4_p:"Presenteer uw product.", s5_h:"Merkpromotievideo's", s5_p:"Merkverhalen.", s6_h:"E-commerce Video's", s6_p:"Video's voor webshops.", s7_h:"Bedrijfsmarketingvideo's", s7_p:"Professionele corporate content.", portfolio_h2:"Resultaten die voor Zichzelf Spreken", p1_desc:"Luxemerk · Video", p2_desc:"Webshop · Product", p3_desc:"Instagram · Reels", p4_desc:"Horeca · Promotie", p5_desc:"Tech · Marketing", tag_brand:"Merk", tag_ecom:"E-Commerce", contact_h2:"Laten We Iets Buitengewoons Maken", contact_p:"Vul uw projectdetails in.", f_name:"Projectnaam", f_num:"Aantal Video's", f_purpose:"Doel van de Video", f_script:"Script", f_script_have:"Ik heb al een script", f_script_need:"Ik heb Frameza nodig om het te maken", f_voice:"Voice-over", f_voice_have:"Ik heb al een voice-over", f_voice_need:"Ik heb Frameza nodig", f_notes:"Extra Details", optional:"(Optioneel)", f_submit:"Project via WhatsApp Sturen", footer_about:"Premium videobewerking wereldwijd.", footer_nav:"Navigatie", footer_services:"Diensten", footer_rights:"Alle rechten voorbehouden.", footer_tagline:"Weergaven Omzetten in Klanten.", wa_hello:"Hallo Frameza,", wa_projname:"Projectnaam:", wa_purpose:"Doel van de Video:", wa_numvids:"Aantal Video's:", wa_script:"Script:", wa_voice:"Voice-over:", wa_notes:"Extra Details:", wa_closing:"Neem contact met mij op over dit project.", wa_have_script:"Ik heb al een script", wa_need_script:"Script nodig", wa_have_voice:"Voice-over aanwezig", wa_need_voice:"Voice-over nodig" },
  ru: { nav_about:"О нас", nav_services:"Услуги", nav_portfolio:"Портфолио", nav_contact:"Контакт", hero_badge:"Премиум Видеопроизводство", hero_h1:"Профессиональный Монтаж Видео Превращает Просмотры в Клиентов", hero_p:"Мы создаём высококачественные рекламные видео для привлечения внимания и конверсии.", hero_cta:"Начать Проект", hero_cta2:"Наши Работы", stat1:"Доставленных Видео", stat2:"Удовлетворённость Клиентов", stat3:"Партнёров Бренда", section_about:"О Frameza", section_services:"Наши Услуги", section_portfolio:"Наши Работы", section_contact:"Начать Проект", about_card_h:"Там, Где Творчество Встречает Стратегию", about_card_p:"Каждый кадр создан с целью.", about_h2:"Мы Больше чем Редакторы. Мы Рассказчики.", about_p1:"Frameza — премиум студия видеопроизводства.", about_p2:"Мы понимаем что отличное видео должно работать.", pillar1_h:"Премиум Качество", pillar1_p:"Кинематографический монтаж.", pillar2_h:"Стратегический Подход", pillar2_p:"Контент для конверсии.", pillar3_h:"Быстрая Доставка", pillar3_p:"Профессиональные сроки.", pillar4_h:"Полная Поддержка", pillar4_p:"Сценарий, озвучка и монтаж.", services_h2:"Всё что Нужно Вашему Бренду", s1_h:"Рекламные Видео", s1_p:"Высокоэффективная реклама.", s2_h:"Реклама в Соцсетях", s2_p:"Оптимизированный контент.", s3_h:"Монтаж Reels Instagram", s3_p:"Вертикальные рилсы.", s4_h:"Видео о Продукте", s4_p:"Презентация продукта.", s5_h:"Видео Продвижения Бренда", s5_p:"Истории бренда.", s6_h:"Видеореклама E-commerce", s6_p:"Видео для интернет-магазинов.", s7_h:"Маркетинговые Видео", s7_p:"Корпоративный контент.", portfolio_h2:"Результаты Говорят Сами за Себя", p1_desc:"Люкс Бренд · Реклама", p2_desc:"Интернет Магазин · Продукт", p3_desc:"Instagram · Reels", p4_desc:"Ресторан · Промо", p5_desc:"Технологии · Маркетинг", tag_brand:"Бренд", tag_ecom:"E-Commerce", contact_h2:"Создадим Что-то Выдающееся", contact_p:"Заполните детали проекта.", f_name:"Название Проекта", f_num:"Количество Видео", f_purpose:"Цель Видео", f_script:"Сценарий", f_script_have:"У меня уже есть сценарий", f_script_need:"Нужен сценарий от Frameza", f_voice:"Озвучка", f_voice_have:"У меня уже есть озвучка", f_voice_need:"Нужна озвучка от Frameza", f_notes:"Дополнительные Детали", optional:"(Необязательно)", f_submit:"Отправить Проект в WhatsApp", footer_about:"Премиум студия видеомонтажа по всему миру.", footer_nav:"Навигация", footer_services:"Услуги", footer_rights:"Все права защищены.", footer_tagline:"Превращаем Просмотры в Клиентов.", wa_hello:"Привет Frameza,", wa_projname:"Название проекта:", wa_purpose:"Цель видео:", wa_numvids:"Количество видео:", wa_script:"Сценарий:", wa_voice:"Озвучка:", wa_notes:"Дополнительные детали:", wa_closing:"Пожалуйста, свяжитесь со мной по этому проекту.", wa_have_script:"Сценарий готов", wa_need_script:"Нужен сценарий", wa_have_voice:"Озвучка готова", wa_need_voice:"Нужна озвучка" },
  zh: { nav_about:"关于我们", nav_services:"服务", nav_portfolio:"作品集", nav_contact:"联系我们", hero_badge:"高端视频制作", hero_h1:"专业视频剪辑将浏览量转化为客户", hero_p:"我们制作高质量的广告视频，旨在吸引注意力、建立信任并将观众转化为真实客户。", hero_cta:"开始您的项目", hero_cta2:"查看我们的作品", stat1:"已交付视频", stat2:"客户满意度", stat3:"品牌合作伙伴", section_about:"关于Frameza", section_services:"我们的服务", section_portfolio:"我们的作品", section_contact:"开始项目", about_card_h:"创意与策略的交汇点", about_card_p:"每一帧都有其目的。", about_h2:"我们不仅仅是剪辑师，我们是讲故事的人。", about_p1:"Frameza是一家高端视频制作工作室。", about_p2:"我们深知优质视频不仅要美观，更要有效。", pillar1_h:"高端品质", pillar1_p:"每个项目电影级剪辑。", pillar2_h:"战略方法", pillar2_p:"专为转化设计的内容。", pillar3_h:"快速交付", pillar3_p:"专业的交付时间。", pillar4_h:"全面支持", pillar4_p:"脚本、配音和剪辑全覆盖。", services_h2:"您的品牌脱颖而出所需的一切", s1_h:"广告视频", s1_p:"高冲击力广告。", s2_h:"社交媒体广告", s2_p:"平台优化内容。", s3_h:"Instagram Reels剪辑", s3_p:"竖版Reels。", s4_h:"产品广告视频", s4_p:"展示您的产品。", s5_h:"品牌推广视频", s5_p:"品牌故事。", s6_h:"电商视频广告", s6_p:"网店视频。", s7_h:"商业营销视频", s7_p:"企业内容。", portfolio_h2:"成果不言而喻", p1_desc:"奢侈品牌 · 广告", p2_desc:"网店 · 产品", p3_desc:"Instagram · Reels", p4_desc:"餐饮 · 推广", p5_desc:"科技 · 营销", tag_brand:"品牌", tag_ecom:"电商", contact_h2:"让我们共创非凡", contact_p:"填写项目详情，我们将立即通过WhatsApp联系您。", f_name:"项目名称", f_num:"视频数量", f_purpose:"视频目的", f_script:"脚本", f_script_have:"我已有脚本", f_script_need:"需要Frameza创作", f_voice:"配音", f_voice_have:"我已有配音", f_voice_need:"需要Frameza创作", f_notes:"附加详情", optional:"（可选）", f_submit:"通过WhatsApp发送项目", footer_about:"为全球品牌提供高端视频剪辑。", footer_nav:"导航", footer_services:"服务", footer_rights:"版权所有。", footer_tagline:"将浏览量转化为客户。", wa_hello:"您好 Frameza，", wa_projname:"项目名称：", wa_purpose:"视频目的：", wa_numvids:"视频数量：", wa_script:"脚本：", wa_voice:"配音：", wa_notes:"附加详情：", wa_closing:"请就此项目与我联系。", wa_have_script:"已有脚本", wa_need_script:"需要脚本", wa_have_voice:"已有配音", wa_need_voice:"需要配音" },
  ja: { nav_about:"私たちについて", nav_services:"サービス", nav_portfolio:"ポートフォリオ", nav_contact:"お問い合わせ", hero_badge:"プレミアム動画制作", hero_h1:"視聴回数を顧客に変えるプロ動画編集", hero_p:"高品質な広告動画を制作し、注意を引き、信頼を築き、視聴者を実際の顧客に変えます。", hero_cta:"プロジェクトを開始", hero_cta2:"作品を見る", stat1:"納品した動画", stat2:"顧客満足度", stat3:"ブランドパートナー", section_about:"Framezaについて", section_services:"サービス", section_portfolio:"作品集", section_contact:"プロジェクト開始", about_card_h:"創造性と戦略が出会う場所", about_card_p:"すべてのフレームに目的があります。", about_h2:"編集者以上の存在。私たちはストーリーテラーです。", about_p1:"Framezaはプレミアム動画制作スタジオです。", about_p2:"優れた動画は美しいだけでなく効果的である必要があります。", pillar1_h:"プレミアム品質", pillar1_p:"映画品質の編集。", pillar2_h:"戦略的アプローチ", pillar2_p:"コンバージョンのためのコンテンツ。", pillar3_h:"迅速な納品", pillar3_p:"プロフェッショナルな納期。", pillar4_h:"フルサポート", pillar4_p:"スクリプト、ボイスオーバー、編集を網羅。", services_h2:"ブランドに必要なすべて", s1_h:"広告動画", s1_p:"高インパクト広告。", s2_h:"SNS広告", s2_p:"プラットフォーム最適化コンテンツ。", s3_h:"Instagram Reels編集", s3_p:"縦型Reels。", s4_h:"商品PR動画", s4_p:"商品を映画品質で。", s5_h:"ブランドPR動画", s5_p:"ブランドストーリー。", s6_h:"EC動画広告", s6_p:"通販サイト向け動画。", s7_h:"ビジネスマーケティング動画", s7_p:"プロのコーポレートコンテンツ。", portfolio_h2:"結果が語る実績", p1_desc:"ラグジュアリーブランド · 広告", p2_desc:"通販 · 商品動画", p3_desc:"Instagram · Reels", p4_desc:"飲食 · プロモーション", p5_desc:"テック · マーケティング", tag_brand:"ブランド", tag_ecom:"EC", contact_h2:"特別なものを一緒に創りましょう", contact_p:"プロジェクト詳細を入力してください。", f_name:"プロジェクト名", f_num:"動画本数", f_purpose:"動画の目的", f_script:"スクリプト", f_script_have:"スクリプトは用意済み", f_script_need:"Framezaに制作を依頼", f_voice:"ボイスオーバー", f_voice_have:"ボイスオーバーは用意済み", f_voice_need:"Framezaに制作を依頼", f_notes:"追加詳細", optional:"（任意）", f_submit:"WhatsAppでプロジェクトを送信", footer_about:"世界中のブランドのためのプレミアム動画編集。", footer_nav:"ナビゲーション", footer_services:"サービス", footer_rights:"全著作権所有。", footer_tagline:"視聴回数を顧客に変える。", wa_hello:"こんにちは Frameza、", wa_projname:"プロジェクト名：", wa_purpose:"動画の目的：", wa_numvids:"動画本数：", wa_script:"スクリプト：", wa_voice:"ボイスオーバー：", wa_notes:"追加詳細：", wa_closing:"このプロジェクトについてご連絡ください。", wa_have_script:"スクリプト用意済み", wa_need_script:"スクリプト制作依頼", wa_have_voice:"ボイスオーバー用意済み", wa_need_voice:"ボイスオーバー制作依頼" },
  hi: { nav_about:"हमारे बारे में", nav_services:"सेवाएं", nav_portfolio:"पोर्टफोलियो", nav_contact:"संपर्क", hero_badge:"प्रीमियम वीडियो प्रोडक्शन", hero_h1:"व्यूज़ को ग्राहकों में बदलने वाली प्रोफेशनल वीडियो एडिटिंग", hero_p:"हम उच्च-गुणवत्ता वाले विज्ञापन वीडियो बनाते हैं जो ध्यान आकर्षित करते हैं और दर्शकों को ग्राहकों में बदलते हैं।", hero_cta:"अपना प्रोजेक्ट शुरू करें", hero_cta2:"हमका काम देखें", stat1:"डिलीवर किए गए वीडियो", stat2:"ग्राहक संतुष्टि", stat3:"ब्रांड पार्टनर", section_about:"Frameza के बारे में", section_services:"हमारी सेवाएं", section_portfolio:"हमारा काम", section_contact:"प्रोजेक्ट शुरू करें", about_card_h:"जहां रचनात्मकता रणनीति से मिलती है", about_card_p:"हर फ्रेम उद्देश्य के साथ बनाया गया है।", about_h2:"हम सिर्फ एडिटर नहीं हैं। हम कहानीकार हैं।", about_p1:"Frameza एक प्रीमियम वीडियो प्रोडक्शन स्टूडियो है।", about_p2:"हम समझते हैं कि एक बेहतरीन वीडियो को परफॉर्म करना होगा।", pillar1_h:"प्रीमियम गुणवत्ता", pillar1_p:"सिनेमैटिक एडिटिंग।", pillar2_h:"रणनीतिक दृष्टिकोण", pillar2_p:"कन्वर्ट करने के लिए कंटेंट।", pillar3_h:"त्वरित डिलीवरी", pillar3_p:"प्रोफेशनल समय सीमा।", pillar4_h:"पूर्ण सहायता", pillar4_p:"स्क्रिप्ट, वॉयसओवर और एडिटिंग।", services_h2:"आपके ब्रांड को चमकाने के लिए सब कुछ", s1_h:"विज्ञापन वीडियो", s1_p:"उच्च प्रभाव वाले विज्ञापन।", s2_h:"सोशल मीडिया विज्ञापन", s2_p:"प्लेटफॉर्म ऑप्टिमाइज्ड कंटेंट।", s3_h:"Instagram Reels एडिटिंग", s3_p:"वर्टिकल रील्स।", s4_h:"प्रोडक्ट विज्ञापन वीडियो", s4_p:"अपने उत्पाद को दिखाएं।", s5_h:"ब्रांड प्रमोशन वीडियो", s5_p:"ब्रांड कहानियां।", s6_h:"ई-कॉमर्स वीडियो", s6_p:"ऑनलाइन स्टोर के लिए।", s7_h:"बिजनेस मार्केटिंग वीडियो", s7_p:"कॉर्पोरेट कंटेंट।", portfolio_h2:"नतीजे खुद बोलते हैं", p1_desc:"लग्जरी ब्रांड · विज्ञापन", p2_desc:"ऑनलाइन स्टोर · प्रोडक्ट", p3_desc:"Instagram · Reels", p4_desc:"रेस्टोरेंट · प्रमोशन", p5_desc:"टेक · मार्केटिंग", tag_brand:"ब्रांड", tag_ecom:"ई-कॉमर्स", contact_h2:"कुछ असाधारण बनाएं", contact_p:"अपने प्रोजेक्ट की जानकारी भरें।", f_name:"प्रोजेक्ट का नाम", f_num:"वीडियो की संख्या", f_purpose:"वीडियो का उद्देश्य", f_script:"स्क्रिप्ट", f_script_have:"मेरे पास पहले से स्क्रिप्ट है", f_script_need:"Frameza से बनवानी है", f_voice:"वॉयसओवर", f_voice_have:"मेरे पास पहले से वॉयसओवर है", f_voice_need:"Frameza से बनवानी है", f_notes:"अतिरिक्त विवरण", optional:"(वैकल्पिक)", f_submit:"WhatsApp पर प्रोजेक्ट भेजें", footer_about:"विश्वभर के ब्रांड्स के लिए प्रीमियम वीडियो एडिटिंग।", footer_nav:"नेविगेशन", footer_services:"सेवाएं", footer_rights:"सर्वाधिकार सुरक्षित।", footer_tagline:"व्यूज़ को ग्राहकों में बदलना।", wa_hello:"नमस्ते Frameza,", wa_projname:"प्रोजेक्ट का नाम:", wa_purpose:"वीडियो का उद्देश्य:", wa_numvids:"वीडियो की संख्या:", wa_script:"स्क्रिप्ट:", wa_voice:"वॉयसओवर:", wa_notes:"अतिरिक्त विवरण:", wa_closing:"कृपया इस प्रोजेक्ट के बारे में मुझसे संपर्क करें।", wa_have_script:"स्क्रिप्ट तैयार है", wa_need_script:"स्क्रिप्ट चाहिए", wa_have_voice:"वॉयसओवर तैयार है", wa_need_voice:"वॉयसओवर चाहिए" }
};

const langNames = { en:"English", ar:"العربية", fr:"Français", es:"Español", de:"Deutsch", it:"Italiano", pt:"Português", tr:"Türkçe", nl:"Nederlands", ru:"Русский", zh:"中文", ja:"日本語", hi:"हिन्दी" };
let currentLang = 'ar';

function buildLangDropdown() {
  const dd = document.getElementById('langDropdown');
  dd.innerHTML = Object.entries(langNames).map(([code, name]) =>
    `<button onclick="setLang('${code}')" class="${code===currentLang?'active':''}">${name}</button>`
  ).join('');
}

function toggleLangDropdown() {
  document.getElementById('langDropdown').classList.toggle('open');
}
document.addEventListener('click', e => {
  const ls = document.querySelector('.lang-switcher');
  if (ls && !ls.contains(e.target)) document.getElementById('langDropdown').classList.remove('open');
});

function setLang(lang) {
  currentLang = lang;
  const t = translations[lang] || translations.en;
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const key = el.getAttribute('data-i18n');
    if (t[key]) el.textContent = t[key];
  });
  document.getElementById('currentLangLabel').textContent = lang.toUpperCase();
  document.getElementById('langDropdown').classList.remove('open');
  buildLangDropdown();
  // RTL support
  const rtlLangs = ['ar'];
  if (rtlLangs.includes(lang)) {
    document.documentElement.setAttribute('dir','rtl');
    document.documentElement.setAttribute('lang', lang);
  } else {
    document.documentElement.setAttribute('dir','ltr');
    document.documentElement.setAttribute('lang', lang);
  }
  // Update placeholders
  const placeholders = {
    projectName: { en:"My Brand Campaign", ar:"حملة علامتي التجارية", fr:"Ma Campagne de Marque", es:"Mi Campaña de Marca", de:"Meine Markenkampagne" },
    videoPurpose: { en:"Product launch, brand awareness, sales...", ar:"إطلاق منتج، توعية بالعلامة، مبيعات...", fr:"Lancement produit, notoriété, ventes...", es:"Lanzamiento, conciencia de marca...", de:"Produkteinführung, Markenbekanntheit..." },
  };
  const pn = document.getElementById('projectName');
  if (pn) pn.placeholder = (placeholders.projectName[lang]||placeholders.projectName.en);
  const vp = document.getElementById('videoPurpose');
  if (vp) vp.placeholder = (placeholders.videoPurpose[lang]||placeholders.videoPurpose.en);
}

function submitToWhatsApp() {
  const t = translations[currentLang] || translations.en;
  const name = document.getElementById('projectName').value.trim() || '—';
  const purpose = document.getElementById('videoPurpose').value.trim() || '—';
  const numVideos = document.getElementById('numVideos').value.trim() || '1';
  const additionalNotes = document.getElementById('additionalNotes').value.trim();
  const scriptVal = document.querySelector('input[name="script"]:checked')?.value;
  const voiceVal = document.querySelector('input[name="voiceover"]:checked')?.value;
  const scriptText = scriptVal === 'have' ? t.wa_have_script : t.wa_need_script;
  const voiceText = voiceVal === 'have' ? t.wa_have_voice : t.wa_need_voice;
  let message = `${t.wa_hello}\n\n`;
  message += `${t.wa_projname} ${name}\n\n`;
  message += `${t.wa_purpose} ${purpose}\n\n`;
  message += `${t.wa_numvids} ${numVideos}\n\n`;
  message += `${t.wa_script}\n• ${scriptText}\n\n`;
  message += `${t.wa_voice}\n• ${voiceText}\n\n`;
  if (additionalNotes) {
    message += `${t.wa_notes} ${additionalNotes}\n\n`;
  }
  message += t.wa_closing;
  const encoded = encodeURIComponent(message);
  window.open(`https://wa.me/212668667447?text=${encoded}`, '_blank');
}

// Header scroll
window.addEventListener('scroll', () => {
  const h = document.getElementById('mainHeader');
  h.classList.toggle('scrolled', window.scrollY > 50);
});

// Reveal on scroll
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// Lightbox
function openLightbox(title, desc) {
  document.getElementById('lightboxTitle').textContent = title;
  document.getElementById('lightboxDesc').textContent = desc;
  document.getElementById('lightbox').classList.add('active');
  document.body.style.overflow = 'hidden';
}
function closeLightbox(e) {
  if (!e || e.target === document.getElementById('lightbox') || e.currentTarget === document.querySelector('.lightbox-close')) {
    document.getElementById('lightbox').classList.remove('active');
    document.body.style.overflow = '';
  }
}

// Mobile menu
function openMobileMenu() {
  document.getElementById('mobileMenu').classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeMobileMenu() {
  document.getElementById('mobileMenu').classList.remove('open');
  document.body.style.overflow = '';
}

// Init
buildLangDropdown();
setLang('ar');
</script>
</body>
</html>
