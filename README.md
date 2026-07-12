[mohammed-fouad-portfolio-updated.html](https://github.com/user-attachments/files/29942806/mohammed-fouad-portfolio-updated.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Mohammed Fouad Hameed — Cinematographer & DP</title>
  <meta name="description" content="Mohammed Fouad Hameed — Iraqi cinematographer & Director of Photography specializing in cinematic commercials, automotive filmmaking, documentaries, and social media content. Festival-recognized work at Cannes and Red Sea IFF; campaigns for Toyota, Range Rover, Jaguar and Land Rover."/>
  <meta property="og:type" content="website"/>
  <meta property="og:title" content="Mohammed Fouad Hameed — Cinematographer & DP"/>
  <meta property="og:description" content="Iraqi cinematographer & DP — cinematic commercials, automotive filmmaking, documentaries. Festival work at Cannes and Red Sea IFF; campaigns for Toyota, Range Rover, Jaguar, Land Rover."/>
  <meta property="og:image" content="https://mohammedfouad.netlify.app/images/profile.jpg"/>
  <meta property="og:url" content="https://mohammedfouad.netlify.app/"/>
  <meta name="twitter:card" content="summary_large_image"/>
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' fill='%230A0A0A'/%3E%3Ctext x='32' y='40' font-family='Georgia,serif' font-size='24' fill='%23C9A96E' text-anchor='middle'%3EMFH%3C/text%3E%3C/svg%3E"/>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Amiri:ital,wght@0,400;0,700;1,400&family=IBM+Plex+Sans+Arabic:wght@300;400;500;600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
    :root {
      --gold: #C9A96E; --gold-light: #E8D5A3; --dark: #0A0A0A;
      --dark-2: #111111; --dark-3: #1A1A1A; --dark-4: #222222;
      --text: #E0D9CC; --text-muted: #8A8070; --text-dim: #756B5A;
    }
    html { scroll-behavior: smooth; }
    body { background: var(--dark); color: var(--text); font-family: 'Inter', sans-serif; font-weight: 300; line-height: 1.7; overflow-x: hidden; }
    body::before { content:''; position:fixed; inset:0; background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E"); pointer-events:none; z-index:9999; opacity:0.4; }

    /* NAV */
    nav { position:fixed; top:0; left:0; right:0; z-index:100; padding:24px 60px; display:flex; justify-content:space-between; align-items:center; background:linear-gradient(to bottom,rgba(10,10,10,0.95),transparent); transition:all .4s; }
    nav.scrolled { background:rgba(10,10,10,.97); padding:16px 60px; border-bottom:1px solid rgba(201,169,110,.1); }
    .nav-logo { font-family:'Cormorant Garamond',serif; font-size:20px; font-weight:600; letter-spacing:.12em; color:var(--gold); text-decoration:none; }
    .nav-links { display:flex; gap:36px; list-style:none; }
    .nav-links a { font-size:11px; letter-spacing:.2em; text-transform:uppercase; color:var(--text-muted); text-decoration:none; transition:color .3s; }
    .nav-links a:hover { color:var(--gold); }
    .nav-toggle { display:none; flex-direction:column; justify-content:center; gap:5px; width:32px; height:32px; background:none; border:none; cursor:pointer; padding:0; z-index:101; }
    .nav-toggle span { display:block; width:100%; height:1px; background:var(--gold); transition:transform .3s ease, opacity .3s ease; }
    .nav-toggle[aria-expanded="true"] span:nth-child(1) { transform:translateY(6px) rotate(45deg); }
    .nav-toggle[aria-expanded="true"] span:nth-child(2) { opacity:0; }
    .nav-toggle[aria-expanded="true"] span:nth-child(3) { transform:translateY(-6px) rotate(-45deg); }
    .lang-toggle { font-family:'Inter',sans-serif; font-size:10px; letter-spacing:.15em; text-transform:uppercase; color:var(--text-muted); background:transparent; border:1px solid var(--dark-4); padding:7px 14px; cursor:pointer; transition:all .3s; margin-inline-start:20px; }
    .lang-toggle:hover { border-color:var(--gold); color:var(--gold); }

    /* ARABIC MODE OVERRIDES */
    body.is-ar { font-family:'IBM Plex Sans Arabic','Inter',sans-serif; }
    body.is-ar, body.is-ar * { letter-spacing:0 !important; }
    body.is-ar .hero-name, body.is-ar .section-title, body.is-ar .exp-role,
    body.is-ar .project-name, body.is-ar .contact-tagline, body.is-ar .contact-email,
    body.is-ar .about-photo-placeholder, body.is-ar .section-num {
      font-family:'Amiri','Cormorant Garamond',serif;
    }
    body.is-ar .hero-bio, body.is-ar .about-text p, body.is-ar .exp-desc,
    body.is-ar .project-desc, body.is-ar .tag, body.is-ar .exp-company,
    body.is-ar .exp-period, body.is-ar .hero-label, body.is-ar .hero-title,
    body.is-ar .project-type, body.is-ar .nav-links a, body.is-ar .info-block label,
    body.is-ar .info-block a, body.is-ar .info-block span, body.is-ar .proj-link,
    body.is-ar footer p, body.is-ar .lang-toggle {
      font-family:'IBM Plex Sans Arabic','Inter',sans-serif;
    }
    body.is-ar .hero-bio, body.is-ar .about-text p, body.is-ar .exp-desc, body.is-ar .project-desc { line-height:1.9; }

    /* HERO */
    #hero { min-height:100vh; display:flex; flex-direction:column; justify-content:center; align-items:flex-start; padding:0 60px; position:relative; overflow:hidden; }
    .hero-bg { position:absolute; inset:0; background:radial-gradient(ellipse 80% 60% at 60% 40%,rgba(201,169,110,.06) 0%,transparent 60%),radial-gradient(ellipse 40% 40% at 20% 80%,rgba(201,169,110,.03) 0%,transparent 50%); }
    .hero-line { width:1px; height:80px; background:linear-gradient(to bottom,transparent,var(--gold)); margin-bottom:32px; animation:lineGrow 1.2s ease forwards; }
    @keyframes lineGrow { from{transform:scaleY(0);opacity:0} to{transform:scaleY(1);opacity:1} }
    .hero-label { font-size:11px; letter-spacing:.3em; text-transform:uppercase; color:var(--gold); margin-bottom:24px; opacity:0; animation:fadeUp .8s ease .3s forwards; }
    .hero-name { font-family:'Cormorant Garamond',serif; font-size:clamp(52px,7vw,96px); font-weight:300; line-height:1.05; margin-bottom:8px; opacity:0; animation:fadeUp .8s ease .5s forwards; }
    .hero-name em { font-style:italic; color:var(--gold-light); }
    .hero-name-ar { font-family:'Amiri','Cormorant Garamond',serif; font-size:clamp(22px,3vw,38px); font-weight:400; color:var(--text-muted); margin-bottom:32px; opacity:0; animation:fadeUp .8s ease .65s forwards; }
    .hero-title { font-size:13px; letter-spacing:.18em; text-transform:uppercase; color:var(--text-muted); margin-bottom:40px; opacity:0; animation:fadeUp .8s ease .8s forwards; }
    .hero-bio { max-width:520px; font-size:15px; color:var(--text-muted); line-height:1.8; margin-bottom:48px; opacity:0; animation:fadeUp .8s ease 1s forwards; }
    .hero-cta { display:flex; gap:20px; opacity:0; animation:fadeUp .8s ease 1.1s forwards; }
    .btn-primary { padding:14px 36px; background:transparent; border:1px solid var(--gold); color:var(--gold); font-family:'Inter',sans-serif; font-size:11px; letter-spacing:.2em; text-transform:uppercase; text-decoration:none; transition:all .3s; }
    .btn-primary:hover { background:var(--gold); color:var(--dark); }
    .btn-secondary { padding:14px 36px; background:transparent; border:1px solid var(--dark-4); color:var(--text-muted); font-family:'Inter',sans-serif; font-size:11px; letter-spacing:.2em; text-transform:uppercase; text-decoration:none; transition:all .3s; }
    .btn-secondary:hover { border-color:var(--text-muted); color:var(--text); }
    .hero-scroll { position:absolute; bottom:40px; right:60px; display:flex; flex-direction:column; align-items:center; gap:12px; opacity:0; animation:fadeIn 1s ease 1.5s forwards; }
    .hero-scroll span { font-size:10px; letter-spacing:.25em; text-transform:uppercase; color:var(--text-dim); writing-mode:vertical-rl; }
    .hero-scroll-line { width:1px; height:60px; background:linear-gradient(to bottom,var(--gold),transparent); animation:scrollPulse 2s ease-in-out infinite; }
    @keyframes scrollPulse { 0%,100%{opacity:.3} 50%{opacity:1} }
    @keyframes fadeUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }
    @keyframes fadeIn { from{opacity:0} to{opacity:1} }

    /* SECTIONS */
    section { padding:120px 60px; }
    .section-header { display:flex; align-items:center; gap:24px; margin-bottom:72px; }
    .section-num { font-family:'Cormorant Garamond',serif; font-size:13px; color:var(--gold); letter-spacing:.1em; }
    .section-line { width:60px; height:1px; background:var(--gold); opacity:.4; }
    .section-title { font-family:'Cormorant Garamond',serif; font-size:clamp(36px,4vw,56px); font-weight:300; }
    .section-title em { font-style:italic; color:var(--gold-light); }

    /* BRANDS */
    #brands { padding:56px 60px; text-align:center; border-top:1px solid rgba(255,255,255,.05); border-bottom:1px solid rgba(255,255,255,.05); }
    .brands-label { font-size:10px; letter-spacing:.3em; text-transform:uppercase; color:var(--text-dim); margin-bottom:28px; }
    .brands-strip { display:flex; justify-content:center; align-items:center; gap:22px; flex-wrap:wrap; }
    .brand-mark { font-family:'Cormorant Garamond',serif; font-size:clamp(15px,2vw,21px); letter-spacing:.08em; color:var(--text-muted); transition:color .3s; }
    .brand-mark:hover { color:var(--gold); }
    .brand-sep { color:var(--dark-4); font-size:13px; }
    body.is-ar .brands-label { font-family:'IBM Plex Sans Arabic','Inter',sans-serif; }

    /* ABOUT */
    #about { background:var(--dark-2); }
    .about-grid { display:grid; grid-template-columns:1fr 1fr; gap:80px; align-items:start; }
    .about-photo { position:relative; overflow:hidden; aspect-ratio:4/5; }
    .about-photo img { width:100%; height:100%; object-fit:cover; object-position:center top; filter:grayscale(15%); transition:filter .5s; }
    .about-photo:hover img { filter:grayscale(0%); }
    .about-photo::after { content:''; position:absolute; inset:0; border:1px solid rgba(201,169,110,.15); pointer-events:none; }
    .about-photo-placeholder { width:100%; height:100%; background:linear-gradient(135deg,#1a1a14 0%,#2a2518 100%); display:flex; align-items:center; justify-content:center; font-family:'Cormorant Garamond',serif; font-size:48px; color:rgba(201,169,110,.2); }
    .about-right { display:flex; flex-direction:column; gap:32px; }
    .about-text p { font-size:15px; color:var(--text-muted); margin-bottom:18px; line-height:1.85; }
    .about-text p strong { color:var(--text); font-weight:400; }
    .info-block label { display:block; font-size:10px; letter-spacing:.25em; text-transform:uppercase; color:var(--text-dim); margin-bottom:8px; }
    .info-block a, .info-block span { font-size:14px; color:var(--text-muted); text-decoration:none; transition:color .3s; display:block; }
    .info-block a:hover { color:var(--gold); }
    .social-links { display:flex; gap:10px; flex-wrap:wrap; margin-top:4px; }
    .social-link { display:inline-flex; align-items:center; gap:6px; padding:8px 14px; border:1px solid var(--dark-4); font-size:10px; letter-spacing:.15em; text-transform:uppercase; color:var(--text-muted); text-decoration:none; transition:all .3s; }
    .social-link:hover { border-color:var(--gold); color:var(--gold); }

    /* EXPERIENCE */
    #experience { background:var(--dark); }
    .exp-item { display:grid; grid-template-columns:200px 1fr; gap:40px; padding:48px 0; border-bottom:1px solid rgba(255,255,255,.05); position:relative; transition:background .3s; }
    .exp-item::before { content:''; position:absolute; left:-60px; top:0; bottom:0; width:2px; background:transparent; transition:background .3s; }
    .exp-item:hover::before { background:var(--gold); }
    .exp-company { font-size:11px; letter-spacing:.2em; text-transform:uppercase; color:var(--gold); margin-bottom:8px; }
    .exp-period { font-size:12px; color:var(--text-dim); }
    .exp-role { font-family:'Cormorant Garamond',serif; font-size:clamp(22px,3vw,28px); margin-bottom:16px; line-height:1.2; }
    .exp-desc { font-size:14px; color:var(--text-muted); line-height:1.8; }
    .exp-tags { display:flex; gap:8px; flex-wrap:wrap; margin-top:16px; }
    .tag { padding:4px 12px; border:1px solid var(--dark-4); font-size:10px; letter-spacing:.15em; text-transform:uppercase; color:var(--text-dim); }
    .exp-timeline { display:flex; flex-direction:column; gap:22px; margin-top:22px; }
    .exp-timeline-item { display:grid; grid-template-columns:44px 1fr; gap:16px; }
    .exp-timeline-year { font-family:'Cormorant Garamond',serif; font-size:13px; color:var(--gold); letter-spacing:.05em; padding-top:1px; }
    .exp-timeline-item strong { display:block; font-size:12px; letter-spacing:.12em; text-transform:uppercase; color:var(--text); font-weight:400; margin-bottom:6px; }
    .exp-timeline-item p { font-size:14px; color:var(--text-muted); line-height:1.8; }
    body.is-ar .exp-timeline-item strong { font-family:'IBM Plex Sans Arabic','Inter',sans-serif; letter-spacing:0; }
    body.is-ar .exp-timeline-year { font-family:'Amiri','Cormorant Garamond',serif; }

    /* PROJECTS */
    #projects { background:var(--dark-2); }
    .project-filters { display:flex; gap:10px; flex-wrap:wrap; margin-bottom:48px; }
    .filter-btn { font-family:'Inter',sans-serif; font-size:10px; letter-spacing:.15em; text-transform:uppercase; color:var(--text-muted); background:transparent; border:1px solid var(--dark-4); padding:9px 18px; cursor:pointer; transition:all .3s; }
    .filter-btn:hover { border-color:var(--gold); color:var(--gold); }
    .filter-btn.active { background:var(--gold); border-color:var(--gold); color:var(--dark); }
    body.is-ar .filter-btn { font-family:'IBM Plex Sans Arabic','Inter',sans-serif; }
    .project-card.filtered-out { display:none; }
    .projects-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:0; }
    .project-card { background:var(--dark-2); position:relative; overflow:hidden; transition:background .4s; cursor:default; display:flex; flex-direction:column; border-right:1px solid rgba(255,255,255,.06); border-bottom:1px solid rgba(255,255,255,.06); }
    .project-card:hover { background:var(--dark-3); }
    .project-img { width:100%; aspect-ratio:16/9; overflow:hidden; position:relative; background:var(--dark-3); }
    .project-img img { width:100%; height:100%; object-fit:cover; transition:transform .6s ease, filter .4s; filter:brightness(.85); }
    .project-card:hover .project-img img { transform:scale(1.04); filter:brightness(1); }
    .project-img-placeholder { width:100%; height:100%; display:flex; align-items:center; justify-content:center; }
    .project-img-overlay { position:absolute; inset:0; background:linear-gradient(to bottom,transparent 40%,rgba(0,0,0,.7) 100%); }
    .project-badges-over { position:absolute; top:12px; left:12px; display:flex; gap:6px; flex-wrap:wrap; z-index:2; }
    .badge-fest { padding:4px 10px; background:rgba(0,0,0,.75); border:1px solid var(--gold); font-size:9px; letter-spacing:.15em; text-transform:uppercase; color:var(--gold); backdrop-filter:blur(4px); }
    .project-body { padding:28px 28px 32px; flex:1; display:flex; flex-direction:column; }
    .project-type { font-size:10px; letter-spacing:.25em; text-transform:uppercase; color:var(--gold); margin-bottom:10px; }
    .project-name { font-family:'Cormorant Garamond',serif; font-size:24px; font-weight:400; margin-bottom:10px; line-height:1.25; }
    .project-name-ar { font-family:'Amiri','Cormorant Garamond',serif; font-size:17px; color:var(--text-muted); margin-bottom:12px; font-style:italic; }
    .project-name[lang="ar"], .project-name [lang="ar"] { font-family:'Amiri','Cormorant Garamond',serif; font-style:normal; letter-spacing:normal; }
    .project-desc { font-size:13px; color:var(--text-dim); line-height:1.75; flex:1; }
    .project-links { display:flex; gap:8px; flex-wrap:wrap; margin-top:20px; }
    .proj-link { padding:7px 14px; border:1px solid var(--dark-4); font-size:10px; letter-spacing:.15em; text-transform:uppercase; color:var(--text-muted); text-decoration:none; transition:all .3s; display:inline-flex; align-items:center; gap:6px; }
    .proj-link:hover { border-color:var(--gold); color:var(--gold); }
    .yt-link { border-color:rgba(255,60,60,.25); color:#ff6b6b; }
    .yt-link:hover { border-color:#ff4444; color:#ff4444; background:rgba(255,60,60,.08); }
    .ig-link { border-color:rgba(193,53,132,.3); color:#c13584; }
    .ig-link:hover { border-color:#e1306c; color:#e1306c; background:rgba(193,53,132,.08); }
    .proj-link svg { width:10px; height:10px; }
    .project-num-bg { position:absolute; bottom:-10px; right:16px; font-family:'Cormorant Garamond',serif; font-size:80px; font-weight:300; color:rgba(201,169,110,.06); line-height:1; pointer-events:none; transition:color .4s; }
    .project-card:hover .project-num-bg { color:rgba(201,169,110,.1); }

    /* MID CTA */
    #cta-mid { background:var(--dark); text-align:center; padding:100px 60px; border-top:1px solid rgba(255,255,255,.05); }
    .cta-mid-text { font-family:'Cormorant Garamond',serif; font-size:clamp(26px,4vw,44px); font-weight:300; color:var(--text); margin-bottom:36px; line-height:1.3; }
    body.is-ar .cta-mid-text { font-family:'Amiri','Cormorant Garamond',serif; }

    /* CONTACT */
    #contact { background:var(--dark); text-align:center; }
    .contact-inner { max-width:600px; margin:0 auto; }
    .contact-inner .section-header { justify-content:center; }
    .contact-tagline { font-family:'Cormorant Garamond',serif; font-size:clamp(26px,3.5vw,44px); font-weight:300; font-style:italic; color:var(--text-muted); margin-bottom:48px; line-height:1.3; }
    .contact-email { display:inline-block; font-family:'Cormorant Garamond',serif; font-size:clamp(20px,2.5vw,32px); color:var(--gold); text-decoration:none; border-bottom:1px solid rgba(201,169,110,.3); padding-bottom:4px; transition:all .3s; margin-bottom:16px; }
    .contact-email:hover { color:var(--gold-light); border-color:var(--gold); }
    .contact-phone { display:block; font-size:15px; color:var(--text-muted); margin-bottom:48px; }
    .contact-socials { display:flex; justify-content:center; gap:12px; flex-wrap:wrap; }
    .contact-or { font-size:11px; letter-spacing:.2em; text-transform:uppercase; color:var(--text-dim); margin-bottom:16px; }

    /* CONTACT FORM */
    .contact-form { text-align:start; margin:0 auto 56px; max-width:520px; display:flex; flex-direction:column; gap:20px; }
    .form-row { display:grid; grid-template-columns:1fr 1fr; gap:20px; }
    .form-group { display:flex; flex-direction:column; gap:8px; }
    .form-group label { font-size:10px; letter-spacing:.2em; text-transform:uppercase; color:var(--text-dim); }
    .form-group input, .form-group select, .form-group textarea {
      background:var(--dark-2); border:1px solid var(--dark-4); color:var(--text);
      font-family:'Inter',sans-serif; font-weight:300; font-size:14px; padding:12px 14px; transition:border-color .3s; width:100%;
    }
    body.is-ar .form-group label, body.is-ar .form-group input, body.is-ar .form-group select, body.is-ar .form-group textarea {
      font-family:'IBM Plex Sans Arabic','Inter',sans-serif;
    }
    .form-group input:focus, .form-group select:focus, .form-group textarea:focus { outline:none; border-color:var(--gold); }
    .form-group textarea { resize:vertical; }
    .form-group select { cursor:pointer; }
    .contact-form button[type="submit"] { align-self:flex-start; margin-top:4px; border:1px solid var(--gold); background:transparent; cursor:pointer; }
    .form-status { font-size:12px; color:var(--gold); min-height:16px; }
    @media(max-width:600px){ .form-row{ grid-template-columns:1fr; } }

    /* FOOTER */
    footer { padding:32px 60px; background:var(--dark); border-top:1px solid rgba(255,255,255,.05); display:flex; justify-content:space-between; align-items:center; }
    footer p { font-size:11px; color:var(--text-dim); letter-spacing:.1em; }
    .footer-logo { font-family:'Cormorant Garamond',serif; font-size:16px; color:var(--gold); }

    /* REVEAL */
    .reveal { opacity:0; transform:translateY(30px); transition:opacity .8s ease, transform .8s ease; }
    .reveal.visible { opacity:1; transform:translateY(0); }

    /* CURSOR */
    .cursor { position:fixed; width:6px; height:6px; background:var(--gold); border-radius:50%; pointer-events:none; z-index:9998; transform:translate(-50%,-50%); transition:width .2s,height .2s; }
    .cursor-ring { position:fixed; width:32px; height:32px; border:1px solid rgba(201,169,110,.4); border-radius:50%; pointer-events:none; z-index:9997; transform:translate(-50%,-50%); transition:width .4s,height .4s,border-color .3s; }

    /* PROJECT GRADIENTS (placeholders) */
    .pg-01 { background:linear-gradient(135deg,#12100e,#1e1a12); }
    .pg-02 { background:linear-gradient(135deg,#0d1a0d,#1a2a14); }
    .pg-03 { background:linear-gradient(135deg,#0e0e12,#18141a); }
    .pg-04 { background:linear-gradient(135deg,#14100a,#2a1e0a); }
    .pg-05 { background:linear-gradient(135deg,#0a0e14,#101828); }
    .pg-06 { background:linear-gradient(135deg,#14080a,#2a1012); }
    .pg-07 { background:linear-gradient(135deg,#0a0a0e,#14122a); }
    .pg-08 { background:linear-gradient(135deg,#0c0c0a,#1e1c10); }
    .pg-09 { background:linear-gradient(135deg,#100a0a,#281412); }
    .pg-10 { background:linear-gradient(135deg,#0a0e0a,#0e1e0e); }
    .pg-bt { background:linear-gradient(135deg,#1a1408,#2e2010); }
    .pg-17 { background:linear-gradient(135deg,#0a0a14,#141420); }
    .pg-11 { background:linear-gradient(135deg,#080a0e,#10141e); }
    .pg-12 { background:linear-gradient(135deg,#0e0a08,#1e1410); }
    .pg-13 { background:linear-gradient(135deg,#080e08,#0e1e0e); }
    .pg-14 { background:linear-gradient(135deg,#0e0a04,#1c1408); }
    .pg-15 { background:linear-gradient(135deg,#060a10,#0c1020); }
    .pg-18 { background:linear-gradient(135deg,#100c08,#221a0c); }
    .pg-19 { background:linear-gradient(135deg,#0c0e08,#1a2010); }
    .pg-20 { background:linear-gradient(135deg,#0a0c10,#141c24); }
    .pg-21 { background:linear-gradient(135deg,#0c0c0e,#1c1a20); }

    /* RESPONSIVE */
    @media(max-width:900px){
      nav{padding:20px 30px;} nav.scrolled{padding:14px 30px;}
      .nav-toggle{display:flex;}
      .nav-links{
        display:flex; flex-direction:column; gap:0; position:fixed; inset:0 0 0 auto; width:min(78vw,320px);
        background:var(--dark-2); padding:100px 32px 32px; box-shadow:-20px 0 40px rgba(0,0,0,.4);
        transform:translateX(100%); transition:transform .35s ease; z-index:99;
      }
      .nav-links.open{ transform:translateX(0); }
      .nav-links li{ border-bottom:1px solid rgba(255,255,255,.06); }
      .nav-links a{ display:block; padding:18px 0; font-size:12px; }
      #hero,section{padding-left:30px;padding-right:30px;}
      .about-grid{grid-template-columns:1fr;gap:40px;}
      .projects-grid{grid-template-columns:1fr 1fr;}
      .exp-item{grid-template-columns:1fr;gap:16px;}
      footer{flex-direction:column;gap:12px;text-align:center;}
      .hero-scroll{right:30px;}
    }
    @media(max-width:600px){
      .projects-grid{grid-template-columns:1fr;}
      .hero-cta{flex-direction:column;}
      .project-body{padding:20px 20px 24px;}
    }
  </style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav id="navbar">
  <a href="#hero" class="nav-logo">MFH</a>
  <ul class="nav-links" id="navLinks">
    <li><a href="#about" data-ar="نبذة عني">About</a></li>
    <li><a href="#experience" data-ar="الخبرة العملية">Experience</a></li>
    <li><a href="#projects" data-ar="الأعمال">Projects</a></li>
    <li><a href="#contact" data-ar="تواصل">Contact</a></li>
  </ul>
  <button class="lang-toggle" type="button">عربي</button>
  <button class="nav-toggle" id="navToggle" aria-label="Open menu" aria-expanded="false" aria-controls="navLinks">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-line"></div>
  <p class="hero-label" data-ar="مدير تصوير سينمائي">Cinematographer &amp; Director of Photography</p>
  <h1 class="hero-name">Mohammed <em>Fouad</em><br>Hameed</h1>
  <p class="hero-name-ar" lang="ar">محمد فؤاد حميد</p>
  <p class="hero-title" data-ar="منتج فيديو ومبدع بصري · العراق">Creative Video Producer &amp; Visual Storyteller · Iraq</p>
  <p class="hero-bio" data-ar="مصور سينمائي عراقي متخصص في الإعلانات السينمائية، تصوير السيارات، الأفلام الوثائقية، ومحتوى السوشيال ميديا الحديث — يجمع بين السرد العاطفي والصورة السينمائية والتنفيذ الإنتاجي العملي.">An Iraqi cinematographer specializing in cinematic commercials, automotive filmmaking, documentaries, and modern social media content — combining emotional storytelling with cinematic visuals and practical production execution.</p>
  <div class="hero-cta">
    <a href="#projects" class="btn-primary" data-ar="شاهد أعمالي">View Projects</a>
    <a href="#contact" class="btn-secondary" data-ar="تواصل معي">Get in Touch</a>
  </div>
  <div class="hero-scroll">
    <div class="hero-scroll-line"></div>
    <span data-ar="مرر للأسفل">Scroll</span>
  </div>
</section>

<!-- BRANDS -->
<section id="brands">
  <p class="brands-label reveal" data-ar="خبرة عملية لدى">Experience at</p>
  <div class="brands-strip reveal">
    <span class="brand-mark">SARDAR GROUP</span>
    <span class="brand-sep">/</span>
    <span class="brand-mark">IRIS</span>
    <span class="brand-sep">/</span>
    <span class="brand-mark">BAGHDAD FILM INSTITUTE</span>
    <span class="brand-sep">/</span>
    <span class="brand-mark">ROLA PRODUCTION</span>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-header reveal">
    <span class="section-num">01</span>
    <span class="section-line"></span>
    <h2 class="section-title" data-ar="نبذة <em>عني</em>">About <em>Me</em></h2>
  </div>
  <div class="about-grid">
    <div class="about-photo reveal">
      <img src="images/profile.jpg" alt="Mohammed Fouad Hameed"
           onerror="this.style.display='none';this.nextElementSibling.style.display='flex'"/>
      <div class="about-photo-placeholder" style="display:none">MFH</div>
    </div>
    <div class="about-right reveal">
      <div class="about-text">
        <p data-ar="أنا مصور سينمائي عراقي وحكواتي بصري شغفي ترجمة العاطفة إلى صورة. عملي يقع في تقاطع <strong>التقنية السينمائية</strong> و<strong>السرد الأصيل</strong> — عبر الأفلام الوثائقية، الأغاني المصورة، حملات السيارات الفاخرة، ومحتوى السوشيال ميديا.">I am an Iraqi cinematographer and visual storyteller with a passion for translating emotion into frame. My work lives at the intersection of <strong>cinematic technique</strong> and <strong>authentic narrative</strong> — across documentary films, music videos, prestige automotive campaigns, and social media content.</p>
        <p data-ar="من إنتاجات مشتركة دولية عُرضت وحصدت تقديراً في مهرجانات كبرى مثل <strong>مهرجان كان السينمائي</strong>، <strong>مهرجان البحر الأحمر السينمائي الدولي</strong>، ومهرجانات إقليمية عبر أوروبا والشرق الأوسط، إلى حملات حائزة على جوائز لـ<strong>تويوتا، رنج روفر، جاكوار</strong> و<strong>لاند روفر</strong> — كل مشروع أتعامل معه بملكية إبداعية كاملة، من الفكرة إلى النسخة النهائية.">From international co-productions screened and recognized at major film festivals including the <strong>Cannes Film Festival</strong>, <strong>Red Sea International Film Festival</strong>, and regional festivals across Europe and the Middle East, to award-winning campaigns for <strong>Toyota, Range Rover, Jaguar</strong> and <strong>Land Rover</strong> — each project is approached with full creative ownership, from concept through final cut.</p>
        <p data-ar="أحمل عقلية إنتاج متكاملة: <strong>تطوير الفكرة، الستوري بورد، التصوير السينمائي، الإخراج، والمونتاج</strong> — لضمان بقاء الرؤية الإبداعية والتنفيذ متناغمين من أول لقطة إلى الصورة الأخيرة.">I bring a complete production mindset: <strong>concept development, storyboarding, cinematography, directing, and editing</strong> — ensuring the creative vision and execution remain aligned from the first frame to the final image.</p>
      </div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:24px;padding:24px 0;border-top:1px solid rgba(201,169,110,.1);border-bottom:1px solid rgba(201,169,110,.1);margin-bottom:8px">
        <div>
          <p style="font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:300;color:var(--gold);line-height:1">400+</p>
          <p style="font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--text-dim);margin-top:4px" data-ar="فيديو">Videos</p>
        </div>
        <div>
          <p style="font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:300;color:var(--gold);line-height:1">22+</p>
          <p style="font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--text-dim);margin-top:4px" data-ar="مشروع">Projects</p>
        </div>
        <div>
          <p style="font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:300;color:var(--gold);line-height:1">4</p>
          <p style="font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--text-dim);margin-top:4px" data-ar="مهرجان سينمائي">Film Festivals</p>
        </div>
        <div>
          <p style="font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:300;color:var(--gold);line-height:1">6+</p>
          <p style="font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--text-dim);margin-top:4px" data-ar="سنوات خبرة">Years</p>
        </div>
      </div>
      <div class="info-block">
        <label data-ar="البريد الإلكتروني">Email</label>
        <a href="mailto:m0hammedfouad@hotmail.com">m0hammedfouad@hotmail.com</a>
      </div>
      <div class="info-block">
        <label data-ar="الهاتف">Phone</label>
        <span>+964 783 043 9952</span>
      </div>
      <div class="info-block">
        <label data-ar="مقيم في">Based in</label>
        <span data-ar="العراق">Iraq</span>
      </div>
      <div class="info-block">
        <label data-ar="تواصل">Connect</label>
        <div class="social-links">
          <a href="https://www.instagram.com/m0hammedfouad" target="_blank" class="social-link">Instagram</a>
          <a href="https://vimeo.com/mohammedfouad" target="_blank" class="social-link">Vimeo</a>
          <a href="https://www.youtube.com/@m0hammedfouad13" target="_blank" class="social-link">YouTube</a>
          <a href="https://www.linkedin.com/in/mohammed-fouad-544519326" target="_blank" class="social-link">LinkedIn</a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-header reveal">
    <span class="section-num">02</span>
    <span class="section-line"></span>
    <h2 class="section-title" data-ar="الخبرة <em>العملية</em>">Work <em>Experience</em></h2>
  </div>
  <div>
    <div class="exp-item reveal">
      <div>
        <p class="exp-company">Sardar Group</p>
        <p class="exp-period" data-ar="2023 · حتى الآن">2023 · Present</p>
      </div>
      <div>
        <h3 class="exp-role" data-ar="مدير إعلام وتسويق<br>ومشاريع — وسط وجنوب العراق">Media, Marketing &<br>Projects Manager — Central &amp; South Iraq</h3>
        <p class="exp-desc" data-ar="مجموعة سردار من أبرز مجموعات السيارات في الشرق الأوسط — تمثّل تويوتا، لكزس، هينو، جاكوار، لاند روفر، رنج روفر، ديفندر، وبولاريس عبر شركاتها التابعة: SAS للخدمات السيارات (تويوتا العراق)، وكالة سردار التجارية (JLR)، سردار للمكائن، TAO Auto، مجموعة آل سردار، بهوتة، وهياكل.">Sardar Group is one of the leading automotive groups in the Middle East — representing Toyota, Lexus, Hino, Jaguar, Land Rover, Range Rover, Defender, and Polaris through its subsidiaries: SAS Automotive Services (Toyota Iraq), Sardar Trading Agency (JLR), Sardar Machinery, TAO Auto, Al-Sardar Group, Behawta, and Hayakal.</p>
        <div class="exp-timeline">
          <div class="exp-timeline-item">
            <span class="exp-timeline-year" data-ar="سنة ١">Y1</span>
            <div>
              <strong data-ar="الإعلام والعلاقات العامة">Media &amp; Public Relations</strong>
              <p data-ar="أنتجت نحو 12 برنامجاً و123 فيديو تعليمي وتوعوي عُرضت على شاشات كل شركات المجموعة، وقدت برنامج «منت» — توعية غير مباشرة بالعلامة التجارية عبر السوشيال ميديا.">Produced ~12 programs and ~123 educational/awareness videos broadcast across all group companies; led the <em>Mint</em> show — an indirect brand-awareness social series.</p>
            </div>
          </div>
          <div class="exp-timeline-item">
            <span class="exp-timeline-year" data-ar="سنة ٢">Y2</span>
            <div>
              <strong data-ar="قسم التسويق — مدير تصوير المجموعة">Marketing — Group Cinematographer</strong>
              <p data-ar="أدرت كل المحتوى المرئي لكل الشركات، من الفكرة والسكريبت حتى التسليم: سوشيال ميديا، إعلانات تلفزيونية، أفلام وثائقية، وتغطية فعاليات لكل البراندات.">Ran all video content for every company, from concept and script to delivery: social media, TVCs, documentary films, and event coverage across all brands.</p>
            </div>
          </div>
          <div class="exp-timeline-item">
            <span class="exp-timeline-year" data-ar="سنة ٣">Y3</span>
            <div>
              <strong data-ar="التسويق · وسط وجنوب العراق">Marketing · Central &amp; South Iraq</strong>
              <p data-ar="ترقّيت لمسؤولية كاملة عن إنتاج المحتوى بوسط وجنوب العراق — تصوير سينمائي، كتابة سيناريو، عروض تقديمية، إدارة إنتاج، وقيادة فريق.">Promoted to full responsibility for content production across Central &amp; Southern Iraq — cinematography, scriptwriting, presentations, production management, and team leadership.</p>
            </div>
          </div>
        </div>
        <div class="exp-tags"><span class="tag" data-ar="إعلام وعلاقات عامة">Media &amp; PR</span><span class="tag" data-ar="تسويق">Marketing</span><span class="tag" data-ar="+400 فيديو">400+ Videos</span><span class="tag" data-ar="12 برنامج">12 Programs</span><span class="tag" data-ar="تويوتا العراق">Toyota Iraq</span><span class="tag" data-ar="جاكوار · لاند روفر">Jaguar · Land Rover</span><span class="tag" data-ar="إعلانات · وثائقي">TVC · Documentary</span><span class="tag" data-ar="إدارة فريق">Team Management</span></div>
      </div>
    </div>
    <div class="exp-item reveal">
      <div>
        <p class="exp-company">Iris</p>
        <p class="exp-period" data-ar="2025 · حتى الآن">2025 · Present</p>
      </div>
      <div>
        <h3 class="exp-role" data-ar="مدير تنفيذي">Executive Director</h3>
        <p class="exp-desc" data-ar="انضممت لبناء الشركة من الصفر — هيكلة النظام الداخلي، تحديد الإطار التنظيمي، تكوين الفريق، وصياغة عقود الموظفين وخطط التطوير. وضعت سياسات الحضور، حددت الأدوار والمسؤوليات، وبنيت سير عمل تشغيلي كامل. شملت مسؤولياتي إدارة المشاريع، إدارة الموظفين وتوزيع المهام، علاقات العملاء، وحل كل القضايا التشغيلية المتعلقة بالشركة.">Brought on to build the company from the ground up — structuring the internal system, defining the organizational framework, forming the team, and drafting employee contracts and development plans. Established attendance policies, defined roles and responsibilities, and created a full operational workflow. Responsibilities included project management, staff management and task delegation, client relations, and resolving all company-related operational issues.</p>
        <div class="exp-tags"><span class="tag" data-ar="بناء شركة">Company Building</span><span class="tag" data-ar="تكوين فريق">Team Formation</span><span class="tag" data-ar="إدارة مشاريع">Project Management</span><span class="tag" data-ar="علاقات عملاء">Client Relations</span><span class="tag" data-ar="عمليات">Operations</span><span class="tag" data-ar="موارد بشرية وعقود">HR & Contracts</span></div>
      </div>
    </div>

    <div class="exp-item reveal">
      <div>
        <p class="exp-company">Baghdad Film Institute</p>
        <p class="exp-period" data-ar="2022 · حتى الآن">2022 · Present</p>
      </div>
      <div>
        <h3 class="exp-role" data-ar="مدير مشاريع">Director of Projects</h3>
        <p class="exp-desc" data-ar="شاركت منذ مرحلة تأسيس المعهد — ساهمت في بنائه وهيكله المبكر. أدرت كل أنشطة المعهد بما فيها تنظيم وإدارة الفعاليات، تنسيق المشاركة بالمهرجانات السينمائية الدولية، والإشراف على إنتاجات ومشاريع المعهد نفسه.">Involved from the founding stage of the institute — contributing to its establishment and early structure. Managed all institute activities including organizing and running events, coordinating participation in international film festivals, and overseeing the institute's own productions and projects.</p>
        <div class="exp-tags"><span class="tag" data-ar="مرحلة التأسيس">Founding Stage</span><span class="tag" data-ar="إدارة فعاليات">Events Management</span><span class="tag" data-ar="مهرجانات سينمائية">Film Festivals</span><span class="tag" data-ar="إنتاجات">Productions</span><span class="tag" data-ar="مشاركة دولية">International Participation</span></div>
      </div>
    </div>

    <div class="exp-item reveal">
      <div>
        <p class="exp-company">Rola Production</p>
        <p class="exp-period" data-ar="2020 · حتى الآن">2020 · Present</p>
      </div>
      <div>
        <h3 class="exp-role" data-ar="مدير تصوير<br>ومدير مشاريع">Cinematographer &<br>Projects Manager</h3>
        <p class="exp-desc" data-ar="تعاون واسع ومتنوع عبر أدوار وإنتاجات متعددة:<br><br>
        · <strong>Immortals</strong> — مساعد كاميرا أول بإنتاج مشترك عراقي-سويسري مع Filmgerberei GmbH (فائز Raindance 2025)<br>
        · <strong>الأرض تبكي، والمياه دموع</strong> — مدير تصوير (مهرجان البحر الأحمر السينمائي الدولي 2022)<br>
        · <strong>3 إنتاجات إعلانية</strong> — مدير مشاريع، الإشراف على خطوط الإنتاج الكاملة<br>
        · <strong>مهمة خاصة — فنجان الدم</strong> — مصور على إنتاج قناة العربية<br>
        · <strong>تكسي بغداد</strong> — مساعد كاميرا أول ومدير عمليات الإنتاج<br>
        · <strong>إنتاج فعاليات</strong> — مشرف على فعاليات وإنتاجات الشركة">A broad and evolving collaboration across multiple roles and productions:<br><br>
        · <strong>Immortals</strong> — 1st AC on Iraqi–Swiss co-production with Filmgerberei GmbH (Raindance Winner 2025)<br>
        · <strong>Earth Is Weeping, Its Water Are Tears</strong> — Director of Photography (Red Sea International Film Festival 2022)<br>
        · <strong>3 TVC Productions</strong> — Projects Manager, overseeing full production pipelines<br>
        · <strong>مهمة خاصة — فنجان الدم</strong> — Cinematographer on Al-Arabiya TV production<br>
        · <strong>تكسي بغداد</strong> — 1st AC &amp; Production Operations Manager<br>
        · <strong>Events Production</strong> — Supervisor on company events and productions</p>
        <div class="exp-tags"><span class="tag" data-ar="مدير مشاريع">Projects Manager</span><span class="tag" data-ar="مصور">Cinematographer</span><span class="tag" data-ar="إعلانات">TVC</span><span class="tag" data-ar="قناة العربية">Al-Arabiya TV</span><span class="tag" data-ar="وثائقي">Documentary</span><span class="tag" data-ar="فعاليات">Events</span><span class="tag" data-ar="إنتاج مشترك سويسري">Swiss Co-Production</span></div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header reveal">
    <span class="section-num">03</span>
    <span class="section-line"></span>
    <h2 class="section-title" data-ar="أبرز <em>الأعمال</em>">Selected <em>Projects</em></h2>
  </div>
  <div class="project-filters reveal" id="projectFilters">
    <button class="filter-btn active" data-filter="all" data-ar="الكل">All</button>
    <button class="filter-btn" data-filter="films" data-ar="أفلام">Films</button>
    <button class="filter-btn" data-filter="tvc" data-ar="إعلانات">TVCs</button>
    <button class="filter-btn" data-filter="social" data-ar="سوشيال ميديا">Social Media</button>
    <button class="filter-btn" data-filter="music" data-ar="أغاني مصورة">Music Videos</button>
  </div>
  <div class="projects-grid" id="projectsGrid">

    <!-- 01 IMMORTALS -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/q0kZMPN6dfo/hqdefault.jpg" alt="Immortals" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-01')"/>
        <div class="project-img-overlay"></div>
        <div class="project-badges-over">
          <span class="badge-fest" data-ar="عرض سينمائي ألماني 2026">German Cinema Release 2026</span>
        </div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي سينمائي · مساعد كاميرا أول">Cinema Documentary · 1st Assistant Camera</p>
        <h3 class="project-name">Immortals</h3>
        <p class="project-desc" data-ar="فيلم وثائقي سينمائي — 90 دقيقة. في أعقاب ثورة 2019 بالعراق، يتتبع IMMORTALS شابين عراقيين يناضلان من أجل مستقبل أفضل. إنتاج مشترك عراقي-سويسري: Filmgerberei GmbH وRola Productions. إخراج: Maja Tschumi. مدير تصوير: Silvio Gerber. مساعد كاميرا أول: محمد فؤاد. توزيع عالمي: CAT&Docs. فائز — أفضل فيلم وثائقي طويل، مهرجان Raindance الـ33. جائزة Prix de Soleure 2025. عرض سينمائي ألماني 2025.">Cinema documentary — 90 min. In the aftermath of Iraq's 2019 revolution, IMMORTALS follows two young Iraqis fighting for a better future. Iraqi–Swiss co-production: Filmgerberei GmbH &amp; Rola Productions. Dir. Maja Tschumi. DOP: Silvio Gerber. 1st AC: Mohammed Fouad. World Sales: CAT&amp;Docs. Winner — Best Documentary Feature, 33rd Raindance Film Festival. Prix de Soleure 2025. German Cinema Release 2025.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=q0kZMPN6dfo" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
          <a href="https://immortals-documentary.com" target="_blank" class="proj-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a10 10 0 1 0 0 20A10 10 0 0 0 12 2zm6.9 6h-3a15.6 15.6 0 0 0-1.4-3.6A8 8 0 0 1 18.9 8zM12 4a14 14 0 0 1 1.9 4h-3.8A14 14 0 0 1 12 4zM4.3 14a8.2 8.2 0 0 1 0-4h3.4a16.5 16.5 0 0 0-.1 2 16.5 16.5 0 0 0 .1 2H4.3zm.8 2h3a15.6 15.6 0 0 0 1.4 3.6A8 8 0 0 1 5.1 16zm3-8h-3a8 8 0 0 1 4.4-3.6A15.6 15.6 0 0 0 8.1 8zM12 20a14 14 0 0 1-1.9-4h3.8A14 14 0 0 1 12 20zm2.3-6H9.7a14.7 14.7 0 0 1-.2-2 14.7 14.7 0 0 1 .2-2h4.6a14.7 14.7 0 0 1 .2 2 14.7 14.7 0 0 1-.2 2zm.3 5.6a15.6 15.6 0 0 0 1.4-3.6h3a8 8 0 0 1-4.4 3.6zm1.8-5.6a16.5 16.5 0 0 0 .1-2 16.5 16.5 0 0 0-.1-2h3.4a8.2 8.2 0 0 1 0 4h-3.4z"/></svg>
            <span data-ar="موقع الفيلم">Film Website</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">01</div>
    </div>

    <!-- 02 EARTH IS WEEPING -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/2eUxEyRTV6U/hqdefault.jpg" alt="Earth Is Weeping" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-02')"/>
        <div class="project-img-overlay"></div>
        <div class="project-badges-over">
          <span class="badge-fest" data-ar="مهرجان البحر الأحمر 2022">Red Sea IFF 2022</span>
        </div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم قصير · مدير تصوير">Short Film · Director of Photography</p>
        <h3 class="project-name">Earth Is Weeping,<br>Its Water Are Tears</h3>
        <p class="project-name-ar" lang="ar">الأرض تبكي، والمياه دموع</p>
        <p class="project-desc" data-ar="اختيار رسمي — مهرجان البحر الأحمر السينمائي الدولي 2022. Rola Productions. إخراج: محمد الغضبان. مدير تصوير: محمد فؤاد.">Official Selection — Red Sea International Film Festival 2022. Rola Productions. Dir. Mohammed Alghadhban. DOP: Mohammed Fouad.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=2eUxEyRTV6U" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">02</div>
    </div>

    <!-- 03 TOYOTA DEALERS CAMPAIGN -->
    <div class="project-card reveal" data-category="social">
      <div class="project-img">
        <div class="project-img-placeholder pg-03" style="height:100%">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="rgba(201,169,110,0.3)" stroke-width="1">
            <rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/>
          </svg>
        </div>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="حملة سوشيال ميديا · مبتكر ومنتج الحملة">Social Media Campaign · Campaign Creator &amp; Producer</p>
        <h3 class="project-name">Toyota Iraq —<br>Dealers Campaign</h3>
        <p class="project-desc" data-ar="بنيت وصممت ونفذت حملة سوشيال ميديا لوكلاء تويوتا العراق من الفكرة إلى التسليم — محتوى متعدد الريلز يغطي السيارات، العروض الموسمية، وسرد قصة البراند.">Built, designed, and fully executed Toyota Iraq's dealer social media campaign from concept to delivery — multi-reel content covering vehicles, seasonal promotions, and brand storytelling.</p>
        <div class="project-links">
          <a href="https://www.instagram.com/reel/DUyUMRmjH_f/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="ريل 1">Reel 1</span>
          </a>
          <a href="https://www.instagram.com/reel/DUJHdsyjGWB/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="ريل 2">Reel 2</span>
          </a>
          <a href="https://www.instagram.com/reel/DUEEydiEzT7/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="ريل 3">Reel 3</span>
          </a>
          <a href="https://www.instagram.com/reel/DT0hJTsgghR/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="ريل 4">Reel 4</span>
          </a>
          <a href="https://www.instagram.com/reel/DTvXb6ujN5F/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="ريل 5">Reel 5</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">03</div>
    </div>

    <!-- 04 MINT SHOW -->
    <div class="project-card reveal" data-category="social">
      <div class="project-img">
        <img src="images/project-04.jpg" alt="Mint Show" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-04')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="برنامج سيارات على السوشيال ميديا · مشرف إنتاج كامل">Social Media Automotive Show · Full Production Supervisor</p>
        <h3 class="project-name">"Mint" Show</h3>
        <p class="project-name-ar" lang="ar">برنامج منت</p>
        <p class="project-desc" data-ar="ملكية كاملة من الفكرة إلى التسليم — إخراج إبداعي، استراتيجية سوشيال ميديا، كتابة سيناريو، تصوير سينمائي، ومونتاج. برنامج سيارات على السوشيال ميديا حقق انتشاراً واسعاً عبر تيك توك، يوتيوب، وإنستغرام.">Full ownership from concept to delivery — creative direction, social media strategy, scripting, cinematography, and editing. An automotive social media show achieving wide reach across TikTok, YouTube, and Instagram.</p>
        <div class="project-links">
          <a href="https://linktr.ee/mint.minute" target="_blank" class="proj-link">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/></svg><span data-ar="كل الحلقات">All Episodes</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">04</div>
    </div>

    <!-- 05 EDOBA -->
    <div class="project-card reveal" data-category="social">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/WTy7ajBkjuo/hqdefault.jpg" alt="Edoba" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-05')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="برنامج ترفيهي · 8 حلقات · مدير مشروع ومخرج">Entertainment Program · 8 Episodes · Project Manager &amp; Director</p>
        <h3 class="project-name">"Edoba"</h3>
        <p class="project-name-ar" lang="ar">إيدوبا</p>
        <p class="project-desc" data-ar="مدير مشروع، مخرج، مدير تصوير، ومونتير — ملكية إبداعية وتقنية كاملة عبر الحلقات الثمانية.">Project Manager, Director, DOP &amp; Editor — full end-to-end creative and technical ownership across all 8 episodes.</p>
        <div class="project-links">
          <a href="https://youtu.be/WTy7ajBkjuo" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">05</div>
    </div>

    <!-- 06 IBN SOUQ -->
    <div class="project-card reveal" data-category="social">
      <div class="project-img">
        <img src="images/project-06.jpg" alt="Ibn Souq" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-06')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="برنامج سوشيال ميديا · 10 حلقات · مدير مشروع ومخرج">Social Media Program · 10 Episodes · Project Manager &amp; Director</p>
        <h3 class="project-name">"Ibn Souq"</h3>
        <p class="project-name-ar" lang="ar">ابن سوق</p>
        <p class="project-desc" data-ar="مدير مشروع، مخرج، مدير تصوير، ومونتير — برنامج سوشيال ميديا من 10 حلقات بإخراج إبداعي وتقني كامل من الفكرة إلى التسليم.">Project Manager, Director, DOP &amp; Editor — 10-episode social media program with full creative and technical direction from concept through delivery.</p>
      </div>
      <div class="project-num-bg">06</div>
    </div>

    <!-- 07 SHITIWI -->
    <div class="project-card reveal" data-category="music">
      <div class="project-img">
        <img src="images/project-07.jpg" alt="شتيوي" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-07')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="أغنية مصورة · مدير تصوير">Music Video · Director of Photography</p>
        <h3 class="project-name" lang="ar">"شتيوي"</h3>
        <p class="project-desc" data-ar="إخراج: قيصر مجيد. مدير تصوير: محمد فؤاد — تصوير سينمائي وإخراج بصري كامل.">Dir. Qaisar Majid. DOP: Mohammed Fouad — full cinematography and visual direction.</p>
        <div class="project-links">
          <a href="https://vimeo.com/793629546" target="_blank" class="proj-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M22.396 7.164c-.093 2.026-1.507 4.8-4.245 8.32-2.83 3.68-5.226 5.52-7.187 5.52-1.216 0-2.244-1.122-3.08-3.368-.56-2.052-1.118-4.104-1.68-6.156-.622-2.246-1.29-3.37-2.003-3.37-.156 0-.7.328-1.634.98L1.5 8.226c1.03-.904 2.044-1.81 3.043-2.716C5.85 4.192 6.9 3.51 7.554 3.45c1.577-.153 2.548.927 2.912 3.24.395 2.497.667 4.05.816 4.66.454 2.056.953 3.083 1.5 3.083.422 0 1.058-.667 1.907-2.001.848-1.335 1.303-2.352 1.362-3.053.12-1.152-.334-1.73-1.362-1.73-.485 0-.984.11-1.497.331 1.017-3.328 2.958-4.945 5.822-4.85 2.126.062 3.13 1.443 3.007 4.043z"/></svg><span data-ar="شاهد على Vimeo">Watch on Vimeo</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">07</div>
    </div>

    <!-- 08 BA'DAK DAYYA -->
    <div class="project-card reveal" data-category="music">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/xvpr2lCaiUQ/hqdefault.jpg" alt="بعدك ضياع" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-08')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="أغنية مصورة · مدير تصوير">Music Video · Director of Photography</p>
        <h3 class="project-name" lang="ar">"بعدك ضياع"</h3>
        <p class="project-desc" data-ar="إخراج: قيصر مجيد. مدير تصوير: محمد فؤاد — تصوير سينمائي وإخراج بصري كامل.">Dir. Qaisar Majid. DOP: Mohammed Fouad — full cinematography and visual direction.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=xvpr2lCaiUQ" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">08</div>
    </div>

    <!-- 09 TALISMAN -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="images/project-09.jpg" alt="Talisman" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-09')"/>
        <div class="project-img-overlay"></div>
        <div class="project-badges-over">
          <span class="badge-fest" data-ar="مهرجان دهوك 2024">Duhok IFF 2024</span>
        </div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم قصير · مدير تصوير">Short Film · Director of Photography</p>
        <h3 class="project-name">Talisman</h3>
        <p class="project-name-ar" lang="ar">طلسمان</p>
        <p class="project-desc" data-ar="اختيار رسمي — مهرجان دهوك السينمائي الدولي، World Vision 2024. إخراج: كرار حيدر. مدير تصوير: محمد فؤاد. Rola Productions / جائزة صندوق ورش نُهات / مؤسسة الدار.">Official Selection — Duhok International Film Festival, World Vision 2024. Directed by Karar Hayder. DOP: Mohammed Fouad. Rola Productions / Nuhat Workshops Fund Award / Aldar Foundation.</p>
        <div class="project-links">
          <a href="https://1001.tv/movies/حرز/cf2df3fb-7262-4aac-93cf-d85855dee29c" target="_blank" class="proj-link">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"/></svg><span data-ar="شاهد على 1001">Watch on 1001</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">09</div>
    </div>

    <!-- BAGHDAD TAXI -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="images/baghdad-taxi-poster.jpg" alt="Baghdad Taxi" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-bt')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم روائي قصير · مساعد كاميرا أول ومدير عمليات إنتاج">Short Fiction Film · 1st AC &amp; Production Operations Manager</p>
        <h3 class="project-name">Baghdad Taxi</h3>
        <p class="project-name-ar" lang="ar">تكسي بغدادي</p>
        <p class="project-desc" data-ar="إخراج: محمد الغضبان. مدير تصوير: Natalja Safronova. مساعد كاميرا أول ومدير عمليات إنتاج: محمد فؤاد. إنتاج: بيان طاهر وRola Productions. — فاطمة، أرملة في بغداد ما بعد الحرب، تتولى سيارة أجرة زوجها لإعالة بناتها، لتصطدم بتاجر مخدرات محلي.">Dir. Mohammed Alghadhban. DOP: Natalja Safronova. 1st AC &amp; Production Operations Manager: Mohammed Fouad. Prod. Beyan Taher &amp; Rola Productions. — Fatima, a widow in post-war Baghdad, takes over her husband's taxi to support her daughters, only to be confronted by a local drug lord.</p>
        <div class="project-links">
          <a href="https://www.nsafronova.com/fiction/baghdad-taxi" target="_blank" class="proj-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a10 10 0 1 0 0 20A10 10 0 0 0 12 2zm6.9 6h-3a15.6 15.6 0 0 0-1.4-3.6A8 8 0 0 1 18.9 8zM12 4a14 14 0 0 1 1.9 4h-3.8A14 14 0 0 1 12 4zM4.3 14a8.2 8.2 0 0 1 0-4h3.4a16.5 16.5 0 0 0-.1 2 16.5 16.5 0 0 0 .1 2H4.3zm.8 2h3a15.6 15.6 0 0 0 1.4 3.6A8 8 0 0 1 5.1 16zm3-8h-3a8 8 0 0 1 4.4-3.6A15.6 15.6 0 0 0 8.1 8zM12 20a14 14 0 0 1-1.9-4h3.8A14 14 0 0 1 12 20zm2.3-6H9.7a14.7 14.7 0 0 1-.2-2 14.7 14.7 0 0 1 .2-2h4.6a14.7 14.7 0 0 1 .2 2 14.7 14.7 0 0 1-.2 2zm.3 5.6a15.6 15.6 0 0 0 1.4-3.6h3a8 8 0 0 1-4.4 3.6zm1.8-5.6a16.5 16.5 0 0 0 .1-2 16.5 16.5 0 0 0-.1-2h3.4a8.2 8.2 0 0 1 0 4h-3.4z"/></svg>
            <span data-ar="صفحة الفيلم">Film Page</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">10</div>
    </div>

    <!-- 11 SNIPER UNIT -->
    <div class="project-card reveal" data-category="tvc">
      <div class="project-img">
        <img src="images/project-10.jpg" alt="القناصة والاقتحام" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-10')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="إنتاج فيديو تكتيكي">Tactical Video Production</p>
        <h3 class="project-name">Sniper &amp; Assault Unit</h3>
        <p class="project-name-ar" lang="ar">فرقة القناصة والاقتحام</p>
        <p class="project-desc" data-ar="إخراج: علي سعد. مدير تصوير: محمد فؤاد — إنتاج فيديو سينمائي لفرقة القناصة والاقتحام التابعة للشرطة الاتحادية العراقية، يجمع بين عمليات ليلية تكتيكية ومشاهد ميدانية نهارية.">Dir. Ali Saad. DOP: Mohammed Fouad — cinematic video production for the Sniper and Assault Unit of the Iraqi Federal Police, combining tactical night operations and day field sequences.</p>
        <div class="project-links">
          <a href="https://www.instagram.com/reel/C0rBh0vI3oI/" target="_blank" class="proj-link ig-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg><span data-ar="شاهد الريل">Watch Reel</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">11</div>
    </div>

    <!-- 11 HUN -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/d0OM3TtlM3M/hqdefault.jpg" alt="هن" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-11')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · مجموعة سردار · مدير مشروع، مدير تصوير، ومونتير">Documentary Film · Sardar Group · Project Manager, DOP &amp; Editor</p>
        <h3 class="project-name">"هن"</h3>
        <p class="project-desc" data-ar="مدير مشروع، مدير تصوير، ومونتير. فيلم وثائقي أُنتج لمجموعة سردار — قصة إنسانية رويت بحميمية سينمائية ولغة بصرية أصيلة.">Project Manager, DOP &amp; Editor. Documentary film produced for Sardar Group — a human story told with cinematic intimacy and authentic visual language.</p>
        <div class="project-links">
          <a href="https://youtu.be/d0OM3TtlM3M" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">12</div>
    </div>

    <!-- 12 8AM -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/2aEaJ8Dsn3k/hqdefault.jpg" alt="الثامنة صباحاً" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-12')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · مجموعة سردار · كاتب، مخرج، مدير تصوير، ومونتير">Documentary Film · Sardar Group · Writer, Director, DOP &amp; Editor</p>
        <h3 class="project-name">"الثامنة صباحاً"</h3>
        <p class="project-desc" data-ar="كاتب، مخرج، مدير تصوير، مونتير، ومدير مشروع — ملكية إبداعية وإنتاجية كاملة لهذا الفيلم الوثائقي لمجموعة سردار.">Writer, Director, DOP, Editor &amp; Project Manager — full creative and production ownership of this documentary for Sardar Group.</p>
        <div class="project-links">
          <a href="https://youtu.be/2aEaJ8Dsn3k" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">13</div>
    </div>

    <!-- 13 KOMATSU -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/ivsy6wlZaPA/hqdefault.jpg" alt="كوماتسو" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-13')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · مجموعة سردار · مدير تصوير ومونتير">Documentary Film · Sardar Group · DOP &amp; Editor</p>
        <h3 class="project-name">Komatsu Returns to Iraq</h3>
        <p class="project-name-ar" lang="ar">كوماتسو وعودتها للعراق</p>
        <p class="project-desc" data-ar="مدير تصوير ومونتير. فيلم وثائقي أُنتج لمجموعة سردار — يوثّق عودة كوماتسو للعراق ودور المجموعة المحوري في إعادة بناء المشهد الصناعي بالبلاد.">DOP &amp; Editor. Documentary film produced for Sardar Group — chronicling Komatsu's return to Iraq and the Group's pivotal role in rebuilding the country's industrial landscape.</p>
        <div class="project-links">
          <a href="https://youtu.be/ivsy6wlZaPA" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">14</div>
    </div>

    <!-- 14 HAND THAT RAISED THE FLAG -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/L3kh8qOQClM/hqdefault.jpg" alt="اليد التي رفعت علم العراق" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-14')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · تويوتا العراق · مدير تصوير">Documentary Film · Toyota Iraq · Director of Photography</p>
        <h3 class="project-name">The Hand That Raised Iraq's Flag</h3>
        <p class="project-name-ar" lang="ar">اليد التي رفعت علم العراق</p>
        <p class="project-desc" data-ar="إخراج: محمد الخليلي. مدير تصوير: محمد فؤاد. صورة وثائقية لنجلاء عماد أُنتجت لتويوتا العراق — قصة إصرار وفخر وطني رويت بتصوير وثائقي حميمي.">Dir. Mohammed Al-Khalili. DOP: Mohammed Fouad. Documentary portrait of Nujlaa Imad produced for Toyota Iraq — a story of determination and national pride told through intimate documentary cinematography.</p>
        <div class="project-links">
          <a href="https://youtu.be/L3kh8qOQClM" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">15</div>
    </div>

    <!-- 15 AL-BURR -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/EG5Q5iQCMjA/hqdefault.jpg" alt="شركة البر" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-15')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · تويوتا العراق · كاتب، مخرج، ومدير مشروع">Documentary Film · Toyota Iraq · Writer, Director &amp; Project Manager</p>
        <h3 class="project-name">Al-Burr — Toyota Iraq Dealer</h3>
        <p class="project-name-ar" lang="ar">شركة البر — وكيل تويوتا العراق</p>
        <p class="project-desc" data-ar="كاتب، مخرج، ومدير مشروع. فيلم وثائقي يوثّق تاريخ شركة البر، وكيل تويوتا المعتمد بالعراق — من التأسيس إلى أن أصبحت من أبرز وكالات السيارات بالبلاد.">Writer, Director &amp; Project Manager. Documentary chronicling the history of Al-Burr Company, Toyota Iraq's authorized dealer — from its founding to becoming one of the country's leading automotive agencies.</p>
        <div class="project-links">
          <a href="https://youtu.be/EG5Q5iQCMjA" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">16</div>
    </div>

    <!-- 17 MAHAMMA KHASSA — FINJAN AL-DAM -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/A2NV71Bd_ZU/hqdefault.jpg" alt="مهمة خاصة - فنجان الدم" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-17')"/>
        <div class="project-img-overlay"></div>
        <div class="project-badges-over">
          <span class="badge-fest" data-ar="قناة العربية">Al Arabiya TV</span>
        </div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="وثائقي تلفزيوني · مصور">TV Documentary · Cinematographer</p>
        <h3 class="project-name"><span lang="ar">مهمة خاصة</span><br><span lang="en" style="font-size:0.7em;color:var(--text-muted)">Special Mission</span></h3>
        <p class="project-name-ar" lang="ar">حلقة: فنجان الدم</p>
        <p class="project-desc" data-ar="مصور على برنامج التحقيقات الوثائقية بقناة العربية <em>مهمة خاصة</em> — حلقة: <strong>فنجان الدم</strong>. إنتاج Rola Productions.">Cinematographer on Al Arabiya TV's investigative documentary program <em>مهمة خاصة (Special Mission)</em> — Episode: <strong>فنجان الدم (Cup of Blood)</strong>. Produced by Rola Productions.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=A2NV71Bd_ZU" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">17</div>
    </div>

    <!-- 18 TOYOTA IRAQ AGENCY TVC (AR/KU) -->
    <div class="project-card reveal" data-category="tvc">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/373irbAIkLQ/hqdefault.jpg" alt="Toyota Iraq Agency TVC" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-18')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="حملة إعلانية · وكالة تويوتا العراق · مدير تصوير">TVC Campaign · Toyota Iraq Agency · Director of Photography</p>
        <h3 class="project-name" lang="ar">وفّر أسئلتك ووقتك<br>واشتري راحة البال</h3>
        <p class="project-desc" data-ar="مدير تصوير لإعلان تلفزيوني لوكالة تويوتا العراق — أُنتج بنسختين، عربية وكردية، للوصول لجمهور أوسع بالبلاد.">Director of Photography for a Toyota Iraq agency TVC — produced in both Arabic and Kurdish language versions to reach audiences across the country.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=373irbAIkLQ" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="شاهد (عربي)">Watch (Arabic)</span>
          </a>
          <a href="https://www.youtube.com/watch?v=H7tRX3TW8FY" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="شاهد (كردي)">Watch (Kurdish)</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">18</div>
    </div>

    <!-- 19 TOYOTA HILUX "SHILHA HAMLAK" -->
    <div class="project-card reveal" data-category="tvc">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/QYHxToKPVlw/hqdefault.jpg" alt="Shilha Hamlak - Toyota Hilux Campaign" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-19')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="حملة إعلانية · تويوتا العراق · هايلوكس · مخرج">TVC Campaign · Toyota Iraq · Hilux · Director</p>
        <h3 class="project-name" lang="ar">شيلها حملك</h3>
        <p class="project-desc" data-ar="مخرج لحملة تسويقية لتويوتا هايلوكس — «شيلها حملك»، شعار مبني على القدرة الاستيعابية للشاحنة.">Director for a Toyota Hilux marketing campaign — "Shilha Hamlak" (carry it, it's your load), a tagline built around the truck's payload capacity.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=QYHxToKPVlw" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">19</div>
    </div>

    <!-- 20 TOYOTA "TAQREEBAN" (AR/KU) -->
    <div class="project-card reveal" data-category="tvc">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/Hn3XNPQLHpc/hqdefault.jpg" alt="Taqreeban - Toyota Iraq Campaign" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-20')"/>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="حملة إعلانية · تويوتا العراق · مدير تصوير">TVC Campaign · Toyota Iraq · Director of Photography</p>
        <h3 class="project-name" lang="ar">تقريباً</h3>
        <p class="project-desc" data-ar="مدير تصوير لحملة إعلانية لتويوتا العراق — أُنتجت بنسختين، عربية وكردية.">Director of Photography for a Toyota Iraq TVC campaign — produced in both Arabic and Kurdish language versions.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=Hn3XNPQLHpc" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="شاهد (عربي)">Watch (Arabic)</span>
          </a>
          <a href="https://www.youtube.com/watch?v=1VUglzNAG70" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="شاهد (كردي)">Watch (Kurdish)</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">20</div>
    </div>

    <!-- 21 JLR IRAQ BRAND AWARENESS CAMPAIGN (5 TVCs) -->
    <div class="project-card reveal" data-category="tvc">
      <div class="project-img">
        <div class="project-img-placeholder pg-21" style="height:100%">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="rgba(201,169,110,0.3)" stroke-width="1">
            <rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/>
          </svg>
        </div>
        <div class="project-img-overlay"></div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="حملة إعلانية · 5 أفلام · JLR العراق (جاكوار لاند روفر) · مدير إنتاج ومشرف">TVC Campaign · 5 Films · JLR Iraq (Jaguar Land Rover) · Production Manager &amp; Supervisor</p>
        <h3 class="project-name" data-ar="JLR العراق —<br>حملة توعية بالعلامة التجارية">JLR Iraq —<br>Brand Awareness Campaign</h3>
        <p class="project-desc" data-ar="مدير إنتاج ومشرف على الحملة بالكامل — سلسلة من 5 إعلانات تلفزيونية للتوعية بالعلامة التجارية لجاكوار لاند روفر العراق (JLR)، بالإشراف على الإنتاج من البداية للنهاية.">Production Manager and Supervisor across the full campaign — a 5-TVC brand awareness series for Jaguar Land Rover Iraq (JLR), overseeing production end-to-end.</p>
        <div class="project-links">
          <a href="https://drive.google.com/drive/folders/18L7qll46UwqoKndVD0K6403aCp2lG4ne?usp=share_link" target="_blank" class="proj-link">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"/></svg><span data-ar="شاهد كل الأفلام (مؤقت)">Watch All Films (temp)</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">21</div>
    </div>

    <!-- 22 ARBAEEN DOCUMENTARY -->
    <div class="project-card reveal" data-category="films">
      <div class="project-img">
        <img src="https://img.youtube.com/vi/nnc8M_YlLPQ/hqdefault.jpg" alt="Arbaeen of Al-Hussein documentary" loading="lazy"
             onerror="this.style.display='none';this.parentElement.classList.add('pg-01')"/>
        <div class="project-img-overlay"></div>
        <div class="project-badges-over">
          <span class="badge-fest" data-ar="أكبر مسيرة بشرية بالعالم">Largest Human March in the World</span>
        </div>
      </div>
      <div class="project-body">
        <p class="project-type" data-ar="فيلم وثائقي · مدير تصوير">Documentary · Director of Photography</p>
        <h3 class="project-name">Arbaeen of Al-Hussein</h3>
        <p class="project-name-ar" lang="ar">اربعينية الحُسين</p>
        <p class="project-desc" data-ar="فيلم وثائقي يوثّق أربعينية الإمام الحسين — أكبر مسيرة بشرية سلمية بالعالم، بمشاركة عشرات الملايين سيراً على الأقدام نحو كربلاء. تصوير سينمائي لحجم الحدث وطاقته الإنسانية والروحية على أرض الواقع.">A documentary capturing the Arbaeen of Imam Hussein — the largest peaceful human march on Earth, with tens of millions walking on foot toward Karbala. Cinematography on the ground, capturing the true scale and human, spiritual energy of the event.</p>
        <div class="project-links">
          <a href="https://www.youtube.com/watch?v=nnc8M_YlLPQ" target="_blank" class="proj-link yt-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.8 15.5V8.5l6.3 3.5-6.3 3.5z"/></svg>
            <span data-ar="مشاهدة على يوتيوب">Watch on YouTube</span>
          </a>
        </div>
      </div>
      <div class="project-num-bg">22</div>
    </div>

  </div>
</section>

<!-- MID CTA -->
<section id="cta-mid">
  <p class="cta-mid-text reveal" data-ar="عندك مشروع بالذهن؟<br>خلّنا نحوّله لصورة سينمائية.">Have a project in mind?<br>Let's turn it into cinema.</p>
  <a href="#contact" class="btn-primary reveal" style="display:inline-block" data-ar="ابدأ المحادثة">Start the Conversation</a>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <div class="section-header reveal" style="justify-content:center">
      <span class="section-num">04</span>
      <span class="section-line"></span>
      <h2 class="section-title" data-ar="تواصل <em>معي</em>">Get in <em>Touch</em></h2>
    </div>
    <p class="contact-tagline reveal" data-ar="«كل لقطة تحكي قصة.<br>خلّنا نحكي قصتك».">"Every frame tells a story.<br>Let's tell yours."</p>

    <form name="contact" method="POST" data-netlify="true" netlify-honeypot="bot-field" class="contact-form reveal" id="contactForm">
      <input type="hidden" name="form-name" value="contact"/>
      <p style="display:none">
        <label>Don't fill this out: <input name="bot-field"/></label>
      </p>
      <div class="form-row">
        <div class="form-group">
          <label for="cf-name" data-ar="الاسم">Name</label>
          <input type="text" id="cf-name" name="name" required/>
        </div>
        <div class="form-group">
          <label for="cf-email" data-ar="البريد الإلكتروني">Email</label>
          <input type="email" id="cf-email" name="email" required/>
        </div>
      </div>
      <div class="form-group">
        <label for="cf-type" data-ar="نوع المشروع">Project Type</label>
        <select id="cf-type" name="project_type">
          <option value="automotive" data-ar="سيارات">Automotive</option>
          <option value="commercial" data-ar="إعلان تجاري / TVC">Commercial / TVC</option>
          <option value="documentary" data-ar="وثائقي">Documentary</option>
          <option value="social" data-ar="سوشيال ميديا">Social Media</option>
          <option value="other" data-ar="أخرى">Other</option>
        </select>
      </div>
      <div class="form-group">
        <label for="cf-message" data-ar="تفاصيل المشروع">Project Details</label>
        <textarea id="cf-message" name="message" rows="5" required></textarea>
      </div>
      <button type="submit" class="btn-primary" data-ar="إرسال الطلب">Send Inquiry</button>
      <p class="form-status" id="formStatus" aria-live="polite"></p>
    </form>

    <p class="contact-or reveal" data-ar="أو تواصل معي مباشرة">Or reach me directly</p>
    <a href="mailto:m0hammedfouad@hotmail.com" class="contact-email reveal">m0hammedfouad@hotmail.com</a>
    <span class="contact-phone reveal">+964 783 043 9952</span>
    <div class="contact-socials reveal">
      <a href="https://www.instagram.com/m0hammedfouad" target="_blank" class="social-link">Instagram</a>
      <a href="https://vimeo.com/mohammedfouad" target="_blank" class="social-link">Vimeo</a>
      <a href="https://www.youtube.com/@m0hammedfouad13" target="_blank" class="social-link">YouTube</a>
      <a href="https://www.linkedin.com/in/mohammed-fouad-544519326" target="_blank" class="social-link">LinkedIn</a>
    </div>
  </div>
</section>

<footer>
  <span class="footer-logo">MFH</span>
  <p data-ar="© 2026 محمد فؤاد حميد — جميع الحقوق محفوظة">© 2026 Mohammed Fouad Hameed — All rights reserved</p>
  <p data-ar="العراق · مدير تصوير سينمائي">Iraq · Cinematographer & DP</p>
</footer>

<script>
  // CURSOR
  const cursor=document.getElementById('cursor'),ring=document.getElementById('cursorRing');
  let mx=0,my=0,rx=0,ry=0;
  document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;});
  (function tick(){cursor.style.left=mx+'px';cursor.style.top=my+'px';rx+=(mx-rx)*.12;ry+=(my-ry)*.12;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(tick);})();
  document.querySelectorAll('a,button,.project-card').forEach(el=>{
    el.addEventListener('mouseenter',()=>{ring.style.width='52px';ring.style.height='52px';ring.style.borderColor='rgba(201,169,110,0.7)';});
    el.addEventListener('mouseleave',()=>{ring.style.width='32px';ring.style.height='32px';ring.style.borderColor='rgba(201,169,110,0.4)';});
  });

  // NAV
  window.addEventListener('scroll',()=>document.getElementById('navbar').classList.toggle('scrolled',scrollY>60));

  // MOBILE NAV TOGGLE
  const navToggle=document.getElementById('navToggle'), navLinks=document.getElementById('navLinks');
  if(navToggle && navLinks){
    navToggle.addEventListener('click',()=>{
      const isOpen=navLinks.classList.toggle('open');
      navToggle.setAttribute('aria-expanded',isOpen);
    });
    navLinks.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>{
      navLinks.classList.remove('open');
      navToggle.setAttribute('aria-expanded','false');
    }));
  }

  // LANGUAGE TOGGLE (EN / AR)
  (function(){
    const translatable = document.querySelectorAll('[data-ar]');
    translatable.forEach(el => { if(el.dataset.en === undefined) el.dataset.en = el.innerHTML; });
    function applyLang(lang){
      document.documentElement.lang = lang;
      document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
      document.body.classList.toggle('is-ar', lang === 'ar');
      translatable.forEach(el => { el.innerHTML = lang === 'ar' ? el.dataset.ar : el.dataset.en; });
      document.querySelectorAll('.lang-toggle').forEach(btn => { btn.textContent = lang === 'ar' ? 'English' : 'عربي'; });
      try { localStorage.setItem('mfh-lang', lang); } catch(e){}
    }
    const saved = (function(){ try { return localStorage.getItem('mfh-lang'); } catch(e){ return null; } })() || 'en';
    applyLang(saved);
    document.querySelectorAll('.lang-toggle').forEach(btn=>{
      btn.addEventListener('click', ()=>{
        const current = document.documentElement.lang;
        applyLang(current === 'ar' ? 'en' : 'ar');
      });
    });
  })();

  // PROJECT FILTERS
  (function(){
    const filterBtns = document.querySelectorAll('.filter-btn');
    const cards = document.querySelectorAll('.project-card');
    if(!filterBtns.length || !cards.length) return;
    filterBtns.forEach(btn=>{
      btn.addEventListener('click', ()=>{
        filterBtns.forEach(b=>b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.dataset.filter;
        cards.forEach(card=>{
          const show = filter === 'all' || card.dataset.category === filter;
          card.classList.toggle('filtered-out', !show);
          if(show) card.classList.add('visible');
        });
      });
    });
  })();

  // CONTACT FORM (Netlify Forms — AJAX submit, no page reload)
  (function(){
    const form = document.getElementById('contactForm');
    if(!form) return;
    const status = document.getElementById('formStatus');
    const msgs = {
      ok: { en:'Thanks — your inquiry was sent. I will get back to you soon.', ar:'تم إرسال طلبك بنجاح — راح أرد عليك قريباً.' },
      err: { en:'Something went wrong — please try again or email me directly.', ar:'حدث خطأ، جرب مرة أخرى أو راسلني مباشرة عبر الإيميل.' }
    };
    form.addEventListener('submit', function(e){
      e.preventDefault();
      const data = new FormData(form);
      fetch('/', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams(data).toString()
      }).then(()=>{
        form.reset();
        const lang = document.documentElement.lang === 'ar' ? 'ar' : 'en';
        status.textContent = msgs.ok[lang];
      }).catch(()=>{
        const lang = document.documentElement.lang === 'ar' ? 'ar' : 'en';
        status.textContent = msgs.err[lang];
      });
    });
  })();

  // REVEAL
  const obs=new IntersectionObserver(entries=>{
    entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>e.target.classList.add('visible'),i*70);obs.unobserve(e.target);}});
  },{threshold:.1});
  document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));
</script>
</body>
</html>
