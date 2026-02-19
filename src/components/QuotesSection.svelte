<script lang="ts">
  import { onMount } from "svelte";

  // Lore-accurate + in-character Columbina quotes
  const quotes = [
    {
      text: "I've been given so many names... Kuutar, Damselette, Goddess. But you call me Columbina. I think I prefer it that way.",
      source: "Columbina",
      context: "To the Traveler, Nod-Krai",
    },
    {
      text: "To Columbina, this planet was never a kind mother. It gave her a singular identity when it birthed her — but that seemed to exhaust all the love it could offer.",
      source: "In-Game Lore",
      context: "Friendship Lv. 1 — A Winter Night",
    },
    {
      text: "Winter, without question. After the restlessness of spring, the clamor of summer, and the bounty of autumn, winter's snow quietly laid a finger across the world's lips — hush.",
      source: "Columbina",
      context: "On her favorite season",
    },
    {
      text: "It was I who brought Luonnotar into being... I gave up a piece of my own soul to create her.",
      source: "Columbina",
      context: "Song of the Welkin Moon, Act VII",
    },
    {
      text: "Night, of course. The world of daylight was filled with too many words beyond her understanding. At least at night, she could clearly feel the pull from beyond the heavens.",
      source: "In-Game Lore",
      context: "Friendship Lv. 3 — True Moon",
    },
    {
      text: "Simply existing along the extension of that meaning was enough to fill Columbina with warmth. Still... nightfall was better when under clear skies.",
      source: "In-Game Lore",
      context: "Character Profile — Shelter",
    },
  ];

  let current = 0;
  let transitioning = false;
  let timer: ReturnType<typeof setInterval>;

  $: quote = quotes[current];

  function goTo(index: number) {
    if (transitioning) return;
    transitioning = true;
    setTimeout(() => {
      current = ((index % quotes.length) + quotes.length) % quotes.length;
      transitioning = false;
    }, 350);
  }

  function prev() {
    clearInterval(timer);
    goTo(current - 1);
    startAutoplay();
  }
  function next() {
    clearInterval(timer);
    goTo(current + 1);
    startAutoplay();
  }
  function jumpTo(i: number) {
    clearInterval(timer);
    goTo(i);
    startAutoplay();
  }
  function startAutoplay() {
    timer = setInterval(() => goTo(current + 1), 6500);
  }

  onMount(() => {
    startAutoplay();
    return () => clearInterval(timer);
  });
</script>

