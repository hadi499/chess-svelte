<script>
  import { Router, Route, Link } from "svelte-routing";
  import Home from "./lib/Home.svelte";
  import PlayChess from "./lib/PlayChess.svelte";
  import LearnChess from "./lib/LearnChess.svelte";

  // Properti wajib untuk svelte-routing
  export let url = "";
</script>

<!-- Bungkus seluruh aplikasi di dalam Router -->
<Router {url}>
  <!-- Navbar Elegan di Bagian Atas -->
  <nav class="navbar">
    <div class="nav-brand">
      <Link to="/" class="logo">♚ Les Baloggarut</Link>
    </div>
    <div class="nav-links">
      <!-- Gunakan getProps untuk menambahkan class 'active-link' jika halamannya sedang dibuka -->
      <Link
        to="/play"
        getProps={({ isCurrent }) => ({
          class: isCurrent ? "nav-item active-link" : "nav-item",
        })}
      >
        With Timer
      </Link>
      <Link
        to="/learn"
        getProps={({ isCurrent }) => ({
          class: isCurrent ? "nav-item active-link" : "nav-item",
        })}
      >
        No Timer
      </Link>
    </div>
  </nav>

  <!-- Area Konten yang Berubah Sesuai URL -->
  <main class="app-content">
    <Route path="/">
      <Home />
    </Route>

    <Route path="/play">
      <PlayChess />
    </Route>

    <Route path="/learn">
      <LearnChess />
    </Route>
  </main>
</Router>

