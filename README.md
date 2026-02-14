<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>For Addy — Valentine</title>
<style>
  :root{
    --bg1: #f8eafc;
    --bg2: #fff0f6;
    --accent: #ff4da6;
    --accent-2: #ff7ab6;
    --muted: #6b546e;
  }
  html,body{
    height:100%;
    margin:0;
    font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: radial-gradient(1200px 600px at 10% 10%, rgba(255,122,182,0.08), transparent),
                radial-gradient(900px 500px at 90% 90%, rgba(255,77,166,0.06), transparent),
                linear-gradient(180deg,var(--bg1),var(--bg2));
    display:flex;
    align-items:center;
    justify-content:center;
  }

  .card {
    width: min(760px, 92vw);
    max-width:760px;
    background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,249,253,0.95));
    border-radius:20px;
    box-shadow: 0 20px 60px rgba(107,84,110,0.18);
    padding:36px;
    position:relative;
    overflow:hidden;
  }

  .header {
    display:flex;
    gap:18px;
    align-items:center;
  }

  .avatar {
    width:84px;
    height:84px;
    border-radius:50%;
    background: conic-gradient(from 200deg, #ffd5f0, #ffb3df, #ffd5f0);
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:40px;
    color:#7a3d61;
    box-shadow: 0 6px 18px rgba(255,77,166,0.12), inset 0 -6px 14px rgba(255,255,255,0.5);
    flex-shrink:0;
  }

  .title {
    font-size:20px;
    color:var(--muted);
    line-height:1.05;
  }
  .title .to { display:block; font-weight:600; font-size:18px; color:#6b2d56; }
  .title .msg { color:#8a6a83; font-size:14px; margin-top:6px; }

  .scene {
    margin-top:22px;
    display:flex;
    align-items:center;
    gap:28px;
  }

  .message {
    flex:1;
    color:#4b2f45;
    font-size:18px;
    line-height:1.4;
  }

  .buttons {
    width:220px;
    display:flex;
    flex-direction:column;
    gap:12px;
    align-items:center;
    position:relative;
  }

  button {
    font-size:16px;
    padding:12px 18px;
    border-radius:999px;
    border:0;
    cursor:pointer;
    min-width:160px;
    transition: transform .18s cubic-bezier(.2,.9,.3,1), box-shadow .18s;
    box-shadow: 0 8px 22px rgba(107,84,110,0.08);
    user-select:none;
    -webkit-tap-highlight-color: transparent;
  }

  button:active { transform: translateY(1px) scale(.995); }

  #yesBtn{
    background: linear-gradient(90deg, var(--accent), var(--accent-2));
    color:white;
    font-weight:700;
    letter-spacing: .4px;
  }

  #yesBtn.played {
    transform: scale(1.02);
    box-shadow: 0 18px 40px rgba(255,77,166,0.22);
  }

  #noBtn{
    background: transparent;
    border: 2px solid rgba(107,84,110,0.12);
    color: var(--muted);
    position: absolute;
    left: 30px;
    top: 0;
    min-width:120px;
    width:120px;
  }

  /* decorative hearts */
  .hearts {
    pointer-events:none;
    position:absolute;
    inset:0;
    overflow:hidden;
  }

  .footer {
    margin-top:18px;
    font-size:13px;
    color:#805b73;
  }

  /* Confetti canvas full-cover */
  canvas#confetti {
    position:absolute;
    left:0;
    top:0;
    width:100%;
    height:100%;
    pointer-events:none;
  }

  @media (max-width:560px) {
    .scene { flex-direction:column; gap:18px; }
    .buttons { width:100%; flex-direction:row; justify-content:center; gap:14px; }
    #noBtn { position:static; left:auto; top:auto; }
  }
