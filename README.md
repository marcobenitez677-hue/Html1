<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Marco Antonio Benítez — CV (Cucú)</title>
  <style>
    :root{
      --bg:#f5f7fb;
      --card:#ffffff;
      --accent:#0b76d1;
      --muted:#6b7280;
      --glass: rgba(255,255,255,0.7);
      font-family: Inter, "Segoe UI", Roboto, Arial, sans-serif;
    }
    body{
      margin:0;
      background: linear-gradient(180deg,var(--bg),#e9eef6 60%);
      color:#111827;
      -webkit-font-smoothing:antialiased;
    }
    .container{
      max-width:1000px;
      margin:48px auto;
      padding:28px;
    }
    .card{
      display:grid;
      grid-template-columns: 320px 1fr;
      gap:24px;
      background:var(--card);
      border-radius:14px;
      box-shadow: 0 10px 30px rgba(16,24,40,0.08);
      padding:26px;
      align-items:start;
      overflow:hidden;
    }

    /* left column */
    .left{
      padding:14px;
      border-radius:12px;
      background: linear-gradient(180deg, rgba(11,118,209,0.06), rgba(11,118,209,0.02));
      position:relative;
    }

    .avatar-wrap{
      display:flex;
      align-items:center;
      gap:12px;
      margin-bottom:12px;
    }
    .avatar{
      width:84px;
      height:84px;
      border-radius:50%;
      background:linear-gradient(135deg,var(--accent), #3aa0ff);
      display:flex;
      justify-content:center;
      align-items:center;
      color:white;
      font-weight:700;
      font-size:22px;
      cursor:pointer;
      position:relative;
    }
    .name{
      font-size:20px;
      font-weight:700;
      line-height:1.05;
    }
    .subtitle{ color:var(--muted); font-size:14px; margin-top:6px; }

    .info{
      margin-top:14px;
      font-size:14px;
      color:#111827;
    }
    .muted{ color:var(--muted); font-size:13px; }

    /* cucú box (hidden popup) */
    .cucu {
      position:absolute;
      left:24px;
      top:120px;
      transform-origin: left top;
      transition: transform .28s cubic-bezier(.2,.9,.2,1), opacity .2s;
      background: var(--card);
      border-radius:10px;
      padding:12px 14px;
      box-shadow: 0 8px 24px rgba(16,24,40,0.12);
      opacity:0;
      pointer-events:none;
      width:250px;
      z-index:20;
    }
    .cucu.show{
      transform: translateY(8px) scale(1);
      opacity:1;
      pointer-events:auto;
    }
    .cucu p{ margin:8px 0; font-size:14px; color:#0b1220; }

    .section{
      margin-top:18px;
      padding-top:10px;
      border-top:1px dashed rgba(16,24,40,0.06);
    }

    /* right column */
    .right h3{ margin:0 0 8px 0; font-size:16px; }
    .row{ margin-bottom:12px; }
    .badge{
      display:inline-block;
      padding:6px 8px;
      border-radius:999px;
      background:var(--glass);
      font-size:13px;
      color:var(--muted);
      margin-right:8px;
    }

    .contact-list{ list-style:none; padding:0; margin:0; font-size:14px; }
    .contact-list li{ margin:8px 0; color: #0b1220; }
    .contact-list strong{ color:var(--muted); font-weight:600; display:inline-block; width:86px; }

    .timeline { font-size:14px; color:#0b1220; }
    .project{ background:linear-gradient(180deg, rgba(11,118,209,0.03), transparent); padding:10px; border-radius:8px; }

    footer{ text-align:center; color:var(--muted); margin-top:18px; font-size:13px; }

    /* responsive */
    @media (max-width:780px){
      .card{ grid-template-columns: 1fr; }
      .cucu{ left:16px; top:180px; width:calc(100% - 64px); }
    }

    /* small pulse animation on avatar when hidden */
    .avatar.pulse::after{
      content:"";
      position:absolute;
      inset: -6px;
      border-radius:50%;
      background: rgba(11,118,209,0.08);
      animation: pulse 2s infinite;
    }
    @keyframes pulse{
      0% { transform: scale(.9); opacity:1; }
      70% { transform: scale(1.35); opacity:0; }
      100% { opacity:0; }
    }

    /* little chevron */
    .chev{
      display:inline-block;
      margin-left:8px;
      transform: rotate(90deg);
      transition: transform .18s;
    }
    .avatar.open + .chev { transform: rotate(-90deg); }
  </style>
</head>
<body>
  <div class="container">
    <div class="card" role="main">
      <aside class="left">
        <div class="avatar-wrap">
          <!-- Avatar clickable: hace el efecto "cucú" -->
          <div id="avatar" class="avatar pulse" title="Haz clic: cucú!">MA</div>
          <div>
            <div class="name">Marco Antonio Benítez Juárez</div>
            <div class="subtitle">Estudiante de Ciencias de la Computación</div>
            <div class="muted">Benemérita Universidad Autónoma de Puebla</div>
          </div>
        </div>

        <!-- cucú popup: aparece al pulsar el avatar -->
        <div id="cucu" class="cucu" role="dialog" aria-hidden="true">
          <strong>¡Cucú! 👋</strong>
          <p>Soy Marco Antonio — actualmente cursando el 7mo semestre en Ciencias de la Computación. Aquí están mis contactos rápidos:</p>
          <p><strong>Tel:</strong> +52 221 584 2743</p>
          <p><strong>Email:</strong> marcobenitez677@gmail.com</p>
        </div>

        <div class="section info">
          <div class="muted">ACERCA DE MÍ</div>
          <p>Soy estudiante de licenciatura en Ciencias de la Computación. Soy ambicioso, me encanta aprender y mejorar tanto en lo académico como en lo laboral.</p>

          <div class="section">
            <div class="muted">EXPERIENCIA</div>
            <div class="timeline">
              <div style="margin-top:8px;">
                <strong>POBEDA — Comercializadora de chiles secos</strong>
                <div class="muted">Jun 2023 - Aug 2023</div>
                <div>Trabajo en el negocio familiar: ventas, contaduría, inventarios y estrategias de ventas.</div>
              </div>
            </div>
          </div>

          <div class="section">
            <div class="muted">IDIOMAS</div>
            <div class="row"><span class="badge">ENGLISH — Beginner</span></div>
          </div>
        </div>
      </aside>

      <section class="right">
        <h3>Contacto</h3>
        <ul class="contact-list">
          <li><strong>Tel</strong> +52 221 584 2743</li>
          <li><strong>Email</strong> marcobenitez677@gmail.com</li>
          <li><strong>Ciudad</strong> Puebla, México</li>
        </ul>

        <div class="section">
          <h3>Educación</h3>
          <div class="row">
            <strong>BUAP</strong>
            <div class="muted">Licenciatura en Ciencias de la Computación (ago 2022 - ene 2028)</div>
            <div>Actualmente cursando 7º semestre; aprendizaje constante con compañeros y profesores.</div>
          </div>
        </div>

        <div class="section">
          <h3>Proyecto destacado</h3>
          <div class="project">
            <strong>El narcotráfico en México</strong>
            <div class="muted">Colegio Cristóbal Colón — Sep 2021 - Abr 2022</div>
            <p>Tesina sobre la problemática del narcotráfico: subtemas y evidencias documentadas en un trabajo de redacción y literatura.</p>
          </div>
        </div>

        <div class="section">
          <h3>Habilidades</h3>
          <div class="row">
            <span class="badge">Android-Dev</span>
            <span class="badge">Contaduría & ventas</span>
            <span class="badge">Inventarios</span>
          </div>
        </div>

        <footer>
           <!-- file citation will be in assistant message -->
        </footer>
      </section>
    </div>
  </div>

  <script>
    // Lógica simple para el "cucú"
    const avatar = document.getElementById('avatar');
    const cucu = document.getElementById('cucu');

    function toggleCucu(){
      const showing = cucu.classList.toggle('show');
      avatar.classList.toggle('pulse', !showing);
      avatar.classList.toggle('open', showing);
      cucu.setAttribute('aria-hidden', !showing);
      // cerrar automáticamente tras 6s
      if(showing){
        setTimeout(() => {
          cucu.classList.remove('show');
          avatar.classList.remove('open');
          avatar.classList.add('pulse');
          cucu.setAttribute('aria-hidden', 'true');
        }, 6000);
      }
    }

    avatar.addEventListener('click', toggleCucu);

    // ocultar al hacer clic fuera
    document.addEventListener('click', (e)=>{
      if(!avatar.contains(e.target) && !cucu.contains(e.target)){
        cucu.classList.remove('show');
        avatar.classList.add('pulse');
        avatar.classList.remove('open');
        cucu.setAttribute('aria-hidden','true');
      }
    });
  </script>
</body>
</html>
