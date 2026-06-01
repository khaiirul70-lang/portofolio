<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Khairul — Graphic Designer · Video Editor · Content Creator</title>
<meta name="description" content="Portfolio Khairul — Graphic Designer, Video Editor, Content Creator. Fresh Graduate Ilmu Komunikasi UIN Suska Riau, IPK 3.76."/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&display=swap" rel="stylesheet"/>
<style>
:root{
  --bg:#ffffff;--bg2:#f8fafc;--bg3:#f1f5f9;
  --text:#0f172a;--muted:#64748b;--border:#e2e8f0;
  --accent:#3b82f6;--accent2:#1d4ed8;
  --surface:#ffffff;--card:#f8fafc;
}
[data-dark]{
  --bg:#020617;--bg2:#0f172a;--bg3:#1e293b;
  --text:#f1f5f9;--muted:#94a3b8;--border:#1e293b;
  --surface:#0f172a;--card:#0f172a;
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--text);transition:background .3s,color .3s;line-height:1.6;}
::-webkit-scrollbar{width:4px;}
::-webkit-scrollbar-thumb{background:var(--accent);border-radius:2px;}
.syne{font-family:'Syne',sans-serif;}
a{text-decoration:none;color:inherit;}
img{max-width:100%;height:100%;object-fit:cover;}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;padding:0 5%;transition:all .3s;}
nav.scrolled{background:color-mix(in srgb,var(--bg) 92%,transparent);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-bottom:1px solid var(--border);}
.nav-inner{max-width:1120px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;height:64px;}
.nav-logo{font-family:'Syne',sans-serif;font-weight:800;font-size:22px;cursor:pointer;}
.nav-logo span{color:var(--accent);}
.nav-links{display:flex;gap:30px;align-items:center;}
.nav-link{font-size:12px;font-weight:600;letter-spacing:.07em;text-transform:uppercase;color:var(--muted);cursor:pointer;transition:color .2s;position:relative;padding:4px 0;}
.nav-link:hover,.nav-link.active{color:var(--text);}
.nav-link.active::after{content:'';position:absolute;bottom:-2px;left:0;right:0;height:2px;background:var(--accent);border-radius:1px;}
.nav-actions{display:flex;gap:8px;align-items:center;}
.btn{font-family:'DM Sans',sans-serif;font-size:13px;font-weight:600;padding:9px 20px;border-radius:8px;cursor:pointer;transition:all .15s;letter-spacing:.01em;border:none;}
.btn-primary{background:var(--accent);color:#fff;}
.btn-primary:hover{background:var(--accent2);transform:translateY(-1px);}
.btn-ghost{background:transparent;color:var(--text);border:1.5px solid var(--border);}
.btn-ghost:hover{border-color:var(--accent);color:var(--accent);}
.btn-icon{background:transparent;border:1.5px solid var(--border);border-radius:8px;width:38px;height:38px;cursor:pointer;display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:16px;transition:border-color .2s,color .2s;}
.btn-icon:hover{border-color:var(--accent);color:var(--accent);}
.hamburger{display:none;background:none;border:1.5px solid var(--border);border-radius:8px;width:38px;height:38px;cursor:pointer;flex-direction:column;align-items:center;justify-content:center;gap:5px;}
.hamburger span{display:block;width:18px;height:1.5px;background:var(--text);}
.mobile-menu{display:none;position:fixed;top:64px;left:0;right:0;background:var(--bg);border-bottom:1px solid var(--border);padding:20px 5%;z-index:999;}
.mobile-menu.open{display:flex;flex-direction:column;gap:4px;}
.mob-link{padding:11px 0;font-size:14px;font-weight:600;border-bottom:1px solid var(--border);cursor:pointer;color:var(--muted);}
.mob-link:hover{color:var(--accent);}

/* SECTIONS */
section{padding:96px 5%;}
.sec{max-width:1120px;margin:0 auto;}
.sec-label{display:flex;gap:10px;align-items:center;margin-bottom:14px;}
.sec-label::before{content:'';display:block;width:26px;height:2px;background:var(--accent);}
.sec-label span{font-size:11px;font-weight:700;color:var(--accent);letter-spacing:.12em;text-transform:uppercase;}
h2.sec-title{font-family:'Syne',sans-serif;font-size:clamp(34px,5vw,58px);font-weight:800;letter-spacing:-.03em;line-height:1.05;margin-bottom:56px;}
h2.sec-title .ac{color:var(--accent);}

/* HERO */
#home{min-height:100vh;display:flex;align-items:center;padding-top:64px;position:relative;overflow:hidden;}
.hero-grid-bg{position:absolute;inset:0;background-image:linear-gradient(var(--border) 1px,transparent 1px),linear-gradient(90deg,var(--border) 1px,transparent 1px);background-size:64px 64px;opacity:.25;pointer-events:none;}
.glow{position:absolute;border-radius:50%;pointer-events:none;filter:blur(80px);}
.hero-wrap{display:flex;align-items:center;gap:72px;position:relative;width:100%;}
.hero-left{flex:1;min-width:260px;}
.badge{display:inline-flex;align-items:center;gap:8px;background:color-mix(in srgb,var(--accent) 10%,transparent);border:1px solid color-mix(in srgb,var(--accent) 28%,transparent);border-radius:20px;padding:5px 15px;margin-bottom:26px;}
.badge-dot{width:7px;height:7px;border-radius:50%;background:var(--accent);}
.badge span{font-size:11px;font-weight:700;color:var(--accent);letter-spacing:.07em;text-transform:uppercase;}
.hero-name{font-family:'Syne',sans-serif;font-size:clamp(60px,9vw,108px);font-weight:800;letter-spacing:-.04em;line-height:.9;margin-bottom:22px;}
.hero-name .dot{color:var(--accent);}
.hero-roles{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:20px;}
.role-chip{font-size:12px;font-weight:700;padding:5px 13px;border-radius:20px;background:var(--bg3);color:var(--muted);letter-spacing:.02em;}
.hero-desc{font-size:15px;color:var(--muted);line-height:1.8;max-width:460px;margin-bottom:36px;}
.hero-ctas{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:36px;}
.socials{display:flex;gap:9px;}
.soc-btn{width:40px;height:40px;border-radius:10px;border:1.5px solid var(--border);display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:16px;cursor:pointer;transition:border-color .2s,color .2s;}
.soc-btn:hover{border-color:var(--accent);color:var(--accent);}
.hero-right{flex-shrink:0;position:relative;}
.hero-card{width:300px;border-radius:22px;border:1px solid var(--border);background:color-mix(in srgb,var(--accent) 5%,var(--bg));padding:36px 28px;text-align:center;position:relative;overflow:hidden;}
.avatar{width:90px;height:90px;border-radius:50%;background:color-mix(in srgb,var(--accent) 14%,transparent);border:3px solid color-mix(in srgb,var(--accent) 30%,transparent);margin:0 auto 18px;display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-size:34px;font-weight:800;color:var(--accent);overflow:hidden;}
.avatar img{width:100%;height:100%;object-fit:cover;border-radius:50%;}
.hc-name{font-family:'Syne',sans-serif;font-size:22px;font-weight:800;margin-bottom:5px;}
.hc-sub{font-size:12px;color:var(--muted);margin-bottom:18px;}
.tags{display:flex;gap:6px;justify-content:center;flex-wrap:wrap;}
.tag{font-size:11px;font-weight:600;letter-spacing:.04em;text-transform:uppercase;padding:4px 9px;border-radius:4px;background:color-mix(in srgb,var(--accent) 11%,transparent);color:var(--accent);}
.hf{position:absolute;border-radius:10px;padding:9px 14px;font-size:12px;font-weight:600;}
.hf1{top:-14px;right:-14px;background:var(--accent);color:#fff;}
.hf2{bottom:-10px;left:-14px;background:var(--surface);border:1px solid var(--border);color:var(--muted);}

/* MARQUEE */
.mqbar{border-top:1px solid var(--border);border-bottom:1px solid var(--border);background:var(--bg2);padding:17px 0;overflow:hidden;}
.mqtrack{display:flex;gap:44px;animation:mq 22s linear infinite;}
@keyframes mq{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.mqi{display:flex;align-items:center;gap:14px;flex-shrink:0;}
.mqv{font-family:'Syne',sans-serif;font-weight:800;font-size:19px;color:var(--accent);}
.mql{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.07em;}
.mqs{color:var(--border);font-size:20px;}

/* ABOUT */
.about-wrap{display:flex;gap:60px;flex-wrap:wrap;}
.about-l,.about-r{flex:1;min-width:270px;}
.atxt{font-size:15px;color:var(--muted);line-height:1.85;margin-bottom:18px;}
.edu-row{display:flex;gap:36px;margin-bottom:36px;}
.edu-i{text-align:center;}
.edu-y{font-family:'Syne',sans-serif;font-size:32px;font-weight:800;color:var(--accent);}
.edu-l{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;}
.edu-div{width:1px;background:var(--border);}
.ipk-box{display:inline-flex;align-items:center;gap:10px;background:color-mix(in srgb,var(--accent) 8%,transparent);border:1px solid color-mix(in srgb,var(--accent) 20%,transparent);border-radius:10px;padding:10px 18px;margin-bottom:32px;}
.ipk-val{font-family:'Syne',sans-serif;font-size:24px;font-weight:800;color:var(--accent);}
.ipk-lbl{font-size:12px;color:var(--muted);}
.sg{margin-bottom:22px;}
.sg-title{font-size:11px;font-weight:700;color:var(--accent);text-transform:uppercase;letter-spacing:.1em;margin-bottom:9px;}
.pills{display:flex;flex-wrap:wrap;gap:7px;}
.pill{font-size:12px;font-weight:500;padding:5px 12px;border-radius:20px;background:var(--bg3);color:var(--muted);transition:background .2s,color .2s;}
.pill:hover{background:color-mix(in srgb,var(--accent) 11%,transparent);color:var(--accent);}
.po{font-size:12px;padding:4px 10px;border-radius:6px;border:1px solid var(--border);color:var(--muted);}
.str-pills{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:28px;}

/* PORTFOLIO */
#portfolio{background:var(--bg2);}
.filter-bar{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:36px;}
.fb{padding:7px 17px;border-radius:20px;border:1.5px solid var(--border);background:transparent;font-family:'DM Sans',sans-serif;font-size:11px;font-weight:700;letter-spacing:.04em;text-transform:uppercase;cursor:pointer;color:var(--muted);transition:all .2s;}
.fb:hover{border-color:var(--accent);color:var(--accent);}
.fb.active{background:var(--accent);color:#fff;border-color:var(--accent);}
.pgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:20px;}
.pcard{background:var(--card);border:1px solid var(--border);border-radius:16px;overflow:hidden;transition:border-color .2s,transform .2s;}
.pcard:hover{border-color:color-mix(in srgb,var(--accent) 40%,transparent);transform:translateY(-3px);}
.pcard.hidden{display:none;}
.pthumb{height:180px;display:flex;align-items:center;justify-content:center;border-bottom:1px solid var(--border);position:relative;overflow:hidden;background:color-mix(in srgb,var(--accent) 6%,var(--bg3));}
.pthumb img{width:100%;height:100%;object-fit:cover;}
.pthumb-placeholder{font-size:48px;}
.feat-badge{position:absolute;top:10px;right:10px;background:var(--accent);color:#fff;font-size:10px;font-weight:700;letter-spacing:.05em;text-transform:uppercase;padding:3px 8px;border-radius:4px;}
.pbody{padding:18px;}
.pmeta{margin-bottom:8px;}
.pcat{font-size:10px;font-weight:700;color:var(--accent);text-transform:uppercase;letter-spacing:.07em;}
.pyear{font-size:11px;color:var(--muted);margin-left:7px;}
.ptitle{font-size:15px;font-weight:600;margin-bottom:7px;line-height:1.35;}
.pdesc{font-size:13px;color:var(--muted);line-height:1.65;margin-bottom:13px;}
.ptools{display:flex;gap:5px;flex-wrap:wrap;}
.ptool{font-size:11px;padding:3px 7px;border-radius:4px;background:color-mix(in srgb,var(--accent) 10%,transparent);color:var(--accent);font-weight:500;}
.porto-cta{text-align:center;margin-top:44px;}
.porto-cta p{font-size:14px;color:var(--muted);margin-bottom:14px;}

/* EDIT PORTFOLIO MODAL */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:2000;align-items:center;justify-content:center;padding:16px;}
.modal-overlay.open{display:flex;}
.modal{background:var(--bg);border:1px solid var(--border);border-radius:20px;width:100%;max-width:600px;max-height:90vh;overflow-y:auto;padding:32px;}
.modal-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:24px;}
.modal-title{font-family:'Syne',sans-serif;font-size:20px;font-weight:800;}
.modal-close{background:none;border:1.5px solid var(--border);border-radius:8px;width:36px;height:36px;cursor:pointer;color:var(--muted);font-size:18px;display:flex;align-items:center;justify-content:center;transition:all .2s;}
.modal-close:hover{border-color:var(--accent);color:var(--accent);}
.mform-group{display:flex;flex-direction:column;gap:6px;margin-bottom:16px;}
.mform-group label{font-size:12px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;}
.mform-group input,.mform-group textarea,.mform-group select{background:var(--bg3);border:1.5px solid var(--border);border-radius:10px;padding:11px 14px;font-family:'DM Sans',sans-serif;font-size:14px;color:var(--text);outline:none;transition:border-color .2s;width:100%;}
.mform-group input:focus,.mform-group textarea:focus,.mform-group select:focus{border-color:var(--accent);}
.mform-group textarea{resize:vertical;}
.mrow{display:flex;gap:12px;}
.mrow .mform-group{flex:1;}
.thumb-upload{border:2px dashed var(--border);border-radius:12px;padding:24px;text-align:center;cursor:pointer;transition:border-color .2s;position:relative;}
.thumb-upload:hover{border-color:var(--accent);}
.thumb-upload input[type=file]{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%;}
.thumb-preview{width:100%;height:140px;border-radius:8px;object-fit:cover;margin-top:12px;display:none;}
.modal-actions{display:flex;gap:10px;justify-content:flex-end;margin-top:8px;}
.pcard-actions{position:absolute;top:10px;left:10px;display:flex;gap:6px;opacity:0;transition:opacity .2s;}
.pcard:hover .pcard-actions{opacity:1;}
.pact-btn{background:var(--bg);border:1px solid var(--border);border-radius:6px;padding:5px 9px;font-size:11px;font-weight:600;cursor:pointer;color:var(--text);transition:all .2s;}
.pact-btn:hover{background:var(--accent);color:#fff;border-color:var(--accent);}
.pact-btn.del:hover{background:#ef4444;border-color:#ef4444;}
.add-card{background:transparent;border:2px dashed var(--border);border-radius:16px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;min-height:200px;cursor:pointer;transition:border-color .2s,background .2s;color:var(--muted);}
.add-card:hover{border-color:var(--accent);background:color-mix(in srgb,var(--accent) 4%,transparent);color:var(--accent);}
.add-card-icon{font-size:32px;}
.add-card-lbl{font-size:13px;font-weight:600;}

/* EXPERIENCE */
.tl{position:relative;padding-left:52px;}
.tl::before{content:'';position:absolute;left:18px;top:0;bottom:0;width:1px;background:var(--border);}
.tli{position:relative;margin-bottom:36px;}
.tldot{position:absolute;left:-41px;top:12px;width:18px;height:18px;border-radius:50%;border:3px solid var(--bg);}
.tlcard{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:26px;}
.tlhdr{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap;margin-bottom:10px;}
.tlorg{font-size:17px;font-weight:700;}
.tlrole{font-size:13px;font-weight:600;margin-top:2px;}
.tlperiod{font-size:12px;color:var(--muted);background:var(--bg3);padding:4px 11px;border-radius:20px;font-weight:500;white-space:nowrap;}
.tldesc{font-size:13px;color:var(--muted);line-height:1.8;margin-bottom:14px;}
.tltags{display:flex;gap:5px;flex-wrap:wrap;}
.tltag{font-size:11px;padding:3px 8px;border-radius:4px;font-weight:600;}
.tl-bullets{padding-left:16px;margin-bottom:14px;}
.tl-bullets li{font-size:13px;color:var(--muted);line-height:1.75;margin-bottom:4px;}

/* CONTACT */
#contact{background:var(--bg2);}
.contact-wrap{display:flex;gap:56px;flex-wrap:wrap;}
.cform{flex:1;min-width:270px;}
.frow{display:flex;gap:12px;flex-wrap:wrap;}
.fg{flex:1;min-width:130px;display:flex;flex-direction:column;gap:6px;margin-bottom:14px;}
.fg.full{width:100%;flex:none;}
.fg label{font-size:12px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;}
.fg input,.fg textarea{background:var(--bg3);border:1.5px solid var(--border);border-radius:10px;padding:12px 15px;font-family:'DM Sans',sans-serif;font-size:14px;color:var(--text);outline:none;transition:border-color .2s;width:100%;}
.fg input:focus,.fg textarea:focus{border-color:var(--accent);}
.fg textarea{resize:vertical;}
.fsuccess{padding:28px;border-radius:14px;background:color-mix(in srgb,var(--accent) 7%,transparent);border:1px solid color-mix(in srgb,var(--accent) 22%,transparent);text-align:center;display:none;}
.fsuccess.show{display:block;}
.fsuccess .ico{font-size:36px;margin-bottom:12px;}
.fsuccess p{font-size:15px;font-weight:600;}
.fsuccess span{font-size:13px;color:var(--muted);}
.cinfo{flex-shrink:0;min-width:210px;}
.ci-item{display:flex;gap:12px;align-items:center;margin-bottom:20px;}
.ci-icon{width:42px;height:42px;border-radius:10px;background:color-mix(in srgb,var(--accent) 9%,transparent);border:1px solid color-mix(in srgb,var(--accent) 22%,transparent);display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0;}
.ci-lbl{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;font-weight:700;}
.ci-val{font-size:13px;font-weight:600;color:var(--text);}
.ci-val a{color:var(--accent);}
.edu-box{background:color-mix(in srgb,var(--accent) 5%,transparent);border:1px solid color-mix(in srgb,var(--accent) 14%,transparent);border-radius:12px;padding:18px;margin-top:20px;}
.edu-box .org{font-size:14px;font-weight:700;margin-bottom:2px;}
.edu-box .major{font-size:12px;color:var(--accent);font-weight:600;margin-bottom:3px;}
.edu-box .period{font-size:12px;color:var(--muted);}

/* EDIT CONTACT MODAL */
.edit-section-btn{display:inline-flex;align-items:center;gap:7px;font-size:12px;font-weight:600;color:var(--accent);background:color-mix(in srgb,var(--accent) 8%,transparent);border:1px solid color-mix(in srgb,var(--accent) 20%,transparent);border-radius:8px;padding:6px 14px;cursor:pointer;margin-bottom:28px;transition:background .2s;}
.edit-section-btn:hover{background:color-mix(in srgb,var(--accent) 14%,transparent);}
/* EXPERIENCE EDIT */
.tli{position:relative;}
.tl-edit-actions{position:absolute;top:12px;right:12px;display:flex;gap:6px;opacity:0;transition:opacity .2s;z-index:2;}
.tli:hover .tl-edit-actions{opacity:1;}
.tl-act{background:var(--bg);border:1px solid var(--border);border-radius:6px;padding:4px 9px;font-size:11px;font-weight:600;cursor:pointer;color:var(--text);transition:all .2s;}
.tl-act:hover{background:var(--accent);color:#fff;border-color:var(--accent);}
.tl-act.del:hover{background:#ef4444;border-color:#ef4444;}
.tl-add-btn{display:flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:20px;border:2px dashed var(--border);border-radius:14px;background:transparent;cursor:pointer;color:var(--muted);font-size:13px;font-weight:600;font-family:'DM Sans',sans-serif;transition:all .2s;margin-top:8px;}
.tl-add-btn:hover{border-color:var(--accent);color:var(--accent);background:color-mix(in srgb,var(--accent) 4%,transparent);}
/* CV SECTION */
#cv-section{background:var(--bg3);}
.cv-wrap{display:flex;gap:48px;align-items:flex-start;flex-wrap:wrap;}
.cv-preview{flex:1;min-width:260px;}
.cv-preview-box{border:1px solid var(--border);border-radius:16px;overflow:hidden;background:var(--card);min-height:320px;display:flex;align-items:center;justify-content:center;position:relative;}
.cv-preview-box iframe{width:100%;height:480px;border:none;display:block;}
.cv-empty{text-align:center;padding:48px 24px;}
.cv-empty-icon{font-size:44px;margin-bottom:14px;}
.cv-empty p{font-size:14px;color:var(--muted);margin-bottom:18px;}
.cv-upload-area{border:2px dashed var(--border);border-radius:12px;padding:20px;text-align:center;cursor:pointer;transition:border-color .2s;position:relative;margin-bottom:14px;}
.cv-upload-area:hover{border-color:var(--accent);}
.cv-upload-area input{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%;}
.cv-upload-area .ico{font-size:26px;margin-bottom:8px;}
.cv-upload-area p{font-size:13px;color:var(--muted);}
.cv-info{flex-shrink:0;min-width:220px;}
.cv-info-card{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:22px;margin-bottom:16px;}
.cv-info-card .ci-lbl{font-size:11px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:8px;}
.cv-info-card .val{font-size:14px;font-weight:600;color:var(--text);}
.cv-info-card .sub{font-size:12px;color:var(--muted);margin-top:2px;}
.cv-dl-btn{width:100%;padding:13px;border-radius:10px;background:var(--accent);color:#fff;border:none;font-family:'DM Sans',sans-serif;font-size:14px;font-weight:700;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:8px;transition:background .2s;}
.cv-dl-btn:hover{background:var(--accent2);}
.cv-dl-btn:disabled{opacity:.4;cursor:not-allowed;}
/* BULLET INPUT */
.bullet-list-input{display:flex;flex-direction:column;gap:8px;}
.bullet-item{display:flex;gap:8px;align-items:flex-start;}
.bullet-item input{flex:1;background:var(--bg3);border:1.5px solid var(--border);border-radius:8px;padding:9px 12px;font-family:'DM Sans',sans-serif;font-size:13px;color:var(--text);outline:none;transition:border-color .2s;}
.bullet-item input:focus{border-color:var(--accent);}
.bullet-rem{background:none;border:1.5px solid var(--border);border-radius:6px;width:32px;height:32px;cursor:pointer;color:var(--muted);flex-shrink:0;font-size:14px;transition:all .2s;display:flex;align-items:center;justify-content:center;}
.bullet-rem:hover{border-color:#ef4444;color:#ef4444;}
.add-bullet-btn{background:none;border:1.5px dashed var(--border);border-radius:8px;padding:7px 14px;font-size:12px;font-weight:600;color:var(--muted);cursor:pointer;transition:all .2s;font-family:'DM Sans',sans-serif;}
.add-bullet-btn:hover{border-color:var(--accent);color:var(--accent);}
/* DOT COLOR PICKER */
.dot-colors{display:flex;gap:8px;flex-wrap:wrap;}
.dot-opt{width:26px;height:26px;border-radius:50%;cursor:pointer;border:3px solid transparent;transition:border-color .2s;}
.dot-opt.selected{border-color:var(--text);}

/* FOOTER */
footer{border-top:1px solid var(--border);padding:28px 5%;}
.foot{max-width:1120px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:14px;}
.foot-copy{font-size:13px;color:var(--muted);}
.foot-links{display:flex;gap:22px;}
.foot-link{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;font-weight:600;cursor:pointer;}
.foot-link:hover{color:var(--accent);}

/* FLOATS */
.float-wa{position:fixed;bottom:28px;right:28px;z-index:998;width:52px;height:52px;border-radius:50%;background:#25d366;display:flex;align-items:center;justify-content:center;font-size:24px;box-shadow:0 4px 20px rgba(37,211,102,.3);transition:transform .2s;}
.float-wa:hover{transform:scale(1.1);}
.back-top{position:fixed;bottom:90px;right:32px;z-index:997;width:36px;height:36px;border-radius:8px;background:var(--bg);border:1.5px solid var(--border);display:none;align-items:center;justify-content:center;font-size:14px;cursor:pointer;color:var(--muted);transition:all .2s;}
.back-top.show{display:flex;}
.back-top:hover{border-color:var(--accent);color:var(--accent);}

/* FADE */
.fu{opacity:0;transform:translateY(26px);transition:opacity .6s ease,transform .6s ease;}
.fu.vis{opacity:1;transform:translateY(0);}

/* RESPONSIVE */
@media(max-width:860px){
  .nav-links,.nav-actions .btn-ghost{display:none;}
  .hamburger{display:flex;}
  .hero-wrap{flex-direction:column-reverse;gap:36px;text-align:center;}
  .socials,.hero-ctas{justify-content:center;}
  .hero-right{width:100%;display:flex;justify-content:center;}
  .about-wrap,.contact-wrap{flex-direction:column;}
}
@media(max-width:560px){
  section{padding:68px 5%;}
  .hero-name{font-size:clamp(52px,14vw,72px);}
  .pgrid{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<nav id="nav">
  <div class="nav-inner">
    <div class="nav-logo syne" onclick="goTo('home')">K<span>.</span></div>
    <div class="nav-links">
      <span class="nav-link active" onclick="goTo('home')">Home</span>
      <span class="nav-link" onclick="goTo('about')">About</span>
      <span class="nav-link" onclick="goTo('portfolio')">Portfolio</span>
      <span class="nav-link" onclick="goTo('experience')">Experience</span>
      <span class="nav-link" onclick="goTo('contact')">Contact</span>
    </div>
    <div class="nav-actions">
      <a href="https://drive.google.com/drive/folders/1Ma9oogkMMjpIKfhXgT2olmNvHJWHW8OF" target="_blank"><button class="btn btn-ghost">Download CV</button></a>
      <button class="btn-icon" id="darkBtn" onclick="toggleDark()" title="Toggle mode">☽</button>
      <button class="hamburger" onclick="toggleMenu()"><span></span><span></span><span></span></button>
    </div>
  </div>
</nav>
<div class="mobile-menu" id="mmenu">
  <span class="mob-link" onclick="goTo('home');toggleMenu()">Home</span>
  <span class="mob-link" onclick="goTo('about');toggleMenu()">About</span>
  <span class="mob-link" onclick="goTo('portfolio');toggleMenu()">Portfolio</span>
  <span class="mob-link" onclick="goTo('experience');toggleMenu()">Experience</span>
  <span class="mob-link" onclick="goTo('contact');toggleMenu()">Contact</span>
  <a href="https://drive.google.com/drive/folders/1Ma9oogkMMjpIKfhXgT2olmNvHJWHW8OF" target="_blank" style="margin-top:10px;"><button class="btn btn-primary" style="width:100%;padding:12px;">Download CV</button></a>
</div>

<!-- HERO -->
<section id="home">
  <div class="hero-grid-bg"></div>
  <div class="glow" style="top:8%;right:4%;width:380px;height:380px;background:rgba(59,130,246,.06);"></div>
  <div class="glow" style="bottom:12%;left:2%;width:260px;height:260px;background:rgba(59,130,246,.04);"></div>
  <div class="sec">
    <div class="hero-wrap">
      <div class="hero-left">
        <div class="badge"><div class="badge-dot"></div><span>Open to Work</span></div>
        <h1 class="hero-name syne">KHAIRUL<span class="dot">.</span></h1>
        <div class="hero-roles">
          <span class="role-chip">Graphic Designer</span>
          <span class="role-chip">Video Editor</span>
          <span class="role-chip">Content Creator</span>
        </div>
        <p class="hero-desc">Fresh Graduate Ilmu Komunikasi (IPK 3.76) dengan 2+ tahun pengalaman aktif di desain grafis, produksi konten, dan video editing. Berpengalaman di RRI, Kantor Imigrasi, dan radio kampus SUSKA FM.</p>
        <div class="hero-ctas">
          <button class="btn btn-primary" onclick="goTo('portfolio')">View Portfolio →</button>
          <button class="btn btn-ghost" onclick="goTo('contact')">Contact Me</button>
        </div>
        <div class="socials">
          <a href="mailto:Khaiirul70@gmail.com" class="soc-btn" title="Email">✉</a>
          <a href="https://wa.me/6289512727405" class="soc-btn" title="WhatsApp">💬</a>
          <a href="https://instagram.com/khairi03hn" target="_blank" class="soc-btn" title="Instagram">📷</a>
          <a href="https://drive.google.com/drive/folders/1Ma9oogkMMjpIKfhXgT2olmNvHJWHW8OF" target="_blank" class="soc-btn" title="Portfolio Drive">🗂</a>
        </div>
      </div>
      <div class="hero-right">
        <div class="hero-card">
          <div class="avatar" id="heroAvatar">K</div>
          <div class="hc-name syne">KHAIRUL</div>
          <div class="hc-sub">IPK 3.76 · UIN Suska Riau</div>
          <div class="tags">
            <span class="tag">Broadcasting</span>
            <span class="tag">Pekanbaru</span>
            <span class="tag">2025</span>
          </div>
          <div style="position:absolute;top:13px;right:13px;width:34px;height:34px;border-radius:8px;background:rgba(59,130,246,.1);border:1px solid rgba(59,130,246,.22);display:flex;align-items:center;justify-content:center;font-size:15px;">🎙</div>
          <div style="position:absolute;bottom:13px;left:13px;width:34px;height:34px;border-radius:8px;background:rgba(59,130,246,.1);border:1px solid rgba(59,130,246,.22);display:flex;align-items:center;justify-content:center;font-size:15px;">🎬</div>
        </div>
        <div class="hf hf1">50+ Projects ✦</div>
        <div class="hf hf2">📍 Pekanbaru, Riau</div>
      </div>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="mqbar">
  <div style="overflow:hidden;">
    <div class="mqtrack">
      <div class="mqi"><span class="mqv">50+</span><span class="mql">Design Projects</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">49</span><span class="mql">Video Produced (RRI)</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">1.200</span><span class="mql">Followers Growth</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">3.76</span><span class="mql">IPK</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">2+</span><span class="mql">Tahun Pengalaman</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">50+</span><span class="mql">Design Projects</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">49</span><span class="mql">Video Produced (RRI)</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">1.200</span><span class="mql">Followers Growth</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">3.76</span><span class="mql">IPK</span><span class="mqs">·</span></div>
      <div class="mqi"><span class="mqv">2+</span><span class="mql">Tahun Pengalaman</span><span class="mqs">·</span></div>
    </div>
  </div>
</div>

<!-- ABOUT -->
<section id="about">
  <div class="sec">
    <div class="fu">
      <div class="sec-label"><span>About</span></div>
      <h2 class="sec-title syne">Seorang Creative Worker<br><span class="ac">yang berdedikasi.</span></h2>
    </div>
    <div class="about-wrap">
      <div class="about-l fu" style="transition-delay:.1s">
        <p class="atxt">Fresh graduate Ilmu Komunikasi (IPK 3.76) dengan konsentrasi Broadcasting dan lebih dari 2 tahun pengalaman aktif di bidang desain grafis, produksi konten, dan video editing.</p>
        <p class="atxt">Berpengalaman langsung di lembaga penyiaran nasional (RRI Pekanbaru) dan instansi pemerintah (Kantor Imigrasi), dengan rekam jejak kepemimpinan tim kreatif di radio kampus SUSKA FM.</p>
        <p class="atxt">Mampu mengerjakan proyek end-to-end mulai dari perencanaan konten, desain visual, video editing, hingga publikasi di media sosial.</p>
        <div class="edu-row">
          <div class="edu-i"><div class="edu-y">2021</div><div class="edu-l">Mulai Kuliah</div></div>
          <div class="edu-div"></div>
          <div class="edu-i"><div class="edu-y">2025</div><div class="edu-l">Lulus S.I.Kom</div></div>
        </div>
        <div class="ipk-box">
          <div class="ipk-val">3.76</div>
          <div class="ipk-lbl">IPK / 4.00<br><span style="font-size:11px;color:var(--accent);">UIN Sultan Syarif Kasim Riau</span></div>
        </div>
        <p style="font-size:11px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.09em;margin-bottom:12px;">Soft Skills</p>
        <div class="str-pills">
          <span class="pill">Berpikir Kritis</span><span class="pill">Problem Solving</span><span class="pill">Leadership</span><span class="pill">Kolaborasi Tim</span><span class="pill">Manajemen Waktu</span><span class="pill">Adaptasi Cepat</span><span class="pill">Scriptwriting</span><span class="pill">Voice Over</span>
        </div>
      </div>
      <div class="about-r fu" style="transition-delay:.2s">
        <div class="sg">
          <div class="sg-title">Desain Grafis</div>
          <div class="pills">
            <span class="po">Adobe Photoshop</span><span class="po">Adobe Illustrator</span><span class="po">Canva</span><span class="po">Pixellab</span><span class="po">Snapseed</span>
          </div>
        </div>
        <div class="sg">
          <div class="sg-title">Video &amp; Audio</div>
          <div class="pills">
            <span class="po">Adobe Premiere Pro</span><span class="po">CapCut</span><span class="po">VN</span><span class="po">Adobe Audition</span>
          </div>
        </div>
        <div class="sg">
          <div class="sg-title">Konten &amp; Sosmed</div>
          <div class="pills">
            <span class="po">Content Planning</span><span class="po">Copywriting</span><span class="po">Scriptwriting</span><span class="po">Social Media Mgmt</span><span class="po">Voice Over</span>
          </div>
        </div>
        <div class="sg">
          <div class="sg-title">Administrasi &amp; Tools</div>
          <div class="pills">
            <span class="po">Google Workspace</span><span class="po">Microsoft Office</span><span class="po">Korespondensi Formal</span><span class="po">Manajemen Dokumen</span>
          </div>
        </div>
        <div class="sg">
          <div class="sg-title">Bahasa</div>
          <div class="pills">
            <span class="po">Bahasa Indonesia (Fasih)</span><span class="po">Bahasa Inggris (Pasif)</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PORTFOLIO -->
<section id="portfolio">
  <div class="sec">
    <div class="fu">
      <div class="sec-label"><span>Portfolio</span></div>
      <div style="display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:28px;flex-wrap:wrap;gap:20px;">
        <h2 class="sec-title syne" style="margin-bottom:0;">Karya<span class="ac">.</span></h2>
        <button class="edit-section-btn" onclick="openAddModal()">✏ Tambah / Edit Karya</button>
      </div>
      <div class="filter-bar" id="filterBar">
        <button class="fb active" onclick="filterP('all',this)">Semua</button>
        <button class="fb" onclick="filterP('Desain Grafis',this)">Desain Grafis</button>
        <button class="fb" onclick="filterP('Video Editing',this)">Video</button>
        <button class="fb" onclick="filterP('Photography',this)">Foto</button>
        <button class="fb" onclick="filterP('Branding & Logo',this)">Branding</button>
        <button class="fb" onclick="filterP('Content Campaign',this)">Campaign</button>
        <button class="fb" onclick="filterP('Social Media',this)">Sosmed</button>
      </div>
    </div>
    <div class="pgrid" id="pgrid"></div>
    <div class="porto-cta fu">
      <p>Lihat seluruh karya di Google Drive</p>
      <a href="https://drive.google.com/drive/folders/1Ma9oogkMMjpIKfhXgT2olmNvHJWHW8OF" target="_blank"><button class="btn btn-ghost">View Full Portfolio →</button></a>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="sec">
    <div class="fu">
      <div class="sec-label"><span>Experience</span></div>
      <div style="display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:56px;flex-wrap:wrap;gap:16px;">
        <h2 class="sec-title syne" style="margin-bottom:0;">Pengalaman<span class="ac">.</span></h2>
        <button class="edit-section-btn" style="margin-bottom:0;" onclick="openExpModal(null)">+ Tambah Pengalaman</button>
      </div>
    </div>
    <div class="tl" id="expTimeline"></div>
  </div>
</section>

<!-- CV SECTION -->
<section id="cv-section" style="padding:96px 5%;background:var(--bg2);">
  <div class="sec">
    <div class="fu">
      <div class="sec-label"><span>Curriculum Vitae</span></div>
      <div style="display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:56px;flex-wrap:wrap;gap:16px;">
        <h2 class="sec-title syne" style="margin-bottom:0;">Download CV<span class="ac">.</span></h2>
      </div>
    </div>
    <div class="cv-wrap fu" style="transition-delay:.1s">
      <div class="cv-preview">
        <div class="cv-preview-box" id="cvPreviewBox">
          <div class="cv-empty" id="cvEmpty">
            <div class="cv-empty-icon">📄</div>
            <p>Belum ada CV yang diupload.<br>Upload PDF CV kamu di sini.</p>
          </div>
          <iframe id="cvIframe" style="display:none;width:100%;height:520px;border:none;"></iframe>
        </div>
      </div>
      <div class="cv-info">
        <div class="cv-info-card">
          <div class="ci-lbl">Nama</div>
          <div class="val">Khairul</div>
          <div class="sub">S.I.Kom · IPK 3.76</div>
        </div>
        <div class="cv-info-card">
          <div class="ci-lbl">Spesialisasi</div>
          <div class="val">Graphic Designer</div>
          <div class="sub">Video Editor · Content Creator</div>
        </div>
        <div class="cv-info-card">
          <div class="ci-lbl">Pendidikan</div>
          <div class="val">UIN Sultan Syarif Kasim Riau</div>
          <div class="sub">S1 Ilmu Komunikasi — Broadcasting · 2021–2025</div>
        </div>
        <div class="cv-upload-area" style="margin-bottom:12px;">
          <input type="file" accept="application/pdf" id="cvFileInput" onchange="uploadCV(this)">
          <div class="ico">⬆</div>
          <p id="cvUploadLabel">Upload CV (PDF)</p>
        </div>
        <button class="cv-dl-btn" id="cvDownloadBtn" disabled onclick="downloadCV()">
          ⬇ Download CV
        </button>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="sec">
    <div class="fu">
      <div class="sec-label"><span>Contact</span></div>
      <h2 class="sec-title syne">Let's Work<br><span class="ac">Together.</span></h2>
      <p style="font-size:15px;color:var(--muted);max-width:440px;margin-bottom:20px;margin-top:-36px;line-height:1.8;">Tertarik berkolaborasi? Hubungi saya langsung atau isi form di bawah.</p>
      <button class="edit-section-btn" onclick="openContactEdit()">✏ Edit Info Kontak</button>
    </div>
    <div class="contact-wrap">
      <div class="cform fu" style="transition-delay:.1s">
        <div class="fsuccess" id="fsuccess"><div class="ico">✅</div><p>Pesan terkirim!</p><span>Terima kasih — saya akan segera membalas.</span></div>
        <form id="cform" onsubmit="submitForm(event)">
          <div class="frow">
            <div class="fg"><label>Nama</label><input type="text" placeholder="Nama Anda" required></div>
            <div class="fg"><label>Email</label><input type="email" placeholder="email@anda.com" required></div>
          </div>
          <div class="fg full"><label>Subject</label><input type="text" placeholder="Tentang apa?" required></div>
          <div class="fg full"><label>Pesan</label><textarea rows="5" placeholder="Halo Khairul, saya ingin..." required></textarea></div>
          <button type="submit" class="btn btn-primary">Kirim Pesan →</button>
        </form>
      </div>
      <div class="cinfo fu" style="transition-delay:.2s" id="contactInfo">
        <div class="ci-item"><div class="ci-icon">✉</div><div><div class="ci-lbl">Email</div><div class="ci-val"><a href="mailto:Khaiirul70@gmail.com" id="disp-email">Khaiirul70@gmail.com</a></div></div></div>
        <div class="ci-item"><div class="ci-icon">💬</div><div><div class="ci-lbl">WhatsApp</div><div class="ci-val" id="disp-wa">+62 895-1272-7405</div></div></div>
        <div class="ci-item"><div class="ci-icon">📷</div><div><div class="ci-lbl">Instagram</div><div class="ci-val"><a href="https://instagram.com/khairi03hn" target="_blank" id="disp-ig">@khairi03hn</a></div></div></div>
        <div class="ci-item"><div class="ci-icon">📍</div><div><div class="ci-lbl">Lokasi</div><div class="ci-val" id="disp-loc">Pekanbaru, Riau, Indonesia</div></div></div>
        <div class="edu-box">
          <div class="org">UIN Sultan Syarif Kasim Riau</div>
          <div class="major">S1 Ilmu Komunikasi — Broadcasting</div>
          <div class="period">2021 – 2025 · IPK 3.76 / 4.00</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="foot">
    <div class="nav-logo syne" onclick="goTo('home')" style="font-size:18px;cursor:pointer;">K<span style="color:var(--accent);">.</span></div>
    <p class="foot-copy">© 2025 Khairul · Graphic Designer · Video Editor · Content Creator</p>
    <div class="foot-links">
      <span class="foot-link" onclick="goTo('home')">Home</span>
      <span class="foot-link" onclick="goTo('portfolio')">Portfolio</span>
      <span class="foot-link" onclick="goTo('contact')">Contact</span>
    </div>
  </div>
</footer>

<a href="https://wa.me/6289512727405" class="float-wa" title="Chat WhatsApp">💬</a>
<button class="back-top" id="backTop" onclick="window.scrollTo({top:0,behavior:'smooth'})">↑</button>

<!-- ADD/EDIT PORTFOLIO MODAL -->
<div class="modal-overlay" id="portfolioModal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title syne" id="modalTitle">Tambah Karya</div>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="mform-group">
      <label>Judul Karya *</label>
      <input type="text" id="f-title" placeholder="Nama proyek / karya">
    </div>
    <div class="mrow">
      <div class="mform-group">
        <label>Kategori *</label>
        <select id="f-cat">
          <option value="Desain Grafis">Desain Grafis</option>
          <option value="Video Editing">Video Editing</option>
          <option value="Photography">Photography</option>
          <option value="Branding & Logo">Branding &amp; Logo</option>
          <option value="Content Campaign">Content Campaign</option>
          <option value="Social Media">Social Media</option>
        </select>
      </div>
      <div class="mform-group">
        <label>Tahun</label>
        <input type="text" id="f-year" placeholder="2024">
      </div>
    </div>
    <div class="mform-group">
      <label>Deskripsi</label>
      <textarea id="f-desc" rows="3" placeholder="Ceritakan tentang karya ini..."></textarea>
    </div>
    <div class="mform-group">
      <label>Tools (pisah dengan koma)</label>
      <input type="text" id="f-tools" placeholder="Canva, Photoshop, CapCut">
    </div>
    <div class="mform-group">
      <label>Thumbnail / Gambar Karya</label>
      <div class="thumb-upload" id="thumbUploadBox">
        <input type="file" accept="image/*" id="f-img" onchange="previewThumb(this)">
        <div id="thumbPlaceholder">
          <div style="font-size:28px;margin-bottom:8px;">🖼</div>
          <div style="font-size:13px;color:var(--muted);">Klik atau drag gambar ke sini</div>
          <div style="font-size:11px;color:var(--muted);margin-top:4px;">JPG, PNG, WEBP · Maks 5MB</div>
        </div>
        <img id="thumbPreview" class="thumb-preview" alt="preview">
      </div>
    </div>
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:14px;">
      <input type="checkbox" id="f-feat" style="width:16px;height:16px;accent-color:var(--accent);">
      <label for="f-feat" style="font-size:13px;font-weight:500;cursor:pointer;">Tandai sebagai Featured</label>
    </div>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeModal()">Batal</button>
      <button class="btn btn-primary" onclick="saveCard()">Simpan Karya</button>
    </div>
  </div>
</div>

<!-- EDIT CONTACT MODAL -->
<div class="modal-overlay" id="contactModal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title syne">Edit Info Kontak</div>
      <button class="modal-close" onclick="closeContactModal()">✕</button>
    </div>
    <div class="mform-group">
      <label>Email</label>
      <input type="email" id="ce-email" placeholder="email@anda.com">
    </div>
    <div class="mform-group">
      <label>Nomor WhatsApp (format internasional)</label>
      <input type="text" id="ce-wa" placeholder="6289512727405">
    </div>
    <div class="mform-group">
      <label>Instagram (tanpa @)</label>
      <input type="text" id="ce-ig" placeholder="khairi03hn">
    </div>
    <div class="mform-group">
      <label>Lokasi</label>
      <input type="text" id="ce-loc" placeholder="Pekanbaru, Riau, Indonesia">
    </div>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeContactModal()">Batal</button>
      <button class="btn btn-primary" onclick="saveContact()">Simpan</button>
    </div>
  </div>
</div>

<script>
var projects=[
  {id:1,title:"SUSKA FM Social Media",cat:"Social Media",year:"2023–2025",desc:"Visual identity dan content creation lengkap untuk radio kampus UIN Suska Riau. Berkontribusi pada pertumbuhan 1.200 followers dalam 2–3 bulan.",tools:["Canva","Photoshop","CapCut"],feat:true,img:""},
  {id:2,title:"RRI – Produksi 49 Video & Iklan",cat:"Video Editing",year:"2024",desc:"Memproduksi 49 konten video dan iklan radio dalam 2 bulan di RRI Pekanbaru — ILM, filler siaran, promo Bintang Radio, dan iklan KPU.",tools:["Premiere Pro","Audition"],feat:true,img:""},
  {id:3,title:"Logo Design Collection",cat:"Branding & Logo",year:"2022–2024",desc:"Koleksi desain logo: DOTD (Qur'an of The Day), Chips Pisang, 2FM, Voice Over studio, M2R, Kukerta DRM, dan beberapa brand lainnya.",tools:["Illustrator","Photoshop"],feat:true,img:""},
  {id:4,title:"KKN Rimba Makmur – Identitas Visual",cat:"Desain Grafis",year:"2024",desc:"Merancang identitas visual program KKN: logo, template feed media sosial, dan video dokumentasi kegiatan di Desa Rimba Makmur.",tools:["Canva","CapCut"],feat:false,img:""},
  {id:5,title:"LPRPM Campaign Design",cat:"Social Media",year:"2022–2023",desc:"Kampanye visual media sosial LPRPM: Hari Masyarakat Adat Internasional, Hari Olahraga Nasional, dan event organisasi lainnya.",tools:["Canva","Illustrator"],feat:false,img:""},
  {id:6,title:"Pocari Sweat Mock Campaign",cat:"Content Campaign",year:"2023",desc:"Mock campaign Pocari Sweat dengan pesan athlete-focused, visual storytelling, dan aset desain berbranding lengkap.",tools:["Canva","Photoshop"],feat:false,img:""},
  {id:7,title:"Fotografi Dokumentasi",cat:"Photography",year:"2022–2024",desc:"Fotografi dokumenter dan editorial — budaya, kuliner, street photography, dan human interest dari berbagai kegiatan dan event.",tools:["Kamera","Lightroom","Snapseed"],feat:false,img:""},
  {id:8,title:"Konten Imigrasi Bagansiapiapi",cat:"Desain Grafis",year:"2025–2026",desc:"Merancang infografis dan video pendek untuk menginformasikan layanan keimigrasian kepada masyarakat Rokan Hilir.",tools:["Photoshop","Canva","CapCut"],feat:false,img:""}
];

var editId=null;
var currentFilter='all';

var catEmoji={
  "Desain Grafis":"🎨","Video Editing":"🎬","Photography":"📷",
  "Branding & Logo":"✦","Content Campaign":"📣","Social Media":"📱"
};
var catBg={
  "Desain Grafis":"rgba(59,130,246,.07)","Video Editing":"rgba(16,185,129,.07)",
  "Photography":"rgba(20,184,166,.07)","Branding & Logo":"rgba(139,92,246,.07)",
  "Content Campaign":"rgba(245,158,11,.07)","Social Media":"rgba(239,68,68,.07)"
};

function renderPortfolio(){
  var grid=document.getElementById('pgrid');
  grid.innerHTML='';
  var shown=projects.filter(function(p){return currentFilter==='all'||p.cat===currentFilter;});
  shown.forEach(function(p,i){
    var div=document.createElement('div');
    div.className='pcard fu';
    div.dataset.id=p.id;
    div.dataset.cat=p.cat;
    div.style.transitionDelay=(i*0.07)+'s';

    var thumbContent=p.img
      ?'<img src="'+p.img+'" alt="'+p.title+'" style="width:100%;height:100%;object-fit:cover;">'
      :'<span class="pthumb-placeholder">'+(catEmoji[p.cat]||'🖼')+'</span>';
    var featBadge=p.feat?'<span class="feat-badge">Featured</span>':'';
    var toolsHtml=p.tools.map(function(t){return'<span class="ptool">'+t+'</span>';}).join('');

    div.innerHTML=
      '<div class="pthumb" style="background:'+catBg[p.cat]+'">'
        +thumbContent+featBadge
        +'<div class="pcard-actions">'
          +'<button class="pact-btn" onclick="editCard('+p.id+',event)">✏ Edit</button>'
          +'<button class="pact-btn del" onclick="deleteCard('+p.id+',event)">✕ Hapus</button>'
        +'</div>'
      +'</div>'
      +'<div class="pbody">'
        +'<div class="pmeta"><span class="pcat">'+p.cat+'</span><span class="pyear">· '+p.year+'</span></div>'
        +'<div class="ptitle">'+p.title+'</div>'
        +'<div class="pdesc">'+p.desc+'</div>'
        +'<div class="ptools">'+toolsHtml+'</div>'
      +'</div>';
    grid.appendChild(div);
  });

  var addBtn=document.createElement('div');
  addBtn.className='add-card';
  addBtn.onclick=function(){openAddModal();};
  addBtn.innerHTML='<div class="add-card-icon">+</div><div class="add-card-lbl">Tambah Karya Baru</div>';
  grid.appendChild(addBtn);

  setTimeout(function(){
    document.querySelectorAll('#pgrid .fu').forEach(function(el){
      observer.observe(el);
    });
  },50);
}

function filterP(cat,btn){
  currentFilter=cat;
  document.querySelectorAll('.fb').forEach(function(b){b.classList.remove('active');});
  btn.classList.add('active');
  renderPortfolio();
}

function openAddModal(){
  editId=null;
  document.getElementById('modalTitle').textContent='Tambah Karya';
  document.getElementById('f-title').value='';
  document.getElementById('f-cat').value='Desain Grafis';
  document.getElementById('f-year').value='';
  document.getElementById('f-desc').value='';
  document.getElementById('f-tools').value='';
  document.getElementById('f-feat').checked=false;
  document.getElementById('thumbPreview').style.display='none';
  document.getElementById('thumbPlaceholder').style.display='block';
  document.getElementById('f-img').value='';
  document.getElementById('portfolioModal').classList.add('open');
}

function editCard(id,e){
  e.stopPropagation();
  var p=projects.find(function(x){return x.id===id;});
  if(!p) return;
  editId=id;
  document.getElementById('modalTitle').textContent='Edit Karya';
  document.getElementById('f-title').value=p.title;
  document.getElementById('f-cat').value=p.cat;
  document.getElementById('f-year').value=p.year;
  document.getElementById('f-desc').value=p.desc;
  document.getElementById('f-tools').value=p.tools.join(', ');
  document.getElementById('f-feat').checked=p.feat;
  if(p.img){
    document.getElementById('thumbPreview').src=p.img;
    document.getElementById('thumbPreview').style.display='block';
    document.getElementById('thumbPlaceholder').style.display='none';
  } else {
    document.getElementById('thumbPreview').style.display='none';
    document.getElementById('thumbPlaceholder').style.display='block';
  }
  document.getElementById('portfolioModal').classList.add('open');
}

function deleteCard(id,e){
  e.stopPropagation();
  if(!confirm('Hapus karya ini?')) return;
  projects=projects.filter(function(p){return p.id!==id;});
  renderPortfolio();
}

function previewThumb(input){
  if(input.files&&input.files[0]){
    var reader=new FileReader();
    reader.onload=function(ev){
      var prev=document.getElementById('thumbPreview');
      prev.src=ev.target.result;
      prev.style.display='block';
      document.getElementById('thumbPlaceholder').style.display='none';
    };
    reader.readAsDataURL(input.files[0]);
  }
}

function saveCard(){
  var title=document.getElementById('f-title').value.trim();
  if(!title){alert('Judul karya wajib diisi!');return;}
  var img=document.getElementById('thumbPreview').style.display!=='none'?document.getElementById('thumbPreview').src:'';
  var toolsRaw=document.getElementById('f-tools').value;
  var tools=toolsRaw.split(',').map(function(t){return t.trim();}).filter(Boolean);
  if(editId!==null){
    var p=projects.find(function(x){return x.id===editId;});
    if(p){
      p.title=title;
      p.cat=document.getElementById('f-cat').value;
      p.year=document.getElementById('f-year').value||'2024';
      p.desc=document.getElementById('f-desc').value;
      p.tools=tools;
      p.feat=document.getElementById('f-feat').checked;
      if(img) p.img=img;
    }
  } else {
    projects.push({
      id:Date.now(),
      title:title,
      cat:document.getElementById('f-cat').value,
      year:document.getElementById('f-year').value||'2024',
      desc:document.getElementById('f-desc').value,
      tools:tools,
      feat:document.getElementById('f-feat').checked,
      img:img
    });
  }
  closeModal();
  renderPortfolio();
}

function closeModal(){document.getElementById('portfolioModal').classList.remove('open');}

function openContactEdit(){
  document.getElementById('ce-email').value=document.getElementById('disp-email').textContent;
  document.getElementById('ce-wa').value='6289512727405';
  document.getElementById('ce-ig').value=document.getElementById('disp-ig').textContent.replace('@','');
  document.getElementById('ce-loc').value=document.getElementById('disp-loc').textContent;
  document.getElementById('contactModal').classList.add('open');
}

function saveContact(){
  var email=document.getElementById('ce-email').value.trim();
  var wa=document.getElementById('ce-wa').value.trim();
  var ig=document.getElementById('ce-ig').value.trim();
  var loc=document.getElementById('ce-loc').value.trim();
  if(email){
    var el=document.getElementById('disp-email');
    el.textContent=email;
    el.href='mailto:'+email;
  }
  if(wa){
    document.getElementById('disp-wa').textContent='+'+wa.replace(/[^0-9]/g,'');
    document.querySelector('.float-wa').href='https://wa.me/'+wa.replace(/[^0-9]/g,'');
  }
  if(ig){
    var el2=document.getElementById('disp-ig');
    el2.textContent='@'+ig;
    el2.href='https://instagram.com/'+ig;
  }
  if(loc) document.getElementById('disp-loc').textContent=loc;
  closeContactModal();
}

function closeContactModal(){document.getElementById('contactModal').classList.remove('open');}

document.querySelectorAll('.modal-overlay').forEach(function(ov){
  ov.addEventListener('click',function(e){
    if(e.target===ov){
      closeModal();closeContactModal();
    }
  });
});

function submitForm(e){
  e.preventDefault();
  document.getElementById('cform').style.display='none';
  document.getElementById('fsuccess').classList.add('show');
  setTimeout(function(){
    document.getElementById('fsuccess').classList.remove('show');
    document.getElementById('cform').style.display='block';
    document.getElementById('cform').reset();
  },4000);
}

var dark=false;
function toggleDark(){
  dark=!dark;
  document.documentElement[dark?'setAttribute':'removeAttribute']('data-dark','');
  document.getElementById('darkBtn').textContent=dark?'☀':'☽';
}

var mOpen=false;
function toggleMenu(){
  mOpen=!mOpen;
  document.getElementById('mmenu').classList[mOpen?'add':'remove']('open');
}

window.addEventListener('scroll',function(){
  var y=window.scrollY;
  document.getElementById('nav').classList[y>50?'add':'remove']('scrolled');
  document.getElementById('backTop').classList[y>400?'add':'remove']('show');
  var secs=['home','about','portfolio','experience','contact'];
  var cur='home';
  secs.forEach(function(id){
    var el=document.getElementById(id);
    if(el&&y>=el.offsetTop-120) cur=id;
  });
  document.querySelectorAll('.nav-link').forEach(function(l){
    l.classList.remove('active');
    if(l.getAttribute('onclick')&&l.getAttribute('onclick').includes("'"+cur+"'")) l.classList.add('active');
  });
});

function goTo(id){
  var el=document.getElementById(id);
  if(el) el.scrollIntoView({behavior:'smooth'});
  if(mOpen) toggleMenu();
}

var observer=new IntersectionObserver(function(entries){
  entries.forEach(function(en){
    if(en.isIntersecting) en.target.classList.add('vis');
  });
},{threshold:0.1});
document.querySelectorAll('.fu').forEach(function(el){observer.observe(el);});

renderPortfolio();
</script>
</body>
</html>