</style>
</head>
<body>
<div class="card" role="region" aria-label="Valentine card for Addy">
  <div class="header">
    <div class="avatar" aria-hidden="true">A</div>
    <div class="title" aria-hidden="false">
      <span class="to">For Addy</span>
      <span class="msg">Will you be my Valentine? — pick one with a gentle tap.</span>
    </div>
  </div>

  <div class="scene">
    <div class="message" id="message">
      The stars have been whispering your name. Choose your reply below and watch a little magic happen.
    </div>

    <div class="buttons" id="btnArea" aria-hidden="false">
      <button id="yesBtn" type="button" aria-label="Say Yes">Yes</button>
      <button id="noBtn" type="button" aria-label="Try to say No">No</button>
    </div>
  </div>

  <div class="footer">Love, Someone who adores you.</div>

  <div class="hearts" aria-hidden="true">
    <canvas id="confetti"></canvas>
  </div>
</div>

<script>
/*
  Behavior:
  - The "No" button dodges whenever a pointer gets near or when touch starts.
  - The "Yes" button triggers a heart-confetti burst and reveals a big "I Love You".
  - Prevent the "No" button from being clicked; it always moves away.
*/

(function(){
  const card = document.querySelector('.card');
  const btnArea = document.getElementById('btnArea');
  const yesBtn = document.getElementById('yesBtn');
  const noBtn = document.getElementById('noBtn');
  const message = document.getElementById('message');
  const canvas = document.getElementById('confetti');

  // Resize canvas to container
  function resizeCanvas(){
    const rect = card.getBoundingClientRect();
    canvas.width = Math.floor(rect.width * devicePixelRatio);
    canvas.height = Math.floor(rect.height * devicePixelRatio);
    canvas.style.width = rect.width + 'px';
    canvas.style.height = rect.height + 'px';
    ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
  }

  const ctx = canvas.getContext('2d');
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  // Utility: random
  function rand(a,b){ return a + Math.random()*(b-a); }
  function clamp(v,a,b){ return Math.max(a, Math.min(b, v)); }

  // Keep "No" button within btnArea bounds and dodge logic
  function placeNoAt(x, y){
    const areaRect = btnArea.getBoundingClientRect();
    const noRect = noBtn.getBoundingClientRect();
    const parentRect = card.getBoundingClientRect();

    // compute local positions relative to btnArea
    let left = x - areaRect.left - noRect.width/2;
    let top = y - areaRect.top - noRect.height/2;

    // if small screens where noBtn is static, still reposition inside btnArea
    left = clamp(left, 6, areaRect.width - noRect.width - 6);
    top = clamp(top, -6, areaRect.height - noRect.height + 6);

    noBtn.style.transform = `translate(${left}px, ${top}px)`;
  }

  // Random safe spot avoiding the pointer
  function dodgeFrom(pointerX, pointerY){
    const areaRect = btnArea.getBoundingClientRect();
    const margin = 12;
    const attempts = 12;
    for(let i=0;i<attempts;i++){
      const rx = rand(margin, areaRect.width - noBtn.offsetWidth - margin);
      const ry = rand(-6, areaRect.height - noBtn.offsetHeight + 6);
      const candidateX = areaRect.left + rx + noBtn.offsetWidth/2;
      const candidateY = areaRect.top + ry + noBtn.offsetHeight/2;
      const dx = candidateX - pointerX;
      const dy = candidateY - pointerY;
      const dist = Math.hypot(dx,dy);
      if(dist > Math.max(90, Math.min(220, 120 + Math.random()*60))){
        noBtn.style.transition = 'transform 0.22s cubic-bezier(.2,.9,.3,1)';
        noBtn.style.pointerEvents = 'auto';
        noBtn.style.transform = `translate(${rx}px, ${ry}px)`;
        return;
      }
    }
    // fallback: jump to a random corner
    const corners = [
      [10, -6],
      [areaRect.width - noBtn.offsetWidth - 10, -6],
      [10, areaRect.height - noBtn.offsetHeight - 6],
      [areaRect.width - noBtn.offsetWidth - 10, areaRect.height - noBtn.offsetHeight - 6]
    ];
    const c = corners[Math.floor(Math.random()*corners.length)];
    noBtn.style.transform = `translate(${c[0]}px, ${c[1]}px)`;
  }

  // On pointer move near the noBtn, dodge
  let lastAvoid = 0;
  function handlePointer(e){
    const now = performance.now();
    if(now - lastAvoid < 120) return; // throttle
    const pX = e.clientX;
    const pY = e.clientY;
    const rect = noBtn.getBoundingClientRect();
    const dist = Math.hypot((rect.left + rect.width/2) - pX, (rect.top + rect.height/2) - pY);
    if(dist < Math.max(120, rect.width*1.6)){
      lastAvoid = now;
      dodgeFrom(pX, pY);
    }
  }

  // For touch devices: on touchstart on the noBtn area, dodge immediately
  function handleTouchStart(e){
    const touch = e.touches[0] || e.changedTouches[0];
    if(!touch) return;
    handlePointer({clientX: touch.clientX, clientY: touch.clientY});
  }

  // Prevent clicking No: force dodge and cancel default action
  noBtn.addEventListener('click', function(ev){
    ev.preventDefault();
    ev.stopPropagation();
    const fake = { clientX: ev.clientX, clientY: ev.clientY };
    dodgeFrom(fake.clientX, fake.clientY);
  }, {passive:false});

  // Pointer listeners on whole card
  card.addEventListener('pointermove', handlePointer);
  card.addEventListener('touchstart', handleTouchStart, {passive:true});
  // also on pointerenter for accessibility
  noBtn.addEventListener('pointerenter', function(e){ handlePointer(e); });

  // Initialize no button position (left side)
  function initNoPosition(){
    noBtn.style.transition = 'transform 0.3s cubic-bezier(.2,.9,.3,1)';
    // place near left top of button area initially
    const areaRect = btnArea.getBoundingClientRect();
    const rx = 14;
    const ry = -2;
    noBtn.style.transform = `translate(${rx}px, ${ry}px)`;
  }
  initNoPosition();

  // CONFETTI: simple hearts + circles emitter
  const particles = [];
  let confettiActive = false;

  function spawnConfetti(x, y){
    confettiActive = true;
    const count = 36;
    for(let i=0;i<count;i++){
      const angle = rand(-Math.PI*0.9, -Math.PI*0.1);
      const speed = rand(2,9);
      const size = rand(8,18);
      const life = rand(1200,2400);
      const hue = Math.floor(rand(330,355));
      const shape = Math.random() < 0.56 ? 'heart' : 'circle';
      particles.push({
        x, y,
        vx: Math.cos(angle)*speed,
        vy: Math.sin(angle)*speed,
        size, life, age:0,
        color: `hsl(${hue}deg 90% 64%)`,
        shape,
        rot: rand(0,Math.PI*2),
        vr: rand(-0.09,0.09)
      });
    }
    runConfetti();
  }

  let animReq = null;
  function runConfetti(){
    if(animReq) return;
    let last = performance.now();
    function frame(now){
      const dt = now - last;
      last = now;
      update(dt);
      draw();
      if(particles.length > 0) animReq = requestAnimationFrame(frame);
      else { cancelAnimationFrame(animReq); animReq = null; confettiActive = false; clearCanvas(); }
    }
    animReq = requestAnimationFrame(frame);
  }

  function update(dt){
    for(let i=particles.length-1;i>=0;i--){
      const p = particles[i];
      p.age += dt;
      const t = p.age / p.life;
      // gravity + air resistance
      p.vy += 0.02 * (1 + t*2) * dt/16;
      p.vx *= 0.997;
      p.vy *= 0.999;
      p.x += p.vx * (dt/16);
      p.y += p.vy * (dt/16);
      p.rot += p.vr * (dt/16);
      if(p.age > p.life) particles.splice(i,1);
    }
  }

  function clearCanvas(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
  }

  function draw(){
    clearCanvas();
    const r = card.getBoundingClientRect();
    for(const p of particles){
      ctx.save();
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillStyle = p.color;
      if(p.shape === 'heart') drawHeart(ctx, 0, 0, p.size);
      else drawCircle(ctx, 0, 0, p.size);
      ctx.restore();
    }
  }

  function drawCircle(ctx,x,y,size){
    ctx.beginPath();
    ctx.arc(x,y,size/2,0,Math.PI*2);
    ctx.fill();
  }

  function drawHeart(ctx,x,y,size){
    const s = size/16;
    ctx.beginPath();
    ctx.moveTo(0, -6*s);
    ctx.bezierCurveTo(4*s, -14*s, 18*s, -12*s, 18*s, -2*s);
    ctx.bezierCurveTo(18*s, 8*s, 8*s, 14*s, 0, 18*s);
    ctx.bezierCurveTo(-8*s, 14*s, -18*s, 8*s, -18*s, -2*s);
    ctx.bezierCurveTo(-18*s, -12*s, -4*s, -14*s, 0, -6*s);
    ctx.closePath();
    ctx.fill();
  }

  function triggerCelebration(){
    if(confettiActive) return;
    yesBtn.classList.add('played');
    message.innerHTML = '<strong style="font-size:20px;color:#7b2d55;">I love you, Addy.</strong><br/>A shower of hearts, only for you.';
    // spawn from Yes button center in card coordinates
    const rect = yesBtn.getBoundingClientRect();
    const cardRect = card.getBoundingClientRect();
    const x = (rect.left + rect.right)/2 - cardRect.left;
    const y = (rect.top + rect.bottom)/2 - cardRect.top;
    spawnConfetti(x, y);
    // small pulse effect on yes
    yesBtn.animate([
      { transform: 'scale(1)' },
      { transform: 'scale(1.08)' },
      { transform: 'scale(1)' }
    ], { duration: 700, easing: 'cubic-bezier(.2,.9,.3,1)'});
    // lock no button far away after success
    setTimeout(()=> {
      const areaRect = btnArea.getBoundingClientRect();
      noBtn.style.transition = 'transform 0.6s cubic-bezier(.2,.9,.3,1)';
      noBtn.style.transform = `translate(${areaRect.width + 40}px, -40px)`;
    }, 300);
  }

  yesBtn.addEventListener('click', function(){
    triggerCelebration();
  });

  // Also allow keyboard: Enter or Space on Yes triggers; on No it dodges
  yesBtn.addEventListener('keydown', function(e){
    if(e.key === 'Enter' || e.key === ' ') { e.preventDefault(); triggerCelebration(); }
  });
  noBtn.addEventListener('keydown', function(e){
    if(e.key === 'Enter' || e.key === ' ') { e.preventDefault(); dodgeFrom(card.getBoundingClientRect().left + card.offsetWidth/2, card.getBoundingClientRect().top + card.offsetHeight/2); }
  });

  // For initial visual polish, pulse background hearts by drawing faint hearts behind via canvas when idle
  (function idleHearts(){
    let last = performance.now();
    const smalls = [];
    for(let i=0;i<8;i++){
      smalls.push({
        x: rand(40, canvas.width/devicePixelRatio - 40),
        y: rand(30, canvas.height/devicePixelRatio - 40),
        size: rand(8,22),
        phase: rand(0,Math.PI*2),
        sp: rand(0.001,0.004)
      });
    }
    function loop(now){
      const dt = now - last; last = now;
      ctx.save();
      ctx.globalAlpha = 0.06;
      ctx.clearRect(0,0,canvas.width,canvas.height);
      for(const s of smalls){
        s.phase += s.sp * dt;
        const a = 0.6 + Math.sin(s.phase)*0.4;
        ctx.globalAlpha = 0.04 + a*0.06;
        ctx.fillStyle = 'hsl(340deg 88% 68%)';
        ctx.save();
        ctx.translate(s.x, s.y);
        ctx.rotate(Math.sin(s.phase)*0.2);
        drawHeart(ctx,0,0,s.size);
        ctx.restore();
      }
      ctx.restore();
      requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  })();

})();
</script>
</body>
</html>
