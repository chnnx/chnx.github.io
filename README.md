<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Rey Christian B. Balili — Autobiography</title>
 <style>
  
  :root {
    --dark-blue: #001f3f;
    --light-blue: #0ea5b7;
    --card: #012a57;
    --muted: #8ecae6;
    --text: #e0f7ff;
    --glass: rgba(255, 255, 255, 0.05);
    --radius: 14px;
  }

  * { box-sizing: border-box; }

  html, body {
    height: 100%;
    margin: 0;
    font-family: "Garamond", "Hanson", "Bembo", Georgia, serif;
    background: linear-gradient(180deg, var(--dark-blue), var(--light-blue));
    color: var(--text);
    -webkit-font-smoothing: antialiased;
  }

  
  body {
    animation: fadeIn 1s ease-in;
  }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .container {
    max-width: 980px;
    margin: 28px auto;
    padding: 22px;
  }

  header {
    display: flex;
    gap: 18px;
    align-items: center;
  }

  
  .avatar {
    width: 140px;
    height: 140px;
    border-radius: 12px;
    overflow: hidden;
    background: linear-gradient(180deg, var(--light-blue), var(--dark-blue));
    display: flex;
    align-items: center;
    justify-content: center;
    border: 2px solid rgba(255,255,255,0.08);
  }

  
  .avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: 0.4s ease;
  }

  
  .avatar img:hover {
    content: url("balili2.png"); 
  }

  .title h1 { margin: 0; font-size: 28px; letter-spacing: 0.6px; }
  .title p { margin: 6px 0 0; color: var(--muted); }

  .controls { margin-left: auto; display: flex; gap: 8px; align-items: center; }

  .btn {
    background: var(--glass);
    border: 1px solid rgba(255,255,255,0.1);
    padding: 8px 12px;
    border-radius: 10px;
    color: var(--text);
    cursor: pointer;
    transition: 0.3s;
  }
  .btn.secondary {
    background: transparent;
    border: 1px solid rgba(255,255,255,0.2);
  }

  
  button:hover {
    box-shadow: 0 0 15px var(--light-blue);
    transform: scale(1.05);
  }

  main {
    margin-top: 20px;
    display: grid;
    grid-template-columns: 320px 1fr;
    gap: 18px;
  }

  
  .card {
    background: linear-gradient(180deg, rgba(255,255,255,0.05), rgba(0,0,0,0.15));
    padding: 16px;
    border-radius: var(--radius);
    backdrop-filter: blur(6px);
    border: 1px solid rgba(255,255,255,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  
  .card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 15px rgba(14, 165, 183, 0.3);
  }

  .left .small { font-size: 13px; color: var(--muted); margin-bottom: 10px; }
  .info-row { margin-bottom: 12px; }
  .info-row b { display: block; }

  .skills { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    padding: 6px 8px;
    border-radius: 8px;
    background: rgba(14, 165, 183, 0.15);
    font-size: 13px;
  }

  .section { margin-bottom: 14px; }
  .section h3 { margin: 0 0 8px 0; font-size: 16px; color: var(--light-blue); }
  .bio { line-height: 1.45; color: var(--muted); }

  .education ul { padding-left: 18px; margin: 0; color: var(--muted); }
  .family p { margin: 6px 0; }

  .contact a {
    color: var(--light-blue);
    text-decoration: none;
  }

  footer {
    margin-top: 20px;
    color: var(--muted);
    font-size: 13px;
    text-align: center;
  }

  
  details {
    background: transparent;
    border-radius: 10px;
    padding: 8px;
  }
  summary {
    cursor: pointer;
    outline: none;
    color: var(--light-blue);
  }

  
  @media print {
    body { background: white; color: black; }
    .btn, .controls { display: none; }
  }

  
  @media (max-width:820px) {
    main { grid-template-columns: 1fr; }
    .avatar { width: 120px; height: 120px; }
  }

  
  @keyframes backgroundMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

  
  .light {
    --dark-blue: #d0f0ff;
    --light-blue: #76c7f0;
    --text: #041f2d;
    --muted: #2b3f4a;
    --card: #c6eaff;
  }
</style>

</head>
<body>
  <div class="container" id="page">
    <header>
      <div class="avatar card" aria-hidden="false">
        <img id="profilePhoto" src="balili.jpg" alt="Profile photo">
      </div>

      <div class="title">
        <h1>REY CHRISTIAN B. BALILI <small style="font-weight:400;display:block;color:var(--muted);font-size:13px">("CHAN")</small></h1>
        <p>Bachelor of Industrial Technology — Major in Computer Technology | 1st Year at Lapu-Lapu City College</p>
        <p style="margin-top:8px;font-size:13px;color:var(--muted)">Born: 11 June 2006 — Lamac, Pinamungajan, Cebu • Current: Relocation, Ibo, Lapu-Lapu City</p>
      </div>

      <div class="controls">
        <label class="btn secondary">
          Change Photo
          <input id="photoInput" type="file" accept="image/*" style="display:none">
        </label>
        <button class="btn" id="toggleTheme">Toggle Light / Dark</button>
        <button class="btn" id="printBtn">Print / Save as PDF</button>
      </div>
    </header>

    <main>
      <aside class="left">
        <div class="card">
          <div class="small">Quick Facts</div>
          <div class="info-row"><b>Nickname</b>CHAN</div>
          <div class="info-row"><b>Course</b>Bachelor of Industrial Technology — Major in Computer Technology</div>
          <div class="info-row"><b>Year</b>1st Year — Lapu-Lapu City College</div>

          <div class="section">
            <h3>Contact</h3>
            <div class="contact">
              <div>Facebook: <a href="#">REY CHRISTIAN BALILI</a></div>
              <div>Instagram: <a href="#">@_rychanz11</a></div>
              <div>Phone number: <a href="tel:09606081030">0960‑608‑1030</a></div>
            </div>
          </div>

          <div class="section">
            <h3>Skills</h3>
            <div class="skills">
              <span class="chip">HTML</span>
              <span class="chip">CSS</span>
              <span class="chip">Basic Coding</span>
            </div>
          </div>

          <div class="section">
            <h3>Hobbies</h3>
            <p class="bio">Coding, Interested in Computers</p>
          </div>

          <div class="section">
            <h3>Education</h3>
            <div class="education">
              <ul>
                <li>Senior High: STEM — Advance Institute of Technology</li>
                <li>High School: Mactan Airbase National High School</li>
                <li>Elementary: Ibo Elementary School</li>
              </ul>
            </div>
          </div>
        </div>
      </aside>

      <section>
        <div class="card">
          <div class="section">
            <h3>About Me</h3>
            <p class="bio" id="bioText">I am Rey Christian B. Balili (CHAN), a first-year student of Bachelor of Industrial Technology majoring in Computer Technology at Lapu-Lapu City College. Born on 11 June 2006 in Lamac, Pinamungajan, Cebu, I moved to Relocation, Ibo, Lapu-Lapu City. I come from a hardworking family — my mother Ma. Flores B. Balili works in a factory, and my father Jun James Balili is a house husband. I studied STEM at Advance Institute of Technology in senior high and attended Mactan Airbase National High School and Ibo Elementary School previously. I enjoy coding and computers, I am learning HTML and CSS, and I aim to become a professional software engineer.</p>
          </div>

          <div class="section">
            <h3>Family</h3>
            <div class="family">
              <p><b>Mother:</b> Ma. Flores B. Balili — Factory Worker</p>
              <p><b>Father:</b> Jun James Balili — House husband</p>
            </div>
          </div>

          <div class="section">
            <h3>Extracurriculars & Achievements</h3>
            <p class="bio">No formal clubs or awards yet — actively learning and open to opportunities to join extracurricular activities.</p>
          </div>

          <div class="section">
            <h3>Goals</h3>
            <p class="bio">To become a young professional individual as a software engineer. I am focused on building programming fundamentals and practical skills to reach this goal.</p>
          </div>

          <div class="section">
            <h3>Favorite Quote</h3>
            <p class="bio">“Everything happens for a reason.”</p>
          </div>

          <details class="card" style="margin-top:12px">
            <summary><strong>Click here Maam Edicto!</strong></summary>
            <p style="color:var(--muted);margin-top:8px">You can personalize this page by changing the photo and editing the text. Use your browser’s print option to save a PDF copy.
              Another Info: Point your mouse at the picture to see an exciting surprise!
            </p>
          </details>

        </div>
      </section>
    </main>

    <footer>© 2025 Rey Christian B. Balili. All rights reserved.</footer>
  </div>

  <script>
    // Theme toggle
    const page = document.getElementById('page');
    const toggle = document.getElementById('toggleTheme');
    toggle.addEventListener('click', ()=>{
      document.documentElement.classList.toggle('light');
    })

    // Print
    document.getElementById('printBtn').addEventListener('click', ()=>{
      window.print();
    })

    // Photo change with preview
    const photoInput = document.getElementById('photoInput');
    const photo = document.getElementById('profilePhoto');
    document.querySelector('label[for]')?.addEventListener('click',e=>{});
    document.querySelector('.btn.secondary').addEventListener('click',()=>{ photoInput.click(); });

    photoInput.addEventListener('change', (e)=>{
      const f = e.target.files && e.target.files[0];
      if(!f) return;
      if(!f.type.startsWith('image/')){alert('Please select an image file.');return}
      const reader = new FileReader();
      reader.onload = function(ev){ photo.src = ev.target.result }
      reader.readAsDataURL(f);
    });

    // Accessibility: allow dropping an image onto avatar
    const avatarCard = document.querySelector('.avatar');
    avatarCard.addEventListener('dragover', (e)=>{ e.preventDefault(); avatarCard.style.opacity=0.85 });
    avatarCard.addEventListener('dragleave', (e)=>{ avatarCard.style.opacity=1 });
    avatarCard.addEventListener('drop', (e)=>{
      e.preventDefault(); avatarCard.style.opacity=1;
      const f = e.dataTransfer.files && e.dataTransfer.files[0];
      if(!f || !f.type.startsWith('image/')) return alert('Drop an image file.');
      const reader = new FileReader();
      reader.onload = function(ev){ photo.src = ev.target.result }
      reader.readAsDataURL(f);
    });

    // Allow easy editing: double-click any paragraph to edit inline (for quick edits before saving)
    document.querySelectorAll('.bio, .title h1, .title p, .family p').forEach(el=>{
      el.addEventListener('dblclick', ()=>{
        el.contentEditable = true; el.focus(); el.style.outline='2px dashed rgba(255,255,255,0.06)';
      });
      el.addEventListener('blur', ()=>{ el.contentEditable = false; el.style.outline='none' });
    });
  </script>
</body>
</html>
