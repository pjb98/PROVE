---
title: "$PROVE — Just Can't Prove It"
description: "$PROVE is the meme coin inspired by Officer Doakes from *Dexter*: he knows... he just can't prove it."
---

<!--
NOTE: Replace DEXSCREENER_URL with your live chart URL once it's available.
For Solana tokens on Dexscreener, it looks like:
https://dexscreener.com/solana/<pair-address>?embed=1&theme=dark
-->

<style>
  :root {
    --bg: #0b0c10;
    --card: #11131a;
    --text: #e6eaf2;
    --muted: #9aa4b2;
    --accent: #34c759; /* subtle electric green */
    --accent-2: #7a7cff; /* playful lilac */
    --border: #1c2030;
  }
  html, body {
    margin: 0; padding: 0;
    background: var(--bg);
    color: var(--text);
    font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
    line-height: 1.6;
  }
  .wrap {
    max-width: 1100px;
    margin: 0 auto;
    padding: 24px;
  }
  .nav {
    display: flex; align-items: center; justify-content: space-between;
    gap: 16px; padding: 12px 0; position: sticky; top: 0; background: linear-gradient(180deg, rgba(11,12,16,0.9), rgba(11,12,16,0));
    backdrop-filter: blur(6px);
    z-index: 50;
  }
  .brand {
    display: flex; align-items: center; gap: 12px; text-decoration: none; color: var(--text);
  }
  .brand img { width: 40px; height: 40px; border-radius: 8px; }
  .pill {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 14px; color: var(--text); text-decoration: none;
    background: var(--card); border: 1px solid var(--border);
    padding: 10px 14px; border-radius: 999px;
  }
  .hero {
    display: grid; grid-template-columns: 1.2fr 0.8fr; gap: 28px; align-items: center;
    padding: 28px 0 18px;
  }
  .headline {
    font-size: clamp(32px, 5vw, 56px); line-height: 1.1; letter-spacing: -0.02em; margin: 0 0 12px 0;
  }
  .tagline {
    font-size: 18px; color: var(--muted); margin: 0 0 24px 0;
  }
  .cta-row { display: flex; gap: 12px; flex-wrap: wrap; }
  .cta {
    text-decoration: none; color: #000; background: var(--accent);
    padding: 12px 16px; border-radius: 10px; font-weight: 600;
  }
  .cta.secondary {
    color: var(--text); background: transparent; border: 1px solid var(--border);
  }
  .card-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin: 28px 0;
  }
  .card {
    background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 18px;
  }
  .card h3 { margin-top: 0; margin-bottom: 8px; }
  .section { margin: 28px 0; }
  .section h2 { margin-bottom: 8px; font-size: 28px; }
  .muted { color: var(--muted); }
  .embed {
    background: var(--card); border: 1px solid var(--border); border-radius: 14px; overflow: hidden;
  }
  iframe {
    width: 100%; height: 600px; border: 0;
  }
  .footer {
    margin-top: 36px; padding-top: 16px; border-top: 1px solid var(--border);
    display: flex; flex-wrap: wrap; justify-content: space-between; gap: 12px;
    font-size: 14px; color: var(--muted);
  }
  .doakes {
    background: radial-gradient(90% 90% at 10% 10%, rgba(122,124,255,0.15), rgba(52,199,89,0.1) 50%, transparent 80%);
    border: 1px solid var(--border); border-radius: 14px; padding: 16px; text-align: center;
  }
  .doakes img {
    width: 100%; max-width: 420px; border-radius: 12px; border: 1px solid var(--border);
  }
  @media (max-width: 960px) {
    .hero { grid-template-columns: 1fr; }
    .card-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="wrap">

  <div class="nav">
    <a class="brand" href="#top">
      <img src="./images/prove-icon.png" alt="$PROVE logo" />
      <strong>$PROVE</strong>
    </a>
    <div style="display:flex; gap:10px; flex-wrap: wrap;">
      <a class="pill" href="#chart">Chart</a>
      <a class="pill" href="#tokenomics">Tokenomics</a>
      <a class="pill" href="#how-to-buy">How to Buy</a>
      <a class="pill" href="https://x.com/i/communities/1981166774092546272" target="_blank" rel="noopener">X Community ↗</a>
    </div>
  </div>

  <section class="hero">
    <div>
      <h1 class="headline">$PROVE — Just Can't Prove It</h1>
      <p class="tagline">Inspired by the iconic meme: Officer Doakes knows... he just can't prove it. Clean, professional, and a little unhinged fun.</p>
      <div class="cta-row">
        <a class="cta" href="#chart">View Live Chart</a>
        <a class="cta secondary" href="https://x.com/i/communities/1981166774092546272" target="_blank" rel="noopener">Join the X Community</a>
      </div>

      <div class="card-grid">
        <div class="card">
          <h3>🍩 The Meme</h3>
          <p>“Surprise, m—” (you know the line). Doakes suspects everything. With <strong>$PROVE</strong>, the joke is on the market: you can’t prove a vibe—but you can trade it.</p>
        </div>
        <div class="card">
          <h3>⚙️ Built for Fun</h3>
          <p>Clean UI, low-friction links, and a chart embed so you can watch the story unfold in real time.</p>
        </div>
        <div class="card">
          <h3>🧾 Transparent (Ironic)</h3>
          <p>We publish the basics plainly—no smoke, no mirrors. If you can’t prove it, at least you can <em>verify</em> the essentials.</p>
        </div>
      </div>
    </div>

    <div class="doakes">
      <!-- Replace the image below with your licensed artwork or original image of a Doakes-inspired meme.
           Avoid unlicensed screenshots. -->
      <img src="./images/doakes-meme-placeholder.jpg" alt="Officer Doakes-inspired meme art" />
      <p class="muted" style="margin:8px 0 0 0;">Art placeholder — swap in your licensed Doakes-inspired image.</p>
    </div>
  </section>

  <section id="chart" class="section">
    <h2>Live Chart</h2>
    <p class="muted">Real-time Dexscreener embed. Replace the URL with your token’s live pair link.</p>
    <div class="embed">
      <iframe
        src="https://dexscreener.com/solana/REPLACE-PAIR-ADDRESS?embed=1&theme=dark"
        title="$PROVE Dexscreener Chart"
        loading="lazy"
        allow="clipboard-write; encrypted-media; fullscreen; picture-in-picture"
      ></iframe>
    </div>
  </section>

  <section id="tokenomics" class="section">
    <h2>Tokenomics</h2>
    <div class="card">
      <ul>
        <li><strong>Chain:</strong> Solana</li>
        <li><strong>Ticker:</strong> <code>$PROVE</code></li>
        <li><strong>Supply:</strong> TBD</li>
        <li><strong>Liquidity:</strong> TBD (lock & link here)</li>
        <li><strong>Taxes:</strong> 0 / 0 / 0 (or specify)</li>
      </ul>
      <p class="muted">Update these fields post‑launch. Add links to liquidity locks and contract.</p>
    </div>
  </section>

  <section id="how-to-buy" class="section">
    <h2>How to Buy</h2>
    <ol class="card">
      <li><strong>Fund your wallet:</strong> Use a Solana wallet (e.g., Phantom). Load with SOL.</li>
      <li><strong>Open the chart:</strong> Scroll to the chart above and hit “Trade” on Dexscreener (or add a direct Raydium/Jupiter link).</li>
      <li><strong>Confirm the token:</strong> Double‑check the contract address from the official <a href="https://x.com/i/communities/1981166774092546272" target="_blank" rel="noopener">X community</a>.</li>
      <li><strong>Swap and HODL:</strong> You know the meme—everyone suspects, nobody can prove it.</li>
    </ol>
  </section>

  <section class="section">
    <h2>Roadmap (No Spoilers)</h2>
    <div class="card">
      <ul>
        <li>✅ Launch site + X community</li>
        <li>🚧 Finalize art pack (Doakes‑inspired meme set)</li>
        <li>🧪 Community bounties: “Can’t Prove It” meme contests</li>
        <li>📊 Analytics dashboards & bot integrations</li>
        <li>🎁 Seasonal surprises</li>
      </ul>
    </div>
  </section>

  <section class="section">
    <h2>Community</h2>
    <div class="card">
      <p>Join the conversation, drop your theories, and help Officer Doakes connect the dots (he won’t):</p>
      <p><a class="cta" href="https://x.com/i/communities/1981166774092546272" target="_blank" rel="noopener">Join the X Community</a></p>
    </div>
  </section>

  <div class="footer">
    <span>© $PROVE — “Just can’t prove it.”</span>
    <span>Not financial advice. Memes only. DYOR.</span>
  </div>

</div>
