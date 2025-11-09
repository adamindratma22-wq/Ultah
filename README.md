<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Selamat Ulang Tahun, Aura! 🎉</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#ff6b81; --muted:#b9c2d3;
      --glass: rgba(255,255,255,0.04);
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(ellipse at 10% 10%, rgba(255,107,129,0.07), transparent 10%),
                  linear-gradient(180deg,#071027 0%, #041020 60%);
      color: #eef2f7;
      min-height:100vh; display:flex; align-items:center; justify-content:center; padding:32px;
    }
    .container{
      width:100%; max-width:980px;
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
      border-radius:16px; padding:28px; box-shadow: 0 10px 30px rgba(2,6,23,0.6);
      display:grid; grid-template-columns: 1fr 360px; gap:20px; align-items:center;
    }
    @media (max-width:880px){ .container{grid-template-columns:1fr} }
    .left{padding:18px;}
    .hero{display:flex; gap:16px; align-items:center;}
    .photo{width:120px; height:120px; border-radius:14px; overflow:hidden;
      background:#fff; box-shadow: 0 6px 20px rgba(0,0,0,0.5);}
    .photo img{width:100%; height:100%; object-fit:cover; display:block;}
    h1{margin:0; font-size:24px; letter-spacing:0.2px;}
    p.lead{margin:8px 0 16px; color:var(--muted);}
    .message{background: var(--glass); padding:14px; border-radius:12px; color:#fff; margin-bottom:14px;}
    .countdown{display:flex; gap:10px; margin:12px 0 18px;}
    .countdown .box{background: rgba(255,255,255,0.03); padding:10px 14px; border-radius:10px;
      min-width:72px; text-align:center;}
    .countdown .num{font-size:20px; font-weight:700;}
    .countdown .label{font-size:12px; color:var(--muted); margin-top:4px;}
    .btn{display:inline-block; padding:10px 16px; border-radius:10px; text-decoration:none;
      background:linear-gradient(90deg,var(--accent), #ff9ba8); color:#fff; border:none; cursor:pointer; font-weight:600;}
    .btn.ghost{background:transparent; border:1px solid rgba(255,255,255,0.06); color:var(--muted);}
    .right{padding:18px; display:flex; flex-direction:column; gap:12px; align-items:center; text-align:center;}
    .right img{width:100%; border-radius:10px; object-fit:cover; max-height:260px;}
    .small{font-size:13px; color:var(--muted);}
    footer{text-align:center; margin-top:12px; color:var(--muted); font-size:13px;}
    .modal-backdrop{position:fixed; inset:0; display:none; align-items:center; justify-content:center; background:rgba(2,6,23,0.6); z-index:40;}
    .modal{background:#071028; padding:18px; border-radius:12px; width:95%; max-width:420px; box-shadow:0 30px 60px rgba(2,6,23,0.6);}
    .modal h3{margin:0 0 10px;}
    .field{margin-bottom:10px;}
    .field input, .field textarea{width:100%; padding:10px; border-radius:8px; background:#031226; border:1px solid rgba(255,255,255,0.03); color:#fff;}
    .close{background:transparent; border:0; color:var(--muted); cursor:pointer; float:right; font-size:18px;}
    #confettiCanvas{position:fixed; inset:0; pointer-events:none; z-index:50;}
  </style>
</head>
<body>
  <canvas id="confettiCanvas"></canvas>

  <main class="container" role="main">
    <section class="left">
      <div class="hero">
        <div class="photo">
          <!-- Ganti dengan foto Aura -->
          <img id="heroImg" src="foto-aura.jpg" alt="Aura Shazmeka Fitria">
        </div>
        <div>
          <h1>Selamat Ulang Tahun, Aura! 🎂</h1>
          <p class="lead">Hari ini dunia jadi lebih indah karena ada kamu 💖</p>
        </div>
      </div>

      <div class="message" id="personalMessage">
        <strong>Untuk Aura Shazmeka Fitria</strong><br>
        Aku cuma mau bilang... kamu itu spesial banget buat aku. Terima kasih udah selalu ada, senyummu selalu bikin hari-hariku cerah. Semoga semua hal baik datang di tahun ini 🥰
      </div>

      <div>
        <div class="countdown" id="countdown">
          <div class="box"><div class="num" id="days">--</div><div class="label">Hari</div></div>
          <div class="box"><div class="num" id="hours">--</div><div class="label">Jam</div></div>
          <div class="box"><div class="num" id="minutes">--</div><div class="label">Menit</div></div>
          <div class="box"><div class="num" id="seconds">--</div><div class="label">Detik</div></div>
        </div>

        <button class="btn" id="openModal">Tulis Pesan</button>
        <button class="btn ghost" id="surpriseBtn">Lihat Kejutan 🎁</button>
      </div>
    </section>

    <aside class="right">
      <img src="foto-kalian.jpg" alt="Foto kalian berdua">
      <div class="small">Kamu bisa tambahkan musik romantis di bawah ini 🎵</div>
      <audio controls id="bgMusic">
        <source src="" type="audio/mpeg">
      </audio>
      <footer>From Adam 💌</footer>
    </aside>
  </main>

  <div class="modal-backdrop" id="modal">
    <div class="modal">
      <button class="close" id="closeModal">&times;</button>
      <h3>Kirim Pesan untuk Aura</h3>
      <div class="field"><input id="senderName" placeholder="Namamu" /></div>
      <div class="field"><textarea id="messageText" rows="4" placeholder="Tulis pesan manis..."></textarea></div>
      <div style="text-align:right"><button class="btn" id="sendMsg">Kirim</button></div>
    </div>
  </div>

  <script>
    const BIRTHDATE = new Date("2005-11-10T00:00:00");
    function pad(n){return String(n).padStart(2,'0');}
    function updateCountdown(){
      const now = new Date(); const diff = BIRTHDATE - now;
      const s = Math.max(0, Math.floor(diff/1000));
      const d = Math.floor(s/86400), h = Math.floor((s%86400)/3600), m = Math.floor((s%3600)/60), sec = s%60;
      document.getElementById('days').textContent=pad(d);
      document.getElementById('hours').textContent=pad(h);
      document.getElementById('minutes').textContent=pad(m);
      document.getElementById('seconds').textContent=pad(sec);
      if(diff<=0) launchConfetti(200);
    }
    setInterval(updateCountdown,500); updateCountdown();

    const modal=document.getElementById('modal');
    document.getElementById('openModal').onclick=()=>modal.style.display='flex';
    document.getElementById('closeModal').onclick=()=>modal.style.display='none';
    document.getElementById('sendMsg').onclick=()=>{
      const name=document.getElementById('senderName').value||'Teman';
      const msg=document.getElementById('messageText').value||'Selamat ulang tahun!';
      document.getElementById('personalMessage').innerHTML='<strong>Dari '+name+'</strong><br>'+msg;
      modal.style.display='none';
    };

    document.getElementById('surpriseBtn').onclick=()=>{
      const audio=document.getElementById('bgMusic');
      if(audio && audio.src.trim()!=="") audio.play().catch(()=>{});
      launchConfetti(250);
    };

    // confetti
    const canvas=document.getElementById('confettiCanvas'),ctx=canvas.getContext('2d');
    let W=canvas.width=innerWidth,H=canvas.height=innerHeight;
    onresize=()=>{W=canvas.width=innerWidth;H=canvas.height=innerHeight;}
    let confettis=[];
    function createConfetti(){return{x:Math.random()*W,y:-10,vx:(Math.random()-0.5)*6,vy:Math.random()*6+2,
      rot:Math.random()*360,vr:(Math.random()-0.5)*20,w:Math.random()*10+6,
      h:Math.random()*6+3,color:['#ff6b81','#ffd166','#06d6a0','#4ec5f1','#c084fc'][Math.floor(Math.random()*5)],ttl:180};}
    function launchConfetti(n){for(let i=0;i<n;i++)confettis.push(createConfetti());if(!running)animate();}
    function draw(){
      ctx.clearRect(0,0,W,H);
      for(let i=confettis.length-1;i>=0;i--){
        const p=confettis[i];
        p.x+=p.vx; p.y+=p.vy; p.vy+=0.08; p.rot+=p.vr; p.ttl--;
        ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rot*Math.PI/180);ctx.fillStyle=p.color;
        ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h);ctx.restore();
        if(p.y>H+50||p.ttl<=0)confettis.splice(i,1);
      }
    }
    let running=false;
    function animate(){running=true;(function loop(){if(confettis.length===0){running=false;ctx.clearRect(0,0,W,H);return;}
      draw();requestAnimationFrame(loop);})();}

  </script>
</body>
</html>
