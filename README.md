<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>about me</title>
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#9aa7bf;
      --accent:#7c3aed;
      --glass: rgba(255,255,255,0.04);
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: linear-gradient(180deg,#071025 0%, #081228 50%);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
      padding:32px;
    }

    .container{max-width:980px;margin:0 auto}

    header{
      display:flex;align-items:center;justify-content:space-between;margin-bottom:28px;
    }
    .brand{display:flex;gap:14px;align-items:center}
    .avatar{
      width:64px;height:64px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#2dd4bf);display:flex;align-items:center;justify-content:center;font-weight:700;color:#021019;font-size:22px;box-shadow:0 8px 24px rgba(0,0,0,0.6)
    }
    h1{font-size:20px;margin:0}
    p.lead{margin:0;color:var(--muted)}

    main{display:grid;grid-template-columns:2fr 1fr;gap:20px;align-items:start}

    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:12px;padding:20px;box-shadow:0 6px 30px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.03)}

    .about h2{margin-top:0}
    .meta{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}
    .pill{background:var(--glass);padding:8px 10px;border-radius:999px;font-size:13px;color:var(--muted);border:1px solid rgba(255,255,255,0.02)}

    .skills{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}
    .skill{background:linear-gradient(90deg, rgba(124,58,237,0.12), rgba(45,212,191,0.06));padding:10px 14px;border-radius:10px;font-weight:600;color:var(--accent);border:1px solid rgba(124,58,237,0.12)}

    .right .card + .card{margin-top:16px}

    footer{margin-top:28px;text-align:center;color:var(--muted);font-size:14px}

    /* small screens */
    @media (max-width:820px){
      main{grid-template-columns:1fr}
      header{flex-direction:column;align-items:flex-start;gap:12px}
    }

    /* small UI touches */
    .btn{
      display:inline-block;padding:10px 14px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#2dd4bf);color:#021019;font-weight:700;text-decoration:none;border:none;cursor:pointer
    }

    .code-block{background:#021024;padding:12px;border-radius:8px;font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,monospace;font-size:13px;color:#bfe9e0}

    .user-actions{display:flex;gap:10px;align-items:center}

    .toggle{display:inline-flex;align-items:center;gap:8px}

    .contact-list{list-style:none;padding:0;margin:0}
    .contact-list li{margin-bottom:8px}

    .typing {border-right:2px solid rgba(255,255,255,0.6);padding-right:6px;animation:blink 1s steps(2,end) infinite}
    @keyframes blink{50%{border-color:transparent}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="avatar">S</div>
        <div>
          <h1>Shuja</h1>
          <p class="lead">Student • The City School Prep II N</p>
        </div>
      </div>
      <div class="user-actions">
        <div class="toggle">
          <small style="color:var(--muted)">Theme</small>
          <button id="themeBtn" class="btn" aria-pressed="false">Toggle</button>
        </div>
      </div>
    </header>

    <main>
      <section class="card about">
        <h2>About Me</h2>
        <p>Hello — my name is <strong>Shuja</strong>. I'm a student at <em>The City School Prep II N</em>. I enjoy learning and building things — especially programming.</p>

        <div class="meta">
          <div class="pill">Student</div>
          <div class="pill">The City School Prep II N</div>
          <div class="pill">Learner &amp; Coder</div>
        </div>

        <h3 style="margin-top:18px">Skills</h3>
        <div class="skills">
          <div class="skill">Python</div>
          <div class="skill">C</div>
        </div>

        <h3 style="margin-top:18px">Quick code sample</h3>
        <pre class="code-block" id="codeSample"># Python: Hello world
print("Hello, I'm Shuja and I can code in Python!")</pre>

        <div style="margin-top:14px">
          <button class="btn" id="copyCode">Copy code</button>
          <button class="btn" id="showMore" style="background:transparent;color:var(--accent);border:1px solid rgba(124,58,237,0.12)">Show more</button>
        </div>
      </section>

      <aside class="right">
        <div class="card">
          <h3>Contact</h3>
          <ul class="contact-list">
            <li><strong>Location:</strong> Sargodha,punjab</li>
            <li><strong>School:</strong> The City School </li>
            <li><strong>Status:</strong> Student of 7 class</li>
          </ul>
        </div>

        <div class="card">
          <h3>Fun widget</h3>
          <p id="statusText">Hello! <span class="typing">I can code in Python and C</span></p>
          <div style="margin-top:12px">
            <button class="btn" id="changeText">Flip text</button>
          </div>
        </div>
      </aside>
    </main>

    <footer>
      Built with ❤️ — A simple personal page by <strong>Shuja</strong>.
    </footer>
  </div>

  <script>
    // Theme toggle (light-ish)
    const themeBtn = document.getElementById('themeBtn');
    themeBtn.addEventListener('click', ()=>{
      const root = document.documentElement;
      const isLight = root.style.getPropertyValue('--bg') === '#f8fafc';
      if(!isLight){
        root.style.setProperty('--bg','#f8fafc');
        root.style.setProperty('--card','#ffffff');
        root.style.setProperty('--muted','#475569');
        root.style.setProperty('--accent','#7c3aed');
        document.body.style.background = 'linear-gradient(180deg,#f8fafc 0%, #e6eef8 50%)';
        document.body.style.color = '#04202a';
        themeBtn.setAttribute('aria-pressed','true');
      } else {
        root.style.setProperty('--bg','#0f1724');
        root.style.setProperty('--card','#0b1220');
        root.style.setProperty('--muted','#9aa7bf');
        document.body.style.background = 'linear-gradient(180deg,#071025 0%, #081228 50%)';
        document.body.style.color = '#e6eef8';
        themeBtn.setAttribute('aria-pressed','false');
      }
    });

    // Copy code
    document.getElementById('copyCode').addEventListener('click', async ()=>{
      const code = document.getElementById('codeSample').innerText;
      try{ await navigator.clipboard.writeText(code); alert('Code copied!'); }
      catch(e){ alert('Could not copy — your browser may block clipboard access.'); }
    });

    // Show more toggles extra content
    document.getElementById('showMore').addEventListener('click', ()=>{
      const el = document.getElementById('codeSample');
      if(el.innerText.includes("C code")){
        el.innerText = "# Python: Hello world\nprint(\"Hello, I'm Shuja and I can code in Python!\")";
        document.getElementById('showMore').innerText = 'Show more';
      } else {
        el.innerText = `# Python: Hello world\nprint(\"Hello, I'm Shuja and I can code in Python!\")\n\n/* C: simple program */\n#include <stdio.h>\nint main(){\n  printf(\"Hello from C!\\n\");\n  return 0;\n}`;
        document.getElementById('showMore').innerText = 'Show less';
      }
    });

    // Flip status text
    document.getElementById('changeText').addEventListener('click', ()=>{
      const st = document.getElementById('statusText');
      if(st.innerText.includes('Python')) st.innerHTML = 'I also like learning new things!';
      else st.innerHTML = 'Hello! <span class="typing">I can code in Python and C</span>';
    });
  </script>
</body>
</html>
