<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Academic Resource Portal</title>
  <style>
    :root {
      --blue: #0d5cab;
      --blue-dark: #094582;
      --text: #1f2937;
      --muted: #4b5563;
      --border: #d1d5db;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; color: var(--text); background: #fff; }

    header { background: var(--blue); color: #fff; padding: 28px 24px 0; }
    .container { max-width: 1040px; margin: 0 auto; }
    header h1 { font-size: 2rem; letter-spacing: 0.04em; margin-bottom: 8px; }
    .subtitle { font-size: 0.98rem; opacity: 0.95; margin-bottom: 20px; }

    nav { display: flex; flex-wrap: wrap; gap: 8px; padding-bottom: 14px; }
    nav a, .dropbtn {
      color: #fff; text-decoration: none; font-size: 0.95rem;
      padding: 8px 12px; border-radius: 4px; background: transparent; border: 0; cursor: pointer;
    }
    nav a:hover, .dropdown:hover .dropbtn { background: rgba(255,255,255,0.14); }

    .dropdown { position: relative; display: inline-block; }
    .dropdown-content {
      display: none; position: absolute; top: 100%; left: 0; min-width: 210px;
      background: #fff; color: var(--text); border: 1px solid var(--border);
      border-radius: 6px; box-shadow: 0 10px 24px rgba(0,0,0,0.12); z-index: 20; padding: 6px 0;
    }
    .dropdown-content a { display: block; color: var(--text); padding: 8px 14px; border-radius: 0; }
    .dropdown-content a:hover { background: #f3f4f6; }
    .dropdown:hover .dropdown-content { display: block; }

    .hero {
      display: grid; grid-template-columns: 1.4fr 0.6fr; gap: 36px;
      align-items: center; padding: 56px 24px;
    }
    .hero h2 { color: var(--blue-dark); font-size: 2rem; margin-bottom: 14px; }
    .hero p { color: var(--muted); font-size: 1.05rem; line-height: 1.65; max-width: 60ch; }

    .avatar-wrap { display: flex; justify-content: center; }
    .avatar-wrap img {
      width: 220px; height: 220px; object-fit: cover; border-radius: 50%;
      border: 5px solid var(--blue-dark);
    }

    @media (max-width: 760px) {
      .hero { grid-template-columns: 1fr; text-align: center; }
      .hero p { margin: 0 auto; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>YOUR NAME</h1>
      <p class="subtitle">Educational Portal • Lecture Videos • Projects • Notes • Source Code</p>
      <nav aria-label="Primary">
        <a href="index.html">Home</a>
        <div class="dropdown">
          <button class="dropbtn" type="button">Courses ▾</button>
          <div class="dropdown-content">
            <a href="courses.html#python">Python Programming</a>
            <a href="courses.html#dsa">Data Structures</a>
            <a href="courses.html#dsa">PEME</a>
             <a href="courses.html#dsa">PEME Lab</a>
          </div>
        </div>
        <a href="projects.html">Projects</a>
        <div class="dropdown">
          <button class="dropbtn" type="button">Competitive Exams ▾</button>
          <div class="dropdown-content">
            <a href="exams.html#gate">GATE</a>
            <a href="exams.html#placements">Campus Placements</a>
          </div>
        </div>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="container hero">
    <div>
      <h2>Welcome to Academic Resource Portal</h2>
      <p>
        This portal is designed for engineering students. Select any subject from the top
        navigation menu to access lecture videos, PPTs, datasets, Python source code,
        downloadable notes, and mini-projects.
      </p>
    </div>
    <div class="avatar-wrap">
      <img src="profile.jpg" alt="Profile photo" />
    </div>
  </main>
</body>
</html>