<style>
  /* --- DESAIN NAVBAR ELEGANT --- */
  /* Pastikan padding: 0 pada body */
  :global(html),
  :global(body),
  :global(#app) {
    margin: 0 !important;
    padding: 0 !important;
    width: 100%;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    font-family: "Segoe UI", sans-serif;
    background-color: #2c3e50;
    color: white;
  }

  /* Perbarui navbar agar membentang 100% tanpa celah */
  .navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 50px;
    background-color: #1a252f;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);

    position: sticky;
    top: 0;
    left: 0;
    width: 100%; /* <-- Tambahkan ini */
    box-sizing: border-box; /* <-- Tambahkan ini agar padding tidak menambah lebar elemen */
    z-index: 100;
  }

  .nav-brand {
    display: flex;
    align-items: center;
  }

  :global(.logo) {
    font-size: 1.8rem;
    font-weight: 800;
    color: #f1c40f;
    text-decoration: none;
    letter-spacing: 1px;
  }

  .nav-links {
    display: flex;
    gap: 40px;
  }

  :global(.nav-item) {
    color: #ecf0f1;
    text-decoration: none;
    font-size: 1.1rem;
    font-weight: 600;
    padding-bottom: 5px;
    border-bottom: 2px solid transparent;
    transition: 0.3s;
  }

  :global(.nav-item:hover) {
    color: #3498db;
    border-bottom: 2px solid #3498db;
  }

  :global(.nav-item.active-link) {
    color: #f1c40f; /* Warna kuning emas agar beda dengan hover biasa */
    border-bottom: 2px solid #f1c40f;
  }

  .app-content {
    width: 100%;
  }

  /* --- CSS GLOBAL UNTUK PAPAN CATUR (Dipertahankan) --- */
  :global(body) {
    display: flex;
    flex-direction: column;
    font-family: "Segoe UI", sans-serif;
    background-color: #2c3e50;
    color: white;
    margin: 0;
    min-height: 100vh;
  }
  :global(.game-container) {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }
  :global(.layout-utama) {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 40px;
    margin-bottom: 10px;
  }

  :global(.player-panel) {
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #34495e;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
    gap: 15px;
  }
  :global(.player-panel h3) {
    margin: 0;
    font-size: 18px;
    color: #bdc3c7;
    text-transform: uppercase;
    letter-spacing: 2px;
  }

  :global(.timer) {
    font-size: 24px;
    font-weight: bold;
    font-family: monospace;
    padding: 5px 15px;
    border-radius: 5px;
    background-color: #2c3e50;
    transition: 0.3s;
  }
  :global(.active-timer) {
    background-color: #e74c3c;
    color: white;
  }

  :global(.graveyard) {
    font-size: 35px;
    padding: 15px;
    border-radius: 8px;
    box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.4);
    width: 120px;
    min-height: 400px;
    text-align: center;
    word-break: break-all;
    line-height: 1.4;
  }
  :global(#graveyard-white) {
    background-color: #2c3e50;
    color: #ffffff;
  }
  :global(#graveyard-black) {
    background-color: #ecf0f1;
    color: #000000;
  }

  :global(.board-area) {
    display: grid;
    grid-template-columns: 30px max-content;
    grid-template-rows: max-content 30px;
    align-items: center;
    justify-items: center;
    gap: 5px;
  }
  :global(.board-wrapper) {
    padding: 8px;
    background-color: #ecf0f1;
    border-radius: 8px;
    grid-column: 2;
    grid-row: 1;
    transition: 0.3s;
  }
  :global(.board-check) {
    box-shadow: 0 0 20px rgba(231, 76, 60, 0.8);
    border: 2px solid #e74c3c;
  }

  :global(#chessboard) {
    display: grid;
    grid-template-columns: repeat(8, 80px);
    grid-template-rows: repeat(8, 80px);
    border: 4px solid #222;
  }
  :global(.square) {
    width: 80px;
    height: 80px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 60px;
    cursor: pointer;
    user-select: none;
    position: relative;
  }
  :global(.square:hover) {
    opacity: 0.8;
  }
  :global(.light) {
    background-color: #f0d9b5;
    color: #000;
  }
  :global(.dark) {
    background-color: #b58863;
    color: #000;
  }
  :global(.selected) {
    background-color: #ffeb3b !important;
  }

  :global(.valid-move::after) {
    content: "";
    display: block;
    width: 25px;
    height: 25px;
    background-color: rgba(0, 0, 0, 0.2);
    border-radius: 50%;
    position: absolute;
    z-index: 10;
  }
  :global(.valid-move.has-enemy::after) {
    background-color: transparent;
    border: 4px solid rgba(231, 76, 60, 0.6);
    width: 70px;
    height: 70px;
  }

  :global(.ranks),
  :global(.files) {
    font-weight: bold;
    font-size: 18px;
    color: #bdc3c7;
    display: flex;
  }
  :global(.ranks) {
    flex-direction: column;
    height: 640px;
    grid-column: 1;
    grid-row: 1;
  }
  :global(.ranks span) {
    height: 80px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  :global(.files) {
    width: 640px;
    grid-column: 2;
    grid-row: 2;
  }
  :global(.files span) {
    width: 80px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  :global(.controls) {
    text-align: center;
  }
  :global(.check-alert) {
    color: #e74c3c;
    margin-left: 10px;
  }

  :global(.action-btn) {
    padding: 10px 20px;
    font-size: 16px;
    font-weight: bold;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
  }
  :global(.reset-btn) {
    background-color: #27ae60;
    margin-bottom: 10px;
  }
  :global(.reset-btn:hover) {
    background-color: #2ecc71;
  }

  /* --- CSS KOTAK HISTORI (NOTASI) --- */
  :global(.history-container) {
    width: 100%;
    max-width: 800px;
    background-color: #34495e;
    border-radius: 8px;
    padding: 15px;
    margin-top: 10px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    box-sizing: border-box;
  }

  :global(.history-list) {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    max-height: 120px;
    overflow-y: auto; /* Scroll otomatis jika langkah sudah banyak */
    padding-right: 5px;
  }

  /* --- CSS KOTAK HISTORI (NOTASI) DI POJOK KANAN ATAS --- */
  :global(.history-container) {
    position: fixed; /* Membuatnya melayang */
    top: 100px; /* Jarak dari atas (di bawah navbar) */
    right: 30px; /* Menempel di pojok kanan */
    width: 170px; /* Lebar panel histori */
    background-color: #34495e;
    border-radius: 8px;
    padding: 15px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
    box-sizing: border-box;
    z-index: 50;
  }

  :global(.history-list) {
    display: flex;
    flex-direction: column; /* Mengubah susunan menjadi atas ke bawah (vertikal) */
    gap: 5px;
    max-height: calc(
      100vh - 200px
    ); /* Ketinggian maksimal dinamis mengikuti layar */
    overflow-y: auto;
    padding-right: 5px;
  }

  /* Kustomisasi scrollbar agar cantik */
  :global(.history-list::-webkit-scrollbar) {
    width: 8px;
  }
  :global(.history-list::-webkit-scrollbar-track) {
    background: #2c3e50;
    border-radius: 4px;
  }
  :global(.history-list::-webkit-scrollbar-thumb) {
    background: #7f8c8d;
    border-radius: 4px;
  }

  :global(.history-item) {
    display: flex;
    background-color: #2c3e50;
    padding: 8px 12px;
    border-radius: 4px;
    font-family: monospace;
    font-size: 16px;
  }

  :global(.move-num) {
    color: #7f8c8d;
    width: 25px;
  } /* Lebar tetap untuk nomor urut */
  :global(.move-w) {
    color: #ecf0f1;
    font-weight: bold;
    width: 40px;
  } /* Lebar langkah putih */
  :global(.move-b) {
    color: #bdc3c7;
    width: 40px;
  } /* Lebar langkah hitam */
  /* Kotak asal (tempat yang ditinggalkan bidak) */
  :global(.last-move-from) {
    background-color: rgba(
      36,
      101,
      197,
      0.3
    ) !important; /* Kuning transparan/pudar */
  }

  /* Kotak tujuan (tempat bidak mendarat) */
  :global(.last-move-to) {
    background-color: rgba(
      195,
      217,
      238,
      0.6
    ) !important; /* Kuning yang lebih jelas */
    /* Alternatif: bisa pakai border kalau tidak mau full warna */
    /* border: 3px solid #f1c40f; box-sizing: border-box; */
  }
</style>
