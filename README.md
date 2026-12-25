<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ünsal Bıçakçı A.Ş. — Dijital Gazete (Sıfır Sayı)</title>
  <style>
    :root {
      --bg: #f6f4ef;
      --paper: #fffdf9;
      --ink: #171717;
      --muted: #5a5852;
      --line: #d9d3c7;
      --accent: #8f1d14;
      --tag-bg: #efeae0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.6;
    }
    .wrap { max-width: 1080px; margin: 0 auto; padding: 24px 20px 64px; }
    .topbar {
      display: flex; flex-wrap: wrap; justify-content: space-between; gap: 12px;
      font-family: system-ui, -apple-system, sans-serif; font-size: 13px; color: var(--muted);
      border-bottom: 1px solid var(--line); padding-bottom: 10px;
    }
    header { text-align: center; padding: 26px 0 18px; border-bottom: 3px double var(--ink); }
    .kicker {
      font-family: system-ui, -apple-system, sans-serif; font-size: 12px;
      letter-spacing: 0.14em; text-transform: uppercase; color: var(--accent); font-weight: 700;
    }
    h1 { margin: 6px 0 4px; font-size: clamp(2rem, 5vw, 3.4rem); letter-spacing: -0.02em; }
    .sub { font-style: italic; color: var(--muted); margin: 0; }

    .filters {
      display: flex; flex-wrap: wrap; gap: 8px; margin: 20px 0;
      font-family: system-ui, -apple-system, sans-serif;
    }
    .filters button {
      border: 1px solid var(--ink); background: var(--paper); color: var(--ink);
      padding: 7px 14px; border-radius: 999px; cursor: pointer; font-size: 13px;
    }
    .filters button.active, .filters button:hover {
      background: var(--ink); color: var(--paper);
    }

    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 18px; }
    .card {
      background: var(--paper); border: 1px solid var(--line); padding: 20px;
      display: flex; flex-direction: column; justify-content: space-between; gap: 14px;
    }
    .cat {
      display: inline-block; font-family: system-ui, sans-serif; font-size: 11px;
      text-transform: uppercase; letter-spacing: 0.08em; background: var(--tag-bg);
      padding: 3px 8px; border-radius: 4px; color: var(--accent); font-weight: 700;
    }
    .card h2 { margin: 10px 0 8px; font-size: 1.25rem; line-height: 1.3; }
    .card p { margin: 0; color: #2b2a27; font-size: 0.98rem; }
    .meta {
      display: flex; justify-content: space-between; align-items: center;
      border-top: 1px solid var(--line); padding-top: 12px;
      font-family: system-ui, sans-serif; font-size: 12px; color: var(--muted);
    }
    .btn {
      border: 1px solid var(--ink); background: transparent; color: var(--ink);
      padding: 6px 10px; cursor: pointer; font-size: 12px;
    }
    .btn:hover { background: var(--ink); color: var(--paper); }

    .qa-panel {
      margin-top: 34px; background: var(--paper); border: 1px solid var(--ink); padding: 22px;
      font-family: system-ui, -apple-system, sans-serif;
    }
    .qa-panel h3 { margin: 0 0 6px; font-family: Georgia, serif; font-size: 1.35rem; }
    .qa-list { display: grid; gap: 10px; margin-top: 14px; }
    .qa-item {
      display: flex; gap: 10px; align-items: flex-start; padding: 10px 12px;
      background: var(--bg); border: 1px solid var(--line); font-size: 14px;
    }
    .qa-item input { margin-top: 3px; }
    .newsletter {
      margin-top: 24px; display: flex; flex-wrap: wrap; gap: 10px;
      background: var(--tag-bg); padding: 18px; border: 1px solid var(--line);
      font-family: system-ui, sans-serif;
    }
    .newsletter input {
      flex: 1 1 240px; padding: 10px 12px; border: 1px solid var(--ink); background: var(--paper);
    }
    .newsletter button {
      padding: 10px 18px; border: 1px solid var(--ink); background: var(--accent);
      color: #fff; cursor: pointer; font-weight: 600;
    }
    footer {
      margin-top: 36px; border-top: 1px solid var(--line); padding-top: 16px;
      font-family: system-ui, sans-serif; font-size: 12px; color: var(--muted);
      display: flex; flex-wrap: wrap; justify-content: space-between; gap: 12px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="topbar">
      <span>Sayı: 00 (Pilot)</span>
      <span>Ajan + İnsan Masası Doğrulamalı</span>
      <span>Tekzip &amp; İletişim: editor@unsalbicakci.example</span>
    </div>

    <header>
      <div class="kicker">Dijital Haber Odası</div>
      <h1>Ünsal Bıçakçı A.Ş.</h1>
      <p class="sub">Keskin analiz, doğrulanmış özet, şeffaf insan imzası.</p>
    </header>

    <nav class="filters" aria-label="Kategoriler" id="filters"></nav>
    <main class="grid" id="newsGrid"></main>

    <section class="qa-panel" id="qaSection">
      <h3>Yayına Giriş Öncesi Doğrulama Kontrol Listesi</h3>
      <p style="margin:0;color:var(--muted);font-size:14px;">
        Ajan taraması + insan masası son imza adımları (tarayıcıda yerel olarak saklanır).
      </p>
      <div class="qa-list" id="qaList"></div>
    </section>

    <form class="newsletter" id="subForm">
      <div style="flex:1 1 100%;font-weight:700;">Sabah Bültenine Katıl</div>
      <input type="email" id="subEmail" placeholder="ornek@alanadi.com" required />
      <button type="submit">Abone Ol (Demo)</button>
      <div id="subMsg" style="flex:1 1 100%;font-size:13px;color:var(--accent);"></div>
    </form>

    <footer>
      <span>© Ünsal Bıçakçı A.Ş. — Kurgu/şablon pilot yayınıdır.</span>
      <span>KVKK · Telif · Düzeltme Politikası</span>
    </footer>
  </div>

  <script>
    const ARTICLES = [
      {
        id: 1,
        cat: "Teknoloji & Yapay Zeka",
        title: "Ajan Tabanlı Haber Odalarında Maliyet Dengesi: Hız mı, Birim API Faturası mı?",
        lead: "Son bir yılda çok sayıda yayın organı, araştırma ve taslak üretimini otonom yapay zeka ajanlarına devretmeye başladı; ancak ilk bilançolar, çok adımlı doğrulama zincirlerinin tahmin edilenden yüksek işlem maliyeti ürettiğini gösteriyor. Editör masaları şimdi tam otomasyon yerine yalnızca kritik eşiklerde tetiklenen hibrit modellere yöneliyor.",
        read: "3 dk",
        status: "Taslak (Onay Bekliyor)"
      },
      {
        id: 2,
        cat: "Ekonomi & Finans",
        title: "KOBİ’lerde Nakit Akışı Baskısı: Vadeli Tahsilat Süreleri Yeniden Masada",
        lead: "Finansman maliyetlerinin seçici seyrettiği dönemde küçük ve orta ölçekli işletmeler, ciro büyümesinden çok tahsilat hızını korumaya odaklanıyor. Tedarik zincirinde uzayan vadeler, erken ödeme iskontoları ve factoring seçenekleri arasında yeni bir denge arayışı yaratıyor.",
        read: "4 dk",
        status: "Kaynak Kontrolünde"
      },
      {
        id: 3,
        cat: "Şehir & Yaşam",
        title: "Banliyö Hatlarında Aktarma Süresi: Sabah Yoğunluğunda Görünmeyen Darboğaz",
        lead: "Ana raylı hatlardaki sefer sıklığı artsa da istasyon çıkışları ile besleme otobüsleri arasındaki bekleme süreleri, kapıdan kapıya yolculuk süresini belirleyici kılıyor. Belediye verileri ve yolcu geri bildirimleri, iyileştirmenin yeni araçtan önce peron-durak senkronizasyonunda yattığını işaret ediyor.",
        read: "3 dk",
        status: "Taslak"
      },
      {
        id: 4,
        cat: "Bilim & Sağlık",
        title: "Dijital Yorgunluk ve Uyku Mimarisinde Yeni Bulgular: Ekran Saati Tek Değişken mi?",
        lead: "Gece saatlerinde ekran kullanımını sınırlamak tek başına uyku kalitesini garanti etmiyor; araştırmacılar son saatlerdeki bildirim yoğunluğu ve zihinsel görev geçişlerinin fizyolojik gevşemeyi geciktirdiğini vurguluyor. Uzmanlar, yatak odası ısısı ve sabit uyanma saatinin etkisinin hâlâ ilk sırada kaldığını belirtiyor.",
        read: "4 dk",
        status: "Uzman Notu Bekleniyor"
      },
      {
        id: 5,
        cat: "Kültür & Medya",
        title: "Kısa Videodan Uzun Bültene Dönüş: Niş Okur Neden Kendi Kutusunu Kuruyor?",
        lead: "Algoritmik akışların yarattığı gündem yorgunluğu, belirli bir uzmanlık alanına odaklanan haftalık bültenlere ve kürasyon yayınlarına olan ilgiyi yeniden canlandırdı. Yayıncılar için temel sınav ise abone sayısını büyütürken editoryal seçiciliği ve bağımsız tonu koruyabilmek.",
        read: "3 dk",
        status: "Yayına Hazır Taslak"
      }
    ];

    const QA_CHECKS = [
      "Kaynak & Birincil Teyit: En az iki bağımsız/resmi kaynağa bağlandı ve bağlam doğrulandı.",
      "Rakam, Oran & Tarih: Sayısal ifadeler, baz yıl ve para birimi çapraz kontrol edildi.",
      "Alıntı & Atıf: Doğrudan alıntılar birebir eşleşti; dolaylı özetler ayrıldı.",
      "Hukuk, Etik & Telif: İftira/hakaret, KVKK, telif ve sponsorluk şeffaflığı onaylandı.",
      "Başlık – Metin Uyumu: Başlık belirsizliği gizlemiyor; spot 5N1K özetini taşıyor."
    ];

    const categories = ["Tümü", ...new Set(ARTICLES.map(a => a.cat))];
    let activeCat = "Tümü";

    const filtersEl = document.getElementById("filters");
    const gridEl = document.getElementById("newsGrid");
    const qaEl = document.getElementById("qaList");

    function renderFilters() {
      filtersEl.innerHTML = "";
      categories.forEach(cat => {
        const btn = document.createElement("button");
        btn.textContent = cat;
        if (cat === activeCat) btn.classList.add("active");
        btn.onclick = () => { activeCat = cat; renderFilters(); renderArticles(); };
        filtersEl.appendChild(btn);
      });
    }

    function renderArticles() {
      gridEl.innerHTML = "";
      const list = activeCat === "Tümü" ? ARTICLES : ARTICLES.filter(a => a.cat === activeCat);
      list.forEach(a => {
        const card = document.createElement("article");
        card.className = "card";
        card.innerHTML = `
          <div>
            <span class="cat">${a.cat}</span>
            <h2>${a.title}</h2>
            <p>${a.lead}</p>
          </div>
          <div class="meta">
            <span>${a.read} · ${a.status}</span>
            <button class="btn" type="button" onclick="scrollToQA(${a.id})">QA Kontrol</button>
          </div>
        `;
        gridEl.appendChild(card);
      });
    }

    function scrollToQA(id) {
      const target = ARTICLES.find(x => x.id === id);
      document.getElementById("qaSection").scrollIntoView({ behavior: "smooth" });
      document.querySelector("#qaSection h3").textContent =
        `Doğrulama Kontrol Listesi — Haber #${id} (${target ? target.cat : ""})`;
    }

    function renderQA() {
      const saved = JSON.parse(localStorage.getItem("ub_qa_v1") || "{}");
      qaEl.innerHTML = "";
      QA_CHECKS.forEach((text, i) => {
        const label = document.createElement("label");
        label.className = "qa-item";
        const cb = document.createElement("input");
        cb.type = "checkbox";
        cb.checked = Boolean(saved[i]);
        cb.onchange = () => {
          saved[i] = cb.checked;
          localStorage.setItem("ub_qa_v1", JSON.stringify(saved));
        };
        const span = document.createElement("span");
        span.textContent = text;
        label.append(cb, span);
        qaEl.appendChild(label);
      });
    }

    document.getElementById("subForm").onsubmit = (e) => {
      e.preventDefault();
      const email = document.getElementById("subEmail").value.trim();
      document.getElementById("subMsg").textContent =
        `${email} adresi yerel demo listesine eklendi. Gerçek abonelik için e-posta servisi (ör. Buttondown/Resend) bağlanmalı.`;
      e.target.reset();
    };

    renderFilters();
    renderArticles();
    renderQA();
  </script>
</body>
</html>
