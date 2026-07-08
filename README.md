<!doctype html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Warkaban — Warga Kabupaten Bantul</title>
  <meta name="description" content="Website resmi Warkaban, paguyuban diaspora warga Kabupaten Bantul yang memperkuat silaturahmi, budaya, dan kontribusi untuk Bantul." />
  <meta name="theme-color" content="#0f172a" />
  <style>
    :root{
      --bg:#0f172a;
      --bg2:#111827;
      --card:#172033;
      --text:#e5e7eb;
      --muted:#9ca3af;
      --brand:#f59e0b;
      --brand2:#22c55e;
      --line:rgba(255,255,255,.08);
      --shadow:0 20px 60px rgba(0,0,0,.35);
      --radius:22px;
      --max:1180px;
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
      color:var(--text);
      background:
        radial-gradient(circle at top left, rgba(245,158,11,.22), transparent 28%),
        radial-gradient(circle at top right, rgba(34,197,94,.18), transparent 24%),
        linear-gradient(180deg, var(--bg), var(--bg2));
    }
    a{color:inherit;text-decoration:none}
    .container{width:min(100% - 32px, var(--max)); margin:0 auto}
    .nav{
      position:sticky; top:0; z-index:50;
      backdrop-filter:blur(18px);
      background:rgba(15,23,42,.72);
      border-bottom:1px solid var(--line);
    }
    .nav-inner{
      display:flex; align-items:center; justify-content:space-between;
      padding:16px 0; gap:16px;
    }
    .logo{display:flex; align-items:center; gap:12px; font-weight:800; letter-spacing:.3px}
    .mark{
      width:42px; height:42px; border-radius:14px;
      background:linear-gradient(135deg, var(--brand), #fb7185);
      display:grid; place-items:center; color:#111827; font-weight:900;
      box-shadow:var(--shadow);
    }
    .navlinks{display:flex; gap:22px; color:var(--muted); flex-wrap:wrap}
    .navlinks a:hover{color:var(--text)}
    .hero{padding:72px 0 42px}
    .hero-grid{display:grid; grid-template-columns:1.3fr .9fr; gap:28px; align-items:center}
    .badge{
      display:inline-flex; align-items:center; gap:8px;
      background:rgba(245,158,11,.12); color:#fde68a;
      border:1px solid rgba(245,158,11,.25);
      padding:8px 14px; border-radius:999px; font-size:14px;
    }
    h1{font-size:clamp(40px, 6vw, 68px); line-height:1.02; margin:18px 0 16px}
    .lead{font-size:18px; line-height:1.75; color:var(--muted); max-width:62ch}
    .cta{display:flex; gap:14px; flex-wrap:wrap; margin-top:28px}
    .btn{
      padding:14px 20px; border-radius:14px; font-weight:700;
      border:1px solid var(--line); background:rgba(255,255,255,.04);
      transition:.2s ease; display:inline-flex; align-items:center; justify-content:center;
    }
    .btn.primary{background:linear-gradient(135deg, var(--brand), #fb7185); color:#111827; border:none}
    .btn:hover{transform:translateY(-2px)}
    .panel{
      background:rgba(23,32,51,.72); border:1px solid var(--line); border-radius:var(--radius);
      padding:24px; box-shadow:var(--shadow);
    }
    .stats{display:grid; grid-template-columns:repeat(2,1fr); gap:14px; margin-top:16px}
    .stat{
      background:rgba(255,255,255,.04); border:1px solid var(--line);
      border-radius:18px; padding:18px;
    }
    .stat b{display:block; font-size:26px; margin-bottom:6px}
    section{padding:22px 0}
    .section-title{font-size:28px; margin:0 0 14px}
    .grid-3{display:grid; grid-template-columns:repeat(3,1fr); gap:18px}
    .grid-2{display:grid; grid-template-columns:repeat(2,1fr); gap:18px}
    .card{
      background:rgba(255,255,255,.04); border:1px solid var(--line);
      border-radius:var(--radius); padding:22px; box-shadow:var(--shadow);
    }
    .card h3{margin:0 0 10px}
    .card p,.card li{color:var(--muted); line-height:1.7}
    .list{margin:0; padding-left:18px}
    .timeline{
      display:grid; gap:14px;
      border-left:2px solid rgba(245,158,11,.35);
      padding-left:18px;
    }
    .timeline .item{position:relative}
    .timeline .item::before{
      content:""; position:absolute; left:-28px; top:8px;
      width:12px; height:12px; border-radius:50%;
      background:var(--brand);
      box-shadow:0 0 0 6px rgba(245,158,11,.12);
    }
    .footer{
      padding:34px 0 50px; color:var(--muted);
      border-top:1px solid var(--line); margin-top:30px;
    }
    .pill{
      display:inline-block; padding:7px 12px; border-radius:999px;
      background:rgba(34,197,94,.12); color:#bbf7d0;
      border:1px solid rgba(34,197,94,.2);
      font-size:13px; margin-top:10px;
    }
    @media (max-width: 900px){
      .hero-grid,.grid-3,.grid-2{grid-template-columns:1fr}
      .navlinks{display:none}
      h1{font-size:clamp(34px, 10vw, 54px)}
    }
  </style>
</head>
<body>
  <header class="nav">
    <div class="container nav-inner">
      <div class="logo">
        <div class="mark">W</div>
        <div>
          <div>Warkaban</div>
          <small style="color:var(--muted)">Warga Kabupaten Bantul</small>
        </div>
      </div>
      <nav class="navlinks">
        <a href="#tentang">Tentang</a>
        <a href="#sejarah">Sejarah</a>
        <a href="#program">Program</a>
        <a href="#korwil">Korwil</a>
        <a href="#kontak">Kontak</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="badge">Paguyuban diaspora warga Bantul</span>
          <h1>Menyatukan perantau, menjaga budaya, dan berkontribusi untuk Bantul.</h1>
          <p class="lead">
            Warkaban adalah organisasi paguyuban yang mewadahi diaspora asal Kabupaten Bantul di berbagai wilayah Indonesia.
            Kami hadir sebagai simpul solidaritas, pelestari budaya, dan mitra kontribusi untuk pembangunan daerah asal.
          </p>
          <div class="cta">
            <a class="btn primary" href="#kontak">Gabung Korwil</a>
            <a class="btn" href="#tentang">Pelajari Lebih Lanjut</a>
          </div>
        </div>

        <div class="panel">
          <h3 style="margin-top:0">Profil Singkat</h3>
          <p style="color:var(--muted); line-height:1.7">
            Diresmikan pada 9 Oktober 1981, Warkaban memiliki kepengurusan pusat di Jakarta dan jaringan korwil di berbagai provinsi.
          </p>
          <div class="stats">
            <div class="stat">
              <b>1981</b>
              <span style="color:var(--muted)">Tahun berdiri</span>
            </div>
            <div class="stat">
              <b>17</b>
              <span style="color:var(--muted)">Korwil/korcab</span>
            </div>
            <div class="stat">
              <b>3.400+</b>
              <span style="color:var(--muted)">Anggota</span>
            </div>
            <div class="stat">
              <b>Jakarta</b>
              <span style="color:var(--muted)">Pusat komando</span>
            </div>
          </div>
          <span class="pill">Kepemimpinan 2026–2029: Sigit Mustofa</span>
        </div>
      </div>
    </section>

    <section id="tentang">
      <div class="container grid-3">
        <article class="card">
          <h3>Silaturahmi</h3>
          <p>Menjaga kebersamaan dan komunikasi antar warga Bantul di perantauan agar hubungan tetap erat lintas daerah.</p>
        </article>
        <article class="card">
          <h3>Budaya</h3>
          <p>Melestarikan nilai sejarah, tradisi, dan identitas Bantul sebagai bagian dari jati diri diaspora.</p>
        </article>
        <article class="card">
          <h3>Kontribusi</h3>
          <p>Mendorong peran aktif anggota dalam dukungan sosial, kemanusiaan, dan pengembangan daerah asal.</p>
        </article>
      </div>
    </section>

    <section id="sejarah">
      <div class="container grid-2">
        <div class="card">
          <h2 class="section-title">Sejarah singkat</h2>
          <div class="timeline">
            <div class="item">
              <h3>1981</h3>
              <p>Warkaban diresmikan pada 9 Oktober 1981 sebagai wadah warga Kabupaten Bantul yang merantau.</p>
            </div>
            <div class="item">
              <h3>Perkembangan nasional</h3>
              <p>Jaringan organisasi berkembang hingga memiliki korwil dan korcab di berbagai provinsi di Indonesia.</p>
            </div>
            <div class="item">
              <h3>2026–2029</h3>
              <p>Kepemimpinan baru di bawah Sigit Mustofa memperkuat solidaritas diaspora dan kolaborasi untuk Bantul.</p>
            </div>
          </div>
        </div>

        <div class="card">
          <h2 class="section-title">Fungsi utama</h2>
          <ul class="list">
            <li>Pusat silaturahmi warga Bantul di perantauan.</li>
            <li>Penggerak aksi sosial dan kegiatan kemanusiaan.</li>
            <li>Mitra strategis pemerintah daerah dalam promosi pariwisata, budaya, dan produk lokal.</li>
            <li>Ruang kolaborasi antaranggota untuk saling membantu dan tumbuh bersama.</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="program">
      <div class="container grid-3">
        <article class="card">
          <h3>Aksi Sosial</h3>
          <p>Warkaban aktif dalam kegiatan kemanusiaan, termasuk dukungan kesehatan dan bantuan pada masa krisis.</p>
        </article>
        <article class="card">
          <h3>Diskusi & Seminar</h3>
          <p>Forum gagasan untuk memperluas wawasan anggota, menguatkan jejaring, dan menghasilkan masukan pembangunan.</p>
        </article>
        <article class="card">
          <h3>Promosi Daerah</h3>
          <p>Mendorong pengenalan potensi wisata, budaya, dan produk lokal Bantul kepada jaringan diaspora yang lebih luas.</p>
        </article>
      </div>
    </section>

    <section id="korwil">
      <div class="container card">
        <h2 class="section-title">Jaringan Korwil</h2>
        <p>Warkaban memiliki korwil dan korcab yang tersebar di berbagai wilayah Indonesia untuk memudahkan koordinasi, kegiatan, dan penguatan solidaritas antaranggota.</p>
        <p>Untuk menampilkan daftar korwil, Anda bisa menambahkan halaman lanjutan berisi peta, alamat koordinator, dan kontak masing-masing wilayah.</p>
      </div>
    </section>

    <section id="kontak">
      <div class="container grid-2">
        <div class="card">
          <h2 class="section-title">Bergabung</h2>
          <p>Gunakan bagian ini untuk mencantumkan formulir pendaftaran, nomor WhatsApp admin, atau tautan ke grup resmi Warkaban.</p>
          <ul class="list">
            <li>Email: sekretariat@warkaban.id</li>
            <li>Instagram: @warkaban.id</li>
            <li>WhatsApp: +62 812-0000-0000</li>
          </ul>
        </div>
        <div class="card">
          <h2 class="section-title">Lokasi pusat</h2>
          <p>Kepengurusan pusat Warkaban bermarkas di Jakarta, dengan jaringan anggota yang tersebar di banyak provinsi.</p>
          <p>Website ini dapat dikembangkan menjadi portal resmi dengan berita, agenda acara, galeri, dan direktori korwil.</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <div style="display:flex; justify-content:space-between; gap:16px; flex-wrap:wrap">
        <div>
          <strong style="color:var(--text)">Warkaban</strong>
          <div>Warga Kabupaten Bantul</div>
        </div>
        <div>© 2026 Warkaban. All rights reserved.</div>
      </div>
    </div>
  </footer>
</body>
</html>