<section class="quotes-section section-padding" id="quotes">
  <div class="container">
    <div class="quotes-header" data-animate>
      <p class="section-eyebrow">✦ &nbsp; Quotes</p>
      <h2 class="section-title">Her Words</h2>
    </div>

    <div class="ornament-divider"><span>✦</span></div>

    <div class="quotes-carousel" data-animate>
      <div class="quote-display glass-card">
        <div class="quote-mark open">"</div>

        <blockquote class="quote-text" class:fade={transitioning}>
          {quote.text}
        </blockquote>

        <div class="quote-mark close">"</div>

        <footer class="quote-footer">
          <span class="quote-dash">—</span>
          <cite class="quote-source">{quote.source}</cite>
          <span class="quote-context" class:fade={transitioning}
            >{quote.context}</span
          >
        </footer>
      </div>

      <div class="quotes-nav">
        <button
          class="quote-nav-btn"
          on:click={prev}
          aria-label="Previous quote"
        >
          <svg viewBox="0 0 24 24" fill="none" width="18" height="18">
            <polyline
              points="15 18 9 12 15 6"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </button>
        <div class="quote-dots">
          {#each quotes as _, i}
            <button
              class="dot"
              class:active={i === current}
              on:click={() => jumpTo(i)}
              aria-label="Quote {i + 1}"
            ></button>
          {/each}
        </div>
        <button class="quote-nav-btn" on:click={next} aria-label="Next quote">
          <svg viewBox="0 0 24 24" fill="none" width="18" height="18">
            <polyline
              points="9 18 15 12 9 6"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </button>
      </div>
    </div>

    <details class="all-quotes" data-animate>
      <summary>View all quotes ✦</summary>
      <div class="all-quotes-list">
        {#each quotes as q, i}
          <div class="all-quote-item">
            <span class="all-quote-num">{String(i + 1).padStart(2, "0")}</span>
            <div>
              <p class="all-quote-text">"{q.text}"</p>
              <p class="all-quote-src">— {q.source} · {q.context}</p>
            </div>
          </div>
        {/each}
      </div>
    </details>
  </div>
</section>

<style>
  .quotes-header {
    text-align: center;
    margin-bottom: 1rem;
  }

  .section-eyebrow {
    font-family: var(--font-display);
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--accent-blue);
    margin-bottom: 0.8rem;
    display: block;
  }

  .section-title {
    font-size: clamp(1.8rem, 4vw, 3rem);
  }

  .quotes-carousel {
    max-width: 760px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .quote-display {
    padding: 3rem;
    position: relative;
    text-align: center;
    min-height: 220px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1.5rem;
  }

  .quote-mark {
    font-family: var(--font-heading);
    font-size: 5rem;
    line-height: 0.5;
    color: var(--accent-blue);
    opacity: 0.2;
    user-select: none;
    position: absolute;
  }
  .quote-mark.open {
    top: 1.5rem;
    left: 2rem;
  }
  .quote-mark.close {
    bottom: 1rem;
    right: 2rem;
  }

  .quote-text {
    font-family: var(--font-heading);
    font-size: clamp(1.05rem, 2.2vw, 1.4rem);
    line-height: 1.8;
    color: var(--text-heading);
    font-style: italic;
    font-weight: 300;
    max-width: 600px;
    transition:
      opacity 0.35s ease,
      transform 0.35s ease;
  }
  .quote-text.fade {
    opacity: 0;
    transform: translateY(8px);
  }

  .quote-footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.25rem;
  }
  .quote-dash {
    color: var(--accent-blue);
    font-size: 1.2rem;
  }

  .quote-source {
    font-family: var(--font-display);
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent-blue);
    font-style: normal;
  }

  .quote-context {
    font-size: 0.82rem;
    color: var(--text-muted);
    font-style: italic;
    transition: opacity 0.35s;
  }
  .quote-context.fade {
    opacity: 0;
  }

  .quotes-nav {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1.5rem;
  }

  .quote-nav-btn {
    background: none;
    border: 1px solid var(--border-color);
    color: var(--text-secondary);
    width: 40px;
    height: 40px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    border-radius: 50%;
  }
  .quote-nav-btn:hover {
    border-color: var(--accent-blue);
    color: var(--accent-blue);
    background: rgba(78, 168, 222, 0.08);
  }

  .quote-dots {
    display: flex;
    gap: 0.6rem;
    align-items: center;
  }
  .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    border: none;
    background: var(--text-muted);
    cursor: pointer;
    transition: all 0.3s;
    padding: 0;
  }
  .dot.active {
    background: var(--accent-blue);
    width: 20px;
    border-radius: 3px;
  }

  .all-quotes {
    max-width: 760px;
    margin: 2rem auto 0;
    border: 1px solid var(--border-color);
    padding: 1rem 1.5rem;
    transition: border-color 0.3s;
  }
  .all-quotes:hover {
    border-color: var(--border-glow);
  }

  .all-quotes summary {
    font-family: var(--font-display);
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--text-muted);
    cursor: pointer;
    transition: color 0.3s;
  }
  .all-quotes summary:hover {
    color: var(--accent-blue);
  }

  .all-quotes-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: 1.5rem;
  }

  .all-quote-item {
    display: flex;
    gap: 1.5rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--border-color);
  }

  .all-quote-num {
    font-family: var(--font-display);
    font-size: 0.7rem;
    color: var(--accent-blue);
    opacity: 0.45;
    flex-shrink: 0;
    padding-top: 0.2rem;
  }
  .all-quote-text {
    font-family: var(--font-heading);
    font-size: 1rem;
    font-style: italic;
    color: var(--text-secondary);
    margin-bottom: 0.4rem;
  }
  .all-quote-src {
    font-size: 0.78rem;
    color: var(--text-muted);
  }
</style>
