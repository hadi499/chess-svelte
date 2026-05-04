<script>
  import { Link } from "svelte-routing";
</script>

<div class="landing-page">
  <div class="hero">
    <h1 class="title">Belajar Catur</h1>
    <p class="subtitle">
      Platform latihan catur interaktif. Tingkatkan taktik, analisis permainan,
      dan kuasai papan catur.
    </p>

    <div class="action-buttons">
      <Link to="/play" class="btn primary">With Timer</Link>
      <Link to="/learn" class="btn secondary">No Timer</Link>
    </div>
  </div>
</div>

<style>
  .landing-page {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 75vh;
    text-align: center;
    animation: fadeIn 1s ease-out;
  }

  .hero {
    max-width: 600px;
  }

  .title {
    font-size: 3.5rem;
    font-weight: 800;
    color: #ecf0f1;
    margin-bottom: 10px;
    letter-spacing: 2px;
    text-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
  }

  .subtitle {
    font-size: 1.2rem;
    line-height: 1.6;
    color: #bdc3c7;
    margin-bottom: 40px;
  }

  .action-buttons {
    display: flex;
    gap: 20px;
    justify-content: center;
  }

  /* Menggunakan :global agar gaya Link (yang di-render sebagai <a>) bisa terbaca */
  :global(.btn) {
    padding: 15px 35px;
    font-size: 1.1rem;
    font-weight: bold;
    text-decoration: none;
    border-radius: 8px;
    transition: all 0.3s ease;
  }

  :global(.btn.primary) {
    background-color: #3498db;
    color: white;
    box-shadow: 0 4px 15px rgba(52, 152, 219, 0.4);
  }

  :global(.btn.primary:hover) {
    background-color: #2980b9;
    transform: translateY(-3px);
  }

  :global(.btn.secondary) {
    background-color: transparent;
    color: #ecf0f1;
    border: 2px solid #7f8c8d;
  }

  :global(.btn.secondary:hover) {
    background-color: #34495e;
    border-color: #bdc3c7;
    transform: translateY(-3px);
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
