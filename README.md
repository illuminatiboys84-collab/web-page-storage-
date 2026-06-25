<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Power Gym Nawada – Train Hard. Live Strong.</title>
<meta name="description" content="Power Gym Nawada – Premium fitness centre on Nawada Road. Certified trainers, modern equipment, personal training & group classes. Join now or book a free trial.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --black: #0A0A0A;
    --deep: #111111;
    --steel: #1C1C1C;
    --panel: #222222;
    --red: #E8232A;
    --red-dim: #b31a20;
    --red-glow: rgba(232,35,42,0.18);
    --white: #F5F5F5;
    --muted: #888888;
    --border: rgba(255,255,255,0.07);
    --font-display: 'Bebas Neue', sans-serif;
    --font-body: 'Inter', sans-serif;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; font-size: 16px; }
  body {
    background: var(--black);
    color: var(--white);
    font-family: var(--font-body);
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
  }
  ::selection { background: var(--red); color: #fff; }
  a { color: inherit; text-decoration: none; }
  img { display: block; max-width: 100%; }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--black); }
  ::-webkit-scrollbar-thumb { background: var(--red); border-radius: 2px; }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5vw;
    height: 68px;
    background: rgba(10,10,10,0.85);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
    transition: background 0.3s;
  }
  .nav-logo {
    font-family: var(--font-display);
    font-size: 1.7rem;
    letter-spacing: 2px;
    color: var(--white);
  }
  .nav-logo span { color: var(--red); }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--white); }
  .nav-cta {
    background: var(--red);
    color: #fff;
    padding: 0.55rem 1.4rem;
    border-radius: 4px;
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    transition: background 0.2s, transform 0.15s;
  }
  .nav-cta:hover { background: var(--red-dim); transform: translateY(-1px); }
  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
  .hamburger span { display: block; width: 24px; height: 2px; background: var(--white); transition: 0.3s; }
  .mobile-menu {
    display: none; position: fixed; top: 68px; left: 0; right: 0; bottom: 0;
    background: var(--black); z-index: 999; flex-direction: column;
    align-items: center; justify-content: center; gap: 2.5rem;
  }
  .mobile-menu.open { display: flex; }
  .mobile-menu a {
    font-family: var(--font-display); font-size: 2.5rem; letter-spacing: 3px;
    color: var(--white); transition: color 0.2s;
  }
  .mobile-menu a:hover { color: var(--red); }

  /* ── HERO ── */
  #home {
    position: relative;
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center;
    padding: 120px 5vw 80px;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse 60% 60% at 70% 50%, rgba(232,35,42,0.12) 0%, transparent 70%),
      linear-gradient(135deg, #0A0A0A 0%, #141414 100%);
  }
  /* Grid texture */
  .hero-bg::before {
    content: '';
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
    background-size: 48px 48px;
  }
  /* Diagonal slash */
  .hero-slash {
    position: absolute;
    top: -10%; right: -5%;
    width: 55vw; height: 130%;
    background: linear-gradient(135deg, rgba(232,35,42,0.06) 0%, transparent 60%);
    transform: skewX(-10deg);
    z-index: 0;
  }
  .hero-content { position: relative; z-index: 1; max-width: 820px; }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 0.72rem; font-weight: 700; letter-spacing: 3px;
    text-transform: uppercase; color: var(--red);
    margin-bottom: 1.2rem;
  }
  .hero-eyebrow::before {
    content: '';
    display: block; width: 32px; height: 2px; background: var(--red);
  }
  .hero-h1 {
    font-family: var(--font-display);
    font-size: clamp(4rem, 10vw, 9.5rem);
    line-height: 0.92;
    letter-spacing: 2px;
    color: var(--white);
    margin-bottom: 1.2rem;
  }
  .hero-h1 em {
    font-style: normal;
    color: var(--red);
    display: block;
  }
  .hero-sub {
    font-size: clamp(1rem, 2vw, 1.2rem);
    font-weight: 300;
    color: var(--muted);
    max-width: 520px;
    line-height: 1.7;
    margin-bottom: 2.4rem;
  }
  .hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; margin-bottom: 5rem; }
  .btn-primary {
    background: var(--red); color: #fff;
    padding: 1rem 2.4rem; border-radius: 4px;
    font-size: 0.82rem; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    transition: background 0.2s, transform 0.15s, box-shadow 0.2s;
    box-shadow: 0 0 0 0 var(--red-glow);
  }
  .btn-primary:hover {
    background: var(--red-dim); transform: translateY(-2px);
    box-shadow: 0 8px 32px var(--red-glow);
  }
  .btn-ghost {
    border: 1px solid rgba(255,255,255,0.2); color: var(--white);
    padding: 1rem 2.4rem; border-radius: 4px;
    font-size: 0.82rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase;
    transition: border-color 0.2s, background 0.2s, transform 0.15s;
  }
  .btn-ghost:hover {
    border-color: var(--white); background: rgba(255,255,255,0.05); transform: translateY(-2px);
  }
  .hero-stats {
    display: flex; gap: 3rem; flex-wrap: wrap;
    border-top: 1px solid var(--border); padding-top: 2.5rem;
  }
  .stat-item {}
  .stat-num {
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 5vw, 4rem);
    color: var(--white); line-height: 1;
  }
  .stat-num span { color: var(--red); }
  .stat-label {
    font-size: 0.72rem; letter-spacing: 2px; text-transform: uppercase;
    color: var(--muted); margin-top: 4px;
  }

  /* ── SLASH DIVIDER ── */
  .slash-divider {
    height: 80px;
    background: var(--deep);
    clip-path: polygon(0 0, 100% 0, 100% 40%, 0 100%);
    margin-top: -1px;
  }
  .slash-divider.rev {
    clip-path: polygon(0 40%, 100% 0, 100% 100%, 0 100%);
    background: var(--steel);
  }

  /* ── SECTIONS COMMON ── */
  section { padding: 100px 5vw; }
  .section-label {
    font-size: 0.72rem; font-weight: 700; letter-spacing: 3px;
    text-transform: uppercase; color: var(--red);
    margin-bottom: 0.8rem; display: flex; align-items: center; gap: 10px;
  }
  .section-label::before { content: ''; display: block; width: 24px; height: 2px; background: var(--red); }
  .section-title {
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: 1; letter-spacing: 1px;
    margin-bottom: 1.2rem;
  }
  .section-sub {
    font-size: 1.05rem; color: var(--muted); line-height: 1.7;
    max-width: 560px; margin-bottom: 4rem;
  }

  /* ── WHY CHOOSE US ── */
  #about-features { background: var(--deep); }
  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 1.5px;
  }
  .feature-card {
    background: var(--steel);
    padding: 2rem 1.8rem;
    position: relative;
    overflow: hidden;
    transition: background 0.3s;
  }
  .feature-card::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    width: 0; height: 2px;
    background: var(--red);
    transition: width 0.4s ease;
  }
  .feature-card:hover { background: var(--panel); }
  .feature-card:hover::after { width: 100%; }
  .feat-icon {
    width: 44px; height: 44px; border-radius: 8px;
    background: var(--red-glow); border: 1px solid rgba(232,35,42,0.2);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1.2rem; font-size: 1.4rem;
  }
  .feat-title {
    font-weight: 700; font-size: 1rem; margin-bottom: 0.5rem; letter-spacing: 0.3px;
  }
  .feat-desc { font-size: 0.85rem; color: var(--muted); line-height: 1.6; }

  /* ── PROGRAMS ── */
  #programs { background: var(--black); }
  .programs-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.2rem;
  }
  .program-card {
    background: var(--steel);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 2rem;
    position: relative; overflow: hidden;
    cursor: default;
    transition: transform 0.3s, border-color 0.3s;
  }
  .program-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: var(--red);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.4s ease;
  }
  .program-card:hover { transform: translateY(-4px); border-color: rgba(232,35,42,0.3); }
  .program-card:hover::before { transform: scaleX(1); }
  .prog-num {
    font-family: var(--font-display);
    font-size: 4rem; color: rgba(255,255,255,0.04);
    position: absolute; top: 1rem; right: 1.2rem; line-height: 1;
    pointer-events: none;
  }
  .prog-icon { font-size: 1.8rem; margin-bottom: 1rem; }
  .prog-title { font-weight: 700; font-size: 1.1rem; margin-bottom: 0.5rem; }
  .prog-desc { font-size: 0.85rem; color: var(--muted); line-height: 1.6; }
  .prog-tag {
    display: inline-block; margin-top: 1rem;
    font-size: 0.68rem; letter-spacing: 1.5px; text-transform: uppercase;
    color: var(--red); font-weight: 600;
  }

  /* ── ABOUT ── */
  #about { background: var(--deep); }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }
  .about-visual {
    position: relative;
  }
  .about-box {
    background: var(--steel);
    border: 1px solid var(--border);
    border-radius: 12px;
    height: 460px;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
  }
  .about-box-inner {
    text-align: center;
    font-family: var(--font-display);
    font-size: 5rem; color: rgba(255,255,255,0.04);
    letter-spacing: 8px;
  }
  .about-badge {
    position: absolute; bottom: -1.5rem; right: -1.5rem;
    width: 140px; height: 140px;
    background: var(--red);
    border-radius: 50%;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    text-align: center;
  }
  .about-badge-num {
    font-family: var(--font-display); font-size: 3rem; line-height: 1;
  }
  .about-badge-label { font-size: 0.65rem; letter-spacing: 1.5px; text-transform: uppercase; font-weight: 600; }
  .about-pillars { display: flex; flex-direction: column; gap: 1.2rem; margin-top: 2.5rem; }
  .pillar {
    display: flex; gap: 1rem; align-items: flex-start;
    padding: 1.2rem; background: var(--steel); border-radius: 8px;
    border-left: 3px solid var(--red);
    transition: transform 0.2s;
  }
  .pillar:hover { transform: translateX(4px); }
  .pillar-icon { font-size: 1.3rem; flex-shrink: 0; margin-top: 2px; }
  .pillar-title { font-weight: 700; font-size: 0.9rem; margin-bottom: 0.2rem; }
  .pillar-desc { font-size: 0.82rem; color: var(--muted); line-height: 1.5; }

  /* ── TRAINERS ── */
  #trainers { background: var(--black); }
  .trainers-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.5rem;
  }
  .trainer-card {
    background: var(--steel);
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid var(--border);
    transition: transform 0.3s, border-color 0.3s;
  }
  .trainer-card:hover { transform: translateY(-6px); border-color: rgba(232,35,42,0.3); }
  .trainer-photo {
    height: 280px;
    background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
  }
  .trainer-photo-placeholder {
    font-size: 5rem; opacity: 0.2;
  }
  .trainer-photo-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(10,10,10,0.8) 0%, transparent 50%);
  }
  .trainer-info { padding: 1.5rem; }
  .trainer-name { font-weight: 700; font-size: 1.1rem; margin-bottom: 0.2rem; }
  .trainer-role { font-size: 0.78rem; color: var(--red); letter-spacing: 1px; text-transform: uppercase; font-weight: 600; margin-bottom: 0.8rem; }
  .trainer-spec { font-size: 0.82rem; color: var(--muted); line-height: 1.5; }
  .trainer-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 1rem; }
  .tag {
    font-size: 0.68rem; letter-spacing: 1px; text-transform: uppercase;
    background: rgba(232,35,42,0.1); color: var(--red);
    padding: 0.25rem 0.6rem; border-radius: 3px; font-weight: 600;
  }

  /* ── TRANSFORMATION ── */
  #transformation {
    background: linear-gradient(135deg, #0f0f0f 0%, var(--deep) 100%);
    position: relative; overflow: hidden;
  }
  #transformation::before {
    content: '';
    position: absolute; top: 0; right: 0; bottom: 0;
    width: 50%;
    background: radial-gradient(ellipse at right, rgba(232,35,42,0.08) 0%, transparent 70%);
  }
  .transformation-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem; align-items: center;
  }
  .big-stats {
    display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;
  }
  .big-stat {
    background: var(--steel); border-radius: 12px;
    padding: 2rem; border: 1px solid var(--border);
    text-align: center;
    position: relative; overflow: hidden;
  }
  .big-stat::after {
    content: '';
    position: absolute; bottom: 0; left: 50%; transform: translateX(-50%);
    width: 40px; height: 2px; background: var(--red);
  }
  .big-stat-num {
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 5vw, 4.5rem);
    color: var(--white); line-height: 1;
  }
  .big-stat-num span { color: var(--red); }
  .big-stat-label { font-size: 0.72rem; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-top: 6px; }
  .transform-content .section-sub { max-width: none; }
  .transform-points { list-style: none; display: flex; flex-direction: column; gap: 0.9rem; margin-top: 1.5rem; }
  .transform-points li {
    display: flex; align-items: center; gap: 0.8rem;
    font-size: 0.95rem; color: rgba(245,245,245,0.85);
  }
  .transform-points li::before {
    content: '→'; color: var(--red); font-weight: 700; flex-shrink: 0;
  }

  /* ── TESTIMONIALS ── */
  #testimonials { background: var(--black); }
  .testimonials-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.2rem;
  }
  .testimonial-card {
    background: var(--steel);
    border: 1px solid var(--border);
    border-radius: 12px; padding: 2rem;
    position: relative;
    transition: transform 0.3s, border-color 0.3s;
  }
  .testimonial-card:hover { transform: translateY(-4px); border-color: rgba(232,35,42,0.25); }
  .quote-mark {
    font-family: var(--font-display);
    font-size: 5rem; color: var(--red); line-height: 0.8;
    margin-bottom: 0.8rem; opacity: 0.6;
  }
  .testimonial-text { font-size: 0.93rem; line-height: 1.7; color: rgba(245,245,245,0.85); margin-bottom: 1.5rem; }
  .testimonial-author { display: flex; align-items: center; gap: 0.8rem; }
  .author-avatar {
    width: 42px; height: 42px; border-radius: 50%;
    background: var(--red-glow); border: 1.5px solid rgba(232,35,42,0.3);
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 0.9rem; color: var(--red);
    flex-shrink: 0;
  }
  .author-name { font-weight: 700; font-size: 0.9rem; }
  .author-meta { font-size: 0.75rem; color: var(--muted); }
  .stars { color: #f5c518; font-size: 0.75rem; margin-bottom: 2px; letter-spacing: 1px; }

  /* ── CTA BAND ── */
  #join {
    background: var(--red);
    padding: 80px 5vw;
    text-align: center;
    position: relative; overflow: hidden;
  }
  #join::before {
    content: 'POWER';
    position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%);
    font-family: var(--font-display); font-size: 20rem; color: rgba(0,0,0,0.08);
    white-space: nowrap; pointer-events: none; line-height: 1;
  }
  .cta-title {
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 7vw, 6rem);
    line-height: 1; letter-spacing: 2px;
    color: #fff; margin-bottom: 1rem; position: relative; z-index: 1;
  }
  .cta-sub { font-size: 1.1rem; color: rgba(255,255,255,0.8); margin-bottom: 2.5rem; position: relative; z-index: 1; }
  .cta-actions {
    display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;
    position: relative; z-index: 1;
  }
  .btn-white {
    background: #fff; color: var(--red);
    padding: 1rem 2.2rem; border-radius: 4px;
    font-size: 0.82rem; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    transition: transform 0.15s, box-shadow 0.2s;
  }
  .btn-white:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,0.2); }
  .btn-outline-white {
    border: 2px solid rgba(255,255,255,0.6); color: #fff;
    padding: 1rem 2.2rem; border-radius: 4px;
    font-size: 0.82rem; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    transition: background 0.2s, transform 0.15s;
  }
  .btn-outline-white:hover { background: rgba(255,255,255,0.1); transform: translateY(-2px); }

  /* ── INSTAGRAM ── */
  #instagram { background: var(--deep); }
  .insta-header {
    display: flex; align-items: flex-end; justify-content: space-between;
    margin-bottom: 2.5rem; flex-wrap: wrap; gap: 1rem;
  }
  .insta-handle {
    display: inline-flex; align-items: center; gap: 0.5rem;
    color: var(--red); font-weight: 700; font-size: 0.85rem; letter-spacing: 1px;
    margin-top: 0.5rem;
  }
  .insta-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 4px;
  }
  .insta-tile {
    aspect-ratio: 1;
    background: var(--steel);
    border-radius: 4px;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden; position: relative;
    transition: opacity 0.3s;
  }
  .insta-tile:hover { opacity: 0.8; }
  .insta-tile-inner {
    width: 100%; height: 100%;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 0.5rem; opacity: 0.15;
    font-size: 2rem;
  }
  .insta-overlay {
    position: absolute; inset: 0;
    background: rgba(232,35,42,0.0);
    display: flex; align-items: center; justify-content: center;
    transition: background 0.3s;
  }
  .insta-tile:hover .insta-overlay { background: rgba(232,35,42,0.15); }
  .insta-follow-btn {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: transparent; border: 1.5px solid var(--red);
    color: var(--red); padding: 0.75rem 1.8rem;
    border-radius: 4px; font-size: 0.78rem; font-weight: 700;
    letter-spacing: 2px; text-transform: uppercase;
    transition: background 0.2s, color 0.2s; margin-top: 1.8rem;
  }
  .insta-follow-btn:hover { background: var(--red); color: #fff; }

  /* ── CONTACT ── */
  #contact { background: var(--black); }
  .contact-grid {
    display: grid; grid-template-columns: 1fr 1.2fr; gap: 5rem; align-items: start;
  }
  .contact-info { display: flex; flex-direction: column; gap: 1.8rem; }
  .contact-item { display: flex; gap: 1rem; align-items: flex-start; }
  .contact-icon {
    width: 44px; height: 44px; flex-shrink: 0;
    background: var(--red-glow); border: 1px solid rgba(232,35,42,0.2);
    border-radius: 8px; display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem; margin-top: 2px;
  }
  .contact-label { font-size: 0.72rem; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-bottom: 3px; }
  .contact-value { font-size: 1rem; font-weight: 500; color: var(--white); }
  .contact-value a { color: var(--white); transition: color 0.2s; }
  .contact-value a:hover { color: var(--red); }
  .contact-actions { display: flex; flex-direction: column; gap: 0.7rem; margin-top: 1rem; }
  .btn-contact {
    display: flex; align-items: center; gap: 0.6rem;
    padding: 0.85rem 1.5rem; border-radius: 6px;
    font-size: 0.82rem; font-weight: 700; letter-spacing: 1.5px; text-transform: uppercase;
    transition: transform 0.15s, opacity 0.2s;
  }
  .btn-contact:hover { transform: translateX(3px); opacity: 0.9; }
  .btn-wa { background: #25D366; color: #fff; }
  .btn-call { background: var(--red); color: #fff; }
  .btn-dir { background: var(--steel); color: var(--white); border: 1px solid var(--border); }
  .map-container {
    border-radius: 12px; overflow: hidden;
    border: 1px solid var(--border);
    background: var(--steel);
  }
  .map-container iframe { display: block; border: none; }
  .contact-form { display: flex; flex-direction: column; gap: 1rem; margin-top: 2rem; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .form-field {
    display: flex; flex-direction: column; gap: 0.4rem;
  }
  .form-field label { font-size: 0.72rem; letter-spacing: 1.5px; text-transform: uppercase; color: var(--muted); font-weight: 600; }
  .form-field input, .form-field textarea, .form-field select {
    background: var(--steel); border: 1px solid var(--border);
    border-radius: 6px; color: var(--white);
    padding: 0.85rem 1rem; font-family: var(--font-body); font-size: 0.9rem;
    transition: border-color 0.2s;
    outline: none; resize: none;
  }
  .form-field input:focus, .form-field textarea:focus, .form-field select:focus {
    border-color: var(--red);
  }
  .form-field input::placeholder, .form-field textarea::placeholder { color: #555; }
  .form-submit {
    background: var(--red); color: #fff; border: none;
    padding: 1rem 2rem; border-radius: 6px;
    font-size: 0.82rem; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    cursor: pointer; transition: background 0.2s, transform 0.15s;
    font-family: var(--font-body);
  }
  .form-submit:hover { background: var(--red-dim); transform: translateY(-1px); }

  /* ── FOOTER ── */
  footer {
    background: #060606;
    border-top: 1px solid var(--border);
    padding: 60px 5vw 30px;
  }
  .footer-grid {
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 3rem; margin-bottom: 3rem;
  }
  .footer-logo {
    font-family: var(--font-display);
    font-size: 2.2rem; letter-spacing: 2px; margin-bottom: 0.8rem;
  }
  .footer-logo span { color: var(--red); }
  .footer-desc { font-size: 0.85rem; color: var(--muted); line-height: 1.7; max-width: 280px; margin-bottom: 1.5rem; }
  .footer-socials { display: flex; gap: 0.8rem; }
  .social-btn {
    width: 36px; height: 36px;
    background: var(--steel); border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.9rem; transition: background 0.2s;
    border: 1px solid var(--border);
  }
  .social-btn:hover { background: var(--red); }
  .footer-col-title {
    font-size: 0.72rem; letter-spacing: 2.5px; text-transform: uppercase;
    color: var(--muted); margin-bottom: 1.2rem; font-weight: 700;
  }
  .footer-links { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
  .footer-links a {
    font-size: 0.87rem; color: rgba(245,245,245,0.6); transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--white); }
  .footer-bottom {
    border-top: 1px solid var(--border); padding-top: 1.5rem;
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.8rem;
  }
  .footer-bottom-left { font-size: 0.78rem; color: var(--muted); }
  .footer-bottom-right { display: flex; gap: 1.5rem; }
  .footer-bottom-right a { font-size: 0.78rem; color: var(--muted); transition: color 0.2s; }
  .footer-bottom-right a:hover { color: var(--white); }

  /* ── SCROLL REVEAL ── */
  .reveal { opacity: 0; transform: translateY(28px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .reveal.visible { opacity: 1; transform: none; }
  .reveal-left { opacity: 0; transform: translateX(-28px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .reveal-left.visible { opacity: 1; transform: none; }
  .reveal-right { opacity: 0; transform: translateX(28px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .reveal-right.visible { opacity: 1; transform: none; }

  /* ── WHATSAPP FLOAT ── */
  .wa-float {
    position: fixed; bottom: 2rem; right: 2rem; z-index: 500;
    width: 54px; height: 54px;
    background: #25D366; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem; color: #fff;
    box-shadow: 0 4px 20px rgba(37,211,102,0.4);
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
  }
  .wa-float:hover { transform: scale(1.1); box-shadow: 0 6px 28px rgba(37,211,102,0.6); }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    .nav-links, .nav-cta { display: none; }
    .hamburger { display: flex; }
    .about-grid, .transformation-layout, .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
    .about-badge { bottom: 1rem; right: 1rem; width: 110px; height: 110px; }
    .about-badge-num { font-size: 2.2rem; }
    .footer-grid { grid-template-columns: 1fr 1fr; gap: 2rem; }
    .insta-grid { grid-template-columns: repeat(2, 1fr); }
    .insta-tile:nth-child(n+5) { display: none; }
    .form-row { grid-template-columns: 1fr; }
    .big-stats { grid-template-columns: 1fr 1fr; }
  }
  @media (max-width: 600px) {
    section { padding: 70px 5vw; }
    .hero-stats { gap: 1.8rem; }
    .footer-grid { grid-template-columns: 1fr; }
    .footer-bottom { flex-direction: column; align-items: flex-start; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, .reveal, .reveal-left, .reveal-right { transition: none !important; animation: none !important; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="navbar">
  <div class="nav-logo">POWER<span>.</span>GYM</div>
  <ul class="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#programs">Programs</a></li>
    <li><a href="#trainers">Trainers</a></li>
    <li><a href="#testimonials">Testimonials</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="tel:+916324XXXXXX" class="nav-cta">Join Now</a>
  <div class="hamburger" id="hamburger" aria-label="Open menu" role="button" tabindex="0">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#home" onclick="closeMobile()">Home</a>
  <a href="#about" onclick="closeMobile()">About</a>
  <a href="#programs" onclick="closeMobile()">Programs</a>
  <a href="#trainers" onclick="closeMobile()">Trainers</a>
  <a href="#testimonials" onclick="closeMobile()">Reviews</a>
  <a href="#contact" onclick="closeMobile()">Contact</a>
  <a href="#join" class="btn-primary" onclick="closeMobile()">Join Now →</a>
</div>

<!-- HERO -->
<section id="home">
  <div class="hero-bg"></div>
  <div class="hero-slash"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Nawada's Premier Fitness Centre</div>
    <h1 class="hero-h1">FORGE<br><em>YOUR</em>LEGACY</h1>
    <p class="hero-sub">8 years of transforming lives in Nawada. Expert coaches, powerful equipment, and a community that doesn't quit — everything you need to become the strongest version of yourself.</p>
    <div class="hero-actions">
      <a href="#join" class="btn-primary">Join Now →</a>
      <a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27d%20like%20to%20book%20a%20free%20trial%20at%20Power%20Gym" target="_blank" class="btn-ghost">Book Free Trial</a>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-num" data-target="500"><span id="s1">0</span><span>+</span></div>
        <div class="stat-label">Active Members</div>
      </div>
      <div class="stat-item">
        <div class="stat-num" data-target="8"><span id="s2">0</span></div>
        <div class="stat-label">Years Experience</div>
      </div>
      <div class="stat-item">
        <div class="stat-num" data-target="10"><span id="s3">0</span><span>+</span></div>
        <div class="stat-label">Expert Trainers</div>
      </div>
      <div class="stat-item">
        <div class="stat-num" data-target="1000"><span id="s4">0</span><span>+</span></div>
        <div class="stat-label">Transformations</div>
      </div>
    </div>
  </div>
</section>

<!-- WHY CHOOSE US -->
<section id="about-features" style="padding-top:100px;">
  <div class="section-label reveal">Why Power Gym</div>
  <h2 class="section-title reveal">BUILT FOR<br>SERIOUS RESULTS</h2>
  <p class="section-sub reveal">Everything under one roof — world-class equipment, certified coaching, and a culture built on discipline, progress, and genuine transformation.</p>
  <div class="features-grid">
    <div class="feature-card reveal">
      <div class="feat-icon">🏋️</div>
      <div class="feat-title">Certified Expert Trainers</div>
      <div class="feat-desc">Our coaches are nationally certified and deeply experienced, delivering programming that drives real, lasting results — not guesswork.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">⚙️</div>
      <div class="feat-title">Modern Equipment</div>
      <div class="feat-desc">Commercial-grade machines and free weights, kept in peak condition — so you focus on the lift, not the limitation.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">🎯</div>
      <div class="feat-title">Personal Training</div>
      <div class="feat-desc">One coach. One plan. Built around your body, your goals, and your timeline — with accountability built in at every step.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">⚡</div>
      <div class="feat-title">Functional Training</div>
      <div class="feat-desc">Train movements, not just muscles. Our functional programs build real-world strength, mobility, and athletic longevity.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">💪</div>
      <div class="feat-title">Strength & Conditioning</div>
      <div class="feat-desc">Structured strength protocols designed to increase your power, improve performance, and build a physique that commands respect.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">🏃</div>
      <div class="feat-title">Dedicated Cardio Zone</div>
      <div class="feat-desc">A fully equipped cardio suite with treadmills, bikes, and rowers — optimized for fat loss, endurance, and cardiovascular health.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">🥗</div>
      <div class="feat-title">Nutrition Guidance</div>
      <div class="feat-desc">Training alone is only half the equation. Our coaches bridge the gap with practical, personalized nutritional direction.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">👥</div>
      <div class="feat-title">Group Classes</div>
      <div class="feat-desc">High-energy sessions with an expert instructor and a community that pushes you further than you'd ever go alone.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">✨</div>
      <div class="feat-title">Hygienic Environment</div>
      <div class="feat-desc">Spotless facilities, rigorous cleaning protocols, and fresh air — because a clean environment is a non-negotiable foundation.</div>
    </div>
    <div class="feature-card reveal">
      <div class="feat-icon">🗓️</div>
      <div class="feat-title">Flexible Memberships</div>
      <div class="feat-desc">Monthly, quarterly, and annual plans designed to fit your schedule and budget — with zero hidden fees or lock-in pressure.</div>
    </div>
  </div>
</section>

<!-- PROGRAMS -->
<section id="programs">
  <div class="section-label reveal">Training Programs</div>
  <h2 class="section-title reveal">YOUR GOAL.<br>OUR PROGRAM.</h2>
  <p class="section-sub reveal">Every body is different. Every goal is unique. At Power Gym, we match you with the program that fits — and then we get to work.</p>
  <div class="programs-grid">
    <div class="program-card reveal">
      <div class="prog-num">01</div>
      <div class="prog-icon">🏋️</div>
      <div class="prog-title">Weight Training</div>
      <div class="prog-desc">The foundation of everything. Structured progressive overload programs built to pack on strength and mass safely, efficiently.</div>
      <div class="prog-tag">All Levels →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">02</div>
      <div class="prog-icon">🔥</div>
      <div class="prog-title">Fat Loss</div>
      <div class="prog-desc">Science-backed protocols combining resistance, metabolic conditioning, and nutritional strategy to burn fat and retain muscle.</div>
      <div class="prog-tag">Beginner → Advanced →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">03</div>
      <div class="prog-icon">💪</div>
      <div class="prog-title">Muscle Building</div>
      <div class="prog-desc">Hypertrophy-focused training that systematically breaks down and rebuilds muscle — with the coaching precision to do it right.</div>
      <div class="prog-tag">Intermediate → Advanced →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">04</div>
      <div class="prog-icon">🎯</div>
      <div class="prog-title">Personal Training</div>
      <div class="prog-desc">Fully bespoke 1-on-1 coaching — your trainer, your plan, your timeline. Maximum focus. Maximum results.</div>
      <div class="prog-tag">Any Level →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">05</div>
      <div class="prog-icon">⚡</div>
      <div class="prog-title">HIIT</div>
      <div class="prog-desc">High-Intensity Interval Training that burns calories, spikes your metabolism, and leaves you stronger in less time.</div>
      <div class="prog-tag">Intermediate →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">06</div>
      <div class="prog-icon">🤸</div>
      <div class="prog-title">Functional Fitness</div>
      <div class="prog-desc">Movement-based training that transfers directly to real life — improving how you perform in sport, work, and every day.</div>
      <div class="prog-tag">All Levels →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">07</div>
      <div class="prog-icon">🏃</div>
      <div class="prog-title">Cardio Training</div>
      <div class="prog-desc">From steady-state endurance to interval sprints — structured cardio programming for heart health, stamina, and body composition.</div>
      <div class="prog-tag">All Levels →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">08</div>
      <div class="prog-icon">🌟</div>
      <div class="prog-title">Beginner Program</div>
      <div class="prog-desc">Designed specifically for those just starting. Safe, structured, confidence-building — and delivered with patience and expertise.</div>
      <div class="prog-tag">Beginners →</div>
    </div>
    <div class="program-card reveal">
      <div class="prog-num">09</div>
      <div class="prog-icon">🧘</div>
      <div class="prog-title">Yoga & Flexibility</div>
      <div class="prog-desc">Balance your hard training with restorative practice. Improve flexibility, reduce injury risk, and sharpen your mental edge.</div>
      <div class="prog-tag">All Levels →</div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div class="about-visual reveal-left">
      <div class="about-box">
        <div class="about-box-inner">POWER</div>
        <div class="about-badge">
          <div class="about-badge-num">8</div>
          <div class="about-badge-label">Years Strong</div>
        </div>
      </div>
    </div>
    <div class="reveal-right">
      <div class="section-label">Our Story</div>
      <h2 class="section-title">MORE THAN A GYM.<br>A MOVEMENT.</h2>
      <p class="section-sub">Founded on Nawada Road with a single conviction — that every person who walks through our doors deserves expert coaching, a world-class environment, and a community that genuinely cares about their progress. Eight years later, that conviction hasn't changed. We've simply gotten stronger.</p>
      <div class="about-pillars">
        <div class="pillar">
          <div class="pillar-icon">🎯</div>
          <div>
            <div class="pillar-title">Our Mission</div>
            <div class="pillar-desc">To make elite fitness education and coaching accessible to every person in Nawada — regardless of age, ability, or starting point.</div>
          </div>
        </div>
        <div class="pillar">
          <div class="pillar-icon">🔭</div>
          <div>
            <div class="pillar-title">Our Vision</div>
            <div class="pillar-desc">To build the most respected fitness community in the region — one that measures success in lives genuinely transformed, not just memberships sold.</div>
          </div>
        </div>
        <div class="pillar">
          <div class="pillar-icon">🤝</div>
          <div>
            <div class="pillar-title">Our Philosophy</div>
            <div class="pillar-desc">Every rep counts. Every session matters. We build disciplined athletes and healthy humans — with the patience to do it right, and the intensity to push you further than you thought possible.</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TRAINERS -->
<section id="trainers">
  <div class="section-label reveal">The Team</div>
  <h2 class="section-title reveal">COACHED BY<br>THE BEST</h2>
  <p class="section-sub reveal">Our trainers aren't just fit — they're certified, experienced, and committed to your individual progress. Every coach at Power Gym has been personally selected for their knowledge, their character, and their results.</p>
  <div class="trainers-grid">
    <div class="trainer-card reveal">
      <div class="trainer-photo">
        <div class="trainer-photo-placeholder">👤</div>
        <div class="trainer-photo-overlay"></div>
      </div>
      <div class="trainer-info">
        <div class="trainer-name">Head Coach</div>
        <div class="trainer-role">Strength & Conditioning</div>
        <div class="trainer-spec">8+ years of coaching experience. Specializes in strength programming, fat loss protocols, and building long-term athletic foundations.</div>
        <div class="trainer-tags">
          <span class="tag">Certified</span>
          <span class="tag">Strength</span>
          <span class="tag">Nutrition</span>
        </div>
      </div>
    </div>
    <div class="trainer-card reveal">
      <div class="trainer-photo">
        <div class="trainer-photo-placeholder">👤</div>
        <div class="trainer-photo-overlay"></div>
      </div>
      <div class="trainer-info">
        <div class="trainer-name">Personal Trainer</div>
        <div class="trainer-role">Fat Loss & Muscle Building</div>
        <div class="trainer-spec">Expert in body transformation — combining resistance training, metabolic conditioning, and individualized nutritional guidance.</div>
        <div class="trainer-tags">
          <span class="tag">PT Certified</span>
          <span class="tag">HIIT</span>
          <span class="tag">Cardio</span>
        </div>
      </div>
    </div>
    <div class="trainer-card reveal">
      <div class="trainer-photo">
        <div class="trainer-photo-placeholder">👤</div>
        <div class="trainer-photo-overlay"></div>
      </div>
      <div class="trainer-info">
        <div class="trainer-name">Fitness Specialist</div>
        <div class="trainer-role">Functional & Group Training</div>
        <div class="trainer-spec">Brings energy, expertise, and a deep understanding of movement science to every group class and functional training session.</div>
        <div class="trainer-tags">
          <span class="tag">Functional</span>
          <span class="tag">Yoga</span>
          <span class="tag">Group</span>
        </div>
      </div>
    </div>
    <div class="trainer-card reveal">
      <div class="trainer-photo">
        <div class="trainer-photo-placeholder">👤</div>
        <div class="trainer-photo-overlay"></div>
      </div>
      <div class="trainer-info">
        <div class="trainer-name">Cardio Coach</div>
        <div class="trainer-role">Endurance & Weight Management</div>
        <div class="trainer-spec">Dedicated to helping members achieve sustainable fitness through intelligent cardio programming and consistent lifestyle coaching.</div>
        <div class="trainer-tags">
          <span class="tag">Cardio</span>
          <span class="tag">Endurance</span>
          <span class="tag">Beginner</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TRANSFORMATION -->
<section id="transformation">
  <div class="transformation-layout">
    <div class="transform-content reveal-left">
      <div class="section-label">Results That Speak</div>
      <h2 class="section-title">REAL PEOPLE.<br>REAL CHANGE.</h2>
      <p class="section-sub">The numbers are just the surface. Behind every stat is a person who showed up consistently, trusted the process, and changed their life — right here at Power Gym Nawada.</p>
      <ul class="transform-points">
        <li>Members achieving fat loss goals in 60–90 days</li>
        <li>Beginners building confident, capable physiques</li>
        <li>Athletes improving performance and longevity</li>
        <li>Seniors reclaiming fitness and functional strength</li>
        <li>Youth building healthy lifelong habits</li>
      </ul>
      <div style="margin-top:2rem;">
        <a href="#join" class="btn-primary">Start Your Transformation →</a>
      </div>
    </div>
    <div class="big-stats reveal-right">
      <div class="big-stat">
        <div class="big-stat-num"><span id="t1">0</span><span>+</span></div>
        <div class="big-stat-label">Members</div>
      </div>
      <div class="big-stat">
        <div class="big-stat-num"><span id="t2">0</span></div>
        <div class="big-stat-label">Years Running</div>
      </div>
      <div class="big-stat">
        <div class="big-stat-num"><span id="t3">0</span><span>K+</span></div>
        <div class="big-stat-label">Sessions Coached</div>
      </div>
      <div class="big-stat">
        <div class="big-stat-num"><span id="t4">0</span><span>%</span></div>
        <div class="big-stat-label">Member Satisfaction</div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section id="testimonials">
  <div class="section-label reveal">Member Reviews</div>
  <h2 class="section-title reveal">WHAT OUR<br>COMMUNITY SAYS</h2>
  <p class="section-sub reveal">Real feedback from the people who train here every day. This is what Power Gym means to the people of Nawada.</p>
  <div class="testimonials-grid">
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">Power Gym completely changed how I see fitness. The trainers are exceptional — they actually care about your progress, not just showing up and counting reps. I lost 12kg in four months and feel stronger than ever.</p>
      <div class="testimonial-author">
        <div class="author-avatar">RK</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Ravi Kumar</div>
          <div class="author-meta">Member for 1 year · Nawada</div>
        </div>
      </div>
    </div>
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">I was a complete beginner and honestly intimidated. But the coaches here made me feel welcome from day one. The environment is clean, the equipment is top quality, and the team is incredibly knowledgeable.</p>
      <div class="testimonial-author">
        <div class="author-avatar">PS</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Priya Singh</div>
          <div class="author-meta">Member for 8 months · Nawada</div>
        </div>
      </div>
    </div>
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">Best gym in Nawada, no question. Eight years of operation shows — the place runs like a machine. Great atmosphere, serious trainers, and a community that genuinely motivates you to keep coming back.</p>
      <div class="testimonial-author">
        <div class="author-avatar">AM</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Ajay Mishra</div>
          <div class="author-meta">Member for 2 years · Nawada Road</div>
        </div>
      </div>
    </div>
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">The personal training sessions are worth every rupee. My trainer built a program around my specific goals and adjusted it as I progressed. I've seen more results in three months here than two years at my old gym.</p>
      <div class="testimonial-author">
        <div class="author-avatar">SV</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Suresh Verma</div>
          <div class="author-meta">Personal Training Member · Nawada</div>
        </div>
      </div>
    </div>
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">The group classes have been a game-changer for me. High energy, great instruction, and a crowd that makes every session feel alive. I actually look forward to coming in — that says it all.</p>
      <div class="testimonial-author">
        <div class="author-avatar">NP</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Neha Pandey</div>
          <div class="author-meta">Group Class Member · Nawada</div>
        </div>
      </div>
    </div>
    <div class="testimonial-card reveal">
      <div class="quote-mark">"</div>
      <p class="testimonial-text">Flexible timing, affordable plans, and genuine coaching make Power Gym stand out. The fact that they've been in Nawada for 8 years tells you everything — results keep people coming back and word spreading.</p>
      <div class="testimonial-author">
        <div class="author-avatar">DG</div>
        <div>
          <div class="stars">★★★★★</div>
          <div class="author-name">Deepak Gupta</div>
          <div class="author-meta">Member for 6 months · Nawada</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA BAND -->
<section id="join">
  <h2 class="cta-title">THE ONLY REP<br>THAT DOESN'T COUNT<br>IS THE ONE YOU<br>DIDN'T DO.</h2>
  <p class="cta-sub">Your transformation starts with one decision. Make it today.</p>
  <div class="cta-actions">
    <a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27d%20like%20to%20join%20Power%20Gym" target="_blank" class="btn-white">Join Now</a>
    <a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27d%20like%20to%20book%20a%20free%20trial" target="_blank" class="btn-outline-white">Book Free Trial</a>
    <a href="tel:+916324XXXXXX" class="btn-outline-white">📞 Call Now</a>
  </div>
</section>

<!-- INSTAGRAM -->
<section id="instagram">
  <div class="insta-header">
    <div>
      <div class="section-label reveal">Social</div>
      <h2 class="section-title reveal">LIFE AT<br>POWER GYM</h2>
    </div>
    <div class="reveal">
      <div class="insta-handle">📸 @powergym_nawada</div>
      <p style="font-size:0.85rem;color:var(--muted);margin-top:0.3rem;">Follow us for daily motivation, tips & member transformations</p>
    </div>
  </div>
  <div class="insta-grid reveal">
    <div class="insta-tile"><div class="insta-tile-inner">💪<span style="font-size:0.65rem;letter-spacing:1px;">STRENGTH</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">🏋️<span style="font-size:0.65rem;letter-spacing:1px;">TRAINING</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">🔥<span style="font-size:0.65rem;letter-spacing:1px;">RESULTS</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">⚡<span style="font-size:0.65rem;letter-spacing:1px;">ENERGY</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">🎯<span style="font-size:0.65rem;letter-spacing:1px;">FOCUS</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">🤝<span style="font-size:0.65rem;letter-spacing:1px;">COMMUNITY</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">🏃<span style="font-size:0.65rem;letter-spacing:1px;">CARDIO</span></div><div class="insta-overlay"></div></div>
    <div class="insta-tile"><div class="insta-tile-inner">✨<span style="font-size:0.65rem;letter-spacing:1px;">TRANSFORM</span></div><div class="insta-overlay"></div></div>
  </div>
  <div style="text-align:center;">
    <a href="https://www.instagram.com/powergym_nawada" target="_blank" class="insta-follow-btn">📸 Follow @powergym_nawada</a>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label reveal">Get In Touch</div>
  <h2 class="section-title reveal">VISIT US.<br>LET'S TALK.</h2>
  <div class="contact-grid" style="margin-top:3.5rem;">
    <div>
      <div class="contact-info reveal-left">
        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div>
            <div class="contact-label">Address</div>
            <div class="contact-value">Natraj Cinema Hall, Nawada Road,<br>Nawada, Bihar</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">📞</div>
          <div>
            <div class="contact-label">Phone</div>
            <div class="contact-value"><a href="tel:+916324XXXXXX">+91 6324 XXX XXX</a></div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">⏰</div>
          <div>
            <div class="contact-label">Hours</div>
            <div class="contact-value">Monday – Saturday: 5:00 AM – 9:00 PM<br>Sunday: 6:00 AM – 8:00 PM</div>
          </div>
        </div>
      </div>
      <div class="contact-actions reveal-left" style="margin-top:2rem;">
        <a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27m%20interested%20in%20Power%20Gym" target="_blank" class="btn-contact btn-wa">💬 WhatsApp Us</a>
        <a href="tel:+916324XXXXXX" class="btn-contact btn-call">📞 Call Now</a>
        <a href="https://www.google.com/maps/search/Power+Gym+Nawada+Road+Nawada+Bihar" target="_blank" class="btn-contact btn-dir">🗺️ Get Directions</a>
      </div>
      <div class="contact-form reveal-left">
        <div style="margin-bottom:1rem;margin-top:2.5rem;">
          <div class="section-label" style="margin-bottom:0.4rem;">Quick Enquiry</div>
          <p style="font-size:0.85rem;color:var(--muted);">Leave your details and we'll be in touch within the hour.</p>
        </div>
        <div class="form-row">
          <div class="form-field">
            <label>Full Name</label>
            <input type="text" placeholder="Your name">
          </div>
          <div class="form-field">
            <label>Phone</label>
            <input type="tel" placeholder="+91 XXXXX XXXXX">
          </div>
        </div>
        <div class="form-field">
          <label>Program of Interest</label>
          <select>
            <option value="">Select a program</option>
            <option>Weight Training</option>
            <option>Fat Loss</option>
            <option>Muscle Building</option>
            <option>Personal Training</option>
            <option>HIIT</option>
            <option>Yoga & Flexibility</option>
            <option>Beginner Program</option>
            <option>Other</option>
          </select>
        </div>
        <div class="form-field">
          <label>Message (Optional)</label>
          <textarea rows="3" placeholder="Tell us your goals or ask us anything…"></textarea>
        </div>
        <button class="form-submit" onclick="handleFormSubmit(event)">Send Enquiry →</button>
      </div>
    </div>
    <div class="reveal-right">
      <div class="map-container">
        <iframe
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3609.5!2d85.5448!3d24.8831!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2sPower+Gym+Nawada!5e0!3m2!1sen!2sin!4v1"
          width="100%" height="480" allowfullscreen="" loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          title="Power Gym Nawada Location">
        </iframe>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div>
      <div class="footer-logo">POWER<span>.</span>GYM</div>
      <p class="footer-desc">Nawada's most trusted fitness centre. Eight years of transforming lives through expert coaching, premium equipment, and a community built on results.</p>
      <div class="footer-socials">
        <a href="https://www.instagram.com/powergym_nawada" target="_blank" class="social-btn" aria-label="Instagram">📸</a>
        <a href="https://www.facebook.com/powergym.nawada" target="_blank" class="social-btn" aria-label="Facebook">📘</a>
        <a href="https://wa.me/91XXXXXXXXXX" target="_blank" class="social-btn" aria-label="WhatsApp">💬</a>
        <a href="https://www.justdial.com/Nawada/Power-Gym" target="_blank" class="social-btn" aria-label="Justdial">📋</a>
      </div>
    </div>
    <div>
      <div class="footer-col-title">Quick Links</div>
      <ul class="footer-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About Us</a></li>
        <li><a href="#programs">Programs</a></li>
        <li><a href="#trainers">Trainers</a></li>
        <li><a href="#testimonials">Reviews</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">Programs</div>
      <ul class="footer-links">
        <li><a href="#programs">Weight Training</a></li>
        <li><a href="#programs">Fat Loss</a></li>
        <li><a href="#programs">Muscle Building</a></li>
        <li><a href="#programs">Personal Training</a></li>
        <li><a href="#programs">HIIT</a></li>
        <li><a href="#programs">Yoga</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">Contact</div>
      <ul class="footer-links">
        <li><a href="tel:+916324XXXXXX">📞 +91 6324 XXX XXX</a></li>
        <li><a href="https://wa.me/91XXXXXXXXXX" target="_blank">💬 WhatsApp</a></li>
        <li>📍 Nawada Road, Nawada</li>
        <li>⏰ 5 AM – 9 PM Daily</li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="footer-bottom-left">© 2025 Power Gym Nawada. All rights reserved.</div>
    <div class="footer-bottom-right">
      <a href="#">Privacy Policy</a>
      <a href="#">Terms & Conditions</a>
    </div>
  </div>
</footer>

<!-- WHATSAPP FLOAT -->
<a href="https://wa.me/91XXXXXXXXXX?text=Hi%2C%20I%27m%20interested%20in%20joining%20Power%20Gym" target="_blank" class="wa-float" aria-label="Chat on WhatsApp">💬</a>

<script>
  /* ── HAMBURGER ── */
  const hamburger = document.getElementById('hamburger');
  const mobileMenu = document.getElementById('mobileMenu');
  hamburger.addEventListener('click', () => mobileMenu.classList.toggle('open'));
  hamburger.addEventListener('keypress', e => { if(e.key==='Enter') mobileMenu.classList.toggle('open'); });
  function closeMobile() { mobileMenu.classList.remove('open'); }

  /* ── SCROLL REVEAL ── */
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); }
    });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal, .reveal-left, .reveal-right').forEach(el => observer.observe(el));

  /* ── COUNT UP ── */
  function countUp(el, target, duration) {
    const start = performance.now();
    function update(time) {
      const progress = Math.min((time - start) / duration, 1);
      const ease = 1 - Math.pow(1 - progress, 3);
      el.textContent = Math.round(ease * target).toLocaleString();
      if (progress < 1) requestAnimationFrame(update);
    }
    requestAnimationFrame(update);
  }

  const statsObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        countUp(document.getElementById('s1'), 500, 2000);
        countUp(document.getElementById('s2'), 8, 1500);
        countUp(document.getElementById('s3'), 10, 1800);
        countUp(document.getElementById('s4'), 1000, 2200);
        statsObserver.disconnect();
      }
    });
  }, { threshold: 0.5 });
  statsObserver.observe(document.getElementById('s1').closest('.hero-stats'));

  const statsObserver2 = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        countUp(document.getElementById('t1'), 500, 2000);
        countUp(document.getElementById('t2'), 8, 1500);
        countUp(document.getElementById('t3'), 50, 2000);
        countUp(document.getElementById('t4'), 98, 1800);
        statsObserver2.disconnect();
      }
    });
  }, { threshold: 0.5 });
  const bigStatEl = document.getElementById('t1');
  if (bigStatEl) statsObserver2.observe(bigStatEl.closest('.big-stats'));

  /* ── NAV ACTIVE ── */
  window.addEventListener('scroll', () => {
    const nav = document.getElementById('navbar');
    nav.style.background = window.scrollY > 40
      ? 'rgba(10,10,10,0.97)'
      : 'rgba(10,10,10,0.85)';
  });

  /* ── FORM ── */
  function handleFormSubmit(e) {
    e.preventDefault();
    const btn = e.target;
    btn.textContent = '✓ Sent! We\'ll be in touch shortly.';
    btn.style.background = '#25D366';
    setTimeout(() => {
      btn.textContent = 'Send Enquiry →';
      btn.style.background = '';
    }, 4000);
  }
</script>
</body>
</html>
