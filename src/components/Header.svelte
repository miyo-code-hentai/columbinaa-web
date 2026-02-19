<script lang="ts">
  import { onMount } from "svelte";

  let scrolled = false;
  let mobileOpen = false;
  let activeSection = "home";

  const navLinks = [
    { href: "#home", label: "Home" },
    { href: "#about", label: "About" },
    { href: "#lore", label: "Lore" },
    { href: "#gallery", label: "Gallery" },
    { href: "#quotes", label: "Quotes" },
  ];

  onMount(() => {
    const onScroll = () => {
      scrolled = window.scrollY > 60;
      const sections = ["home", "about", "lore", "gallery", "quotes"];
      for (const id of [...sections].reverse()) {
        const el = document.getElementById(id);
        if (el && window.scrollY >= el.offsetTop - 140) {
          activeSection = id;
          break;
        }
      }
    };
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  });

  function closeMobile() {
    mobileOpen = false;
  }
  function toggleMobile() {
    mobileOpen = !mobileOpen;
  }
</script>

<header class="site-header" class:scrolled>
  <div class="header-inner container">
    <!-- Logo -->
    <a href="/" class="logo" aria-label="Home" on:click={closeMobile}>
      <!-- Crescent moon SVG logo mark -->
      <svg
        class="logo-mark"
        viewBox="0 0 32 32"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        width="28"
        height="28"
        aria-hidden="true"
      >
        <circle
          cx="16"
          cy="16"
          r="14"
          stroke="currentColor"
          stroke-width="0.6"
          opacity="0.3"
        />
        <path
          d="M16 4 C10 4, 5 9.5, 5 16 C5 22.5, 10 28, 16 28 C12 26, 9 21.5, 9 16 C9 10.5, 12 5.5, 16 4 Z"
          fill="currentColor"
          opacity="0.85"
        />
        <circle cx="22" cy="10" r="1.2" fill="currentColor" opacity="0.4" />
        <circle cx="25" cy="16" r="0.8" fill="currentColor" opacity="0.3" />
        <circle cx="21" cy="22" r="0.6" fill="currentColor" opacity="0.25" />
      </svg>
      <div class="logo-text-wrap">
        <span class="logo-text">Columbina</span>
        <span class="logo-sub">Hyposelenia</span>
      </div>
    </a>

    <!-- Desktop Nav -->
    <nav class="nav-links" aria-label="Main navigation">
      {#each navLinks as link}
        <a
          href={link.href}
          class="nav-link"
          class:active={activeSection === link.href.slice(1)}
        >
          {link.label}
        </a>
      {/each}
    </nav>

    <!-- Hamburger -->
    <button
      class="hamburger"
      class:open={mobileOpen}
      on:click={toggleMobile}
      aria-label="Toggle menu"
      aria-expanded={mobileOpen}
    >
      <svg
        class="ham-icon"
        viewBox="0 0 24 24"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        width="22"
        height="22"
      >
        {#if mobileOpen}
          <!-- X icon -->
          <line
            x1="5"
            y1="5"
            x2="19"
            y2="19"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
          />
          <line
            x1="19"
            y1="5"
            x2="5"
            y2="19"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
          />
        {:else}
          <!-- Hamburger lines (slightly decorated) -->
          <line
            x1="4"
            y1="8"
            x2="20"
            y2="8"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
          />
          <line
            x1="7"
            y1="12"
            x2="20"
            y2="12"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
          />
          <line
            x1="4"
            y1="16"
            x2="20"
            y2="16"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
          />
        {/if}
      </svg>
    </button>
  </div>

  <!-- Mobile Nav -->
  <nav class="mobile-nav" class:open={mobileOpen} aria-hidden={!mobileOpen}>
    {#each navLinks as link}
      <a href={link.href} class="mobile-nav-link" on:click={closeMobile}>
        <span class="mobile-link-icon">✦</span>
        {link.label}
      </a>
    {/each}
  </nav>
</header>

<style>
  .site-header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    padding: 1.6rem 0;
    transition: all 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
  }

  .site-header.scrolled {
    background: var(--bg-glass);
    backdrop-filter: blur(28px);
    -webkit-backdrop-filter: blur(28px);
    border-bottom: 1px solid var(--border-color);
    padding: 1rem 0;
    box-shadow: 0 4px 32px var(--shadow-color);
  }

  .header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 2rem;
  }

  /* Logo */
  .logo {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    text-decoration: none;
    color: var(--accent-blue);
    transition: color 0.3s ease;
    flex-shrink: 0;
  }
  .logo:hover {
    color: var(--accent-indigo);
  }

  .logo-mark {
    color: var(--accent-blue);
    flex-shrink: 0;
    filter: drop-shadow(0 0 6px rgba(78, 168, 222, 0.4));
    transition: filter 0.3s;
  }
  .logo:hover .logo-mark {
    filter: drop-shadow(0 0 10px rgba(78, 168, 222, 0.7));
  }

  .logo-text-wrap {
    display: flex;
    flex-direction: column;
    gap: 0;
    line-height: 1;
  }

  .logo-text {
    font-family: var(--font-display);
    font-size: 1.05rem;
    letter-spacing: 0.12em;
    background: var(--gradient-text);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-transform: none;
    font-weight: 400;
  }

  .logo-sub {
    font-family: var(--font-heading);
    font-size: 0.6rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: rgba(78, 168, 222, 0.5);
    -webkit-text-fill-color: initial;
  }

  /* Desktop nav */
  .nav-links {
    display: flex;
    align-items: center;
    gap: 0.2rem;
  }

  .nav-link {
    font-family: var(--font-display);
    font-size: 0.67rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--text-secondary);
    text-decoration: none;
    padding: 0.6em 1.1em;
    position: relative;
    transition: color 0.3s ease;
  }

  .nav-link::after {
    content: "";
    position: absolute;
    bottom: 2px;
    left: 50%;
    transform: translateX(-50%) scaleX(0);
    width: 70%;
    height: 1px;
    background: var(--gradient-accent);
    transition: transform 0.3s ease;
  }

  .nav-link:hover,
  .nav-link.active {
    color: var(--accent-blue);
  }

  .nav-link.active::after,
  .nav-link:hover::after {
    transform: translateX(-50%) scaleX(1);
  }

  /* Hamburger */
  .hamburger {
    display: none;
    background: none;
    border: 1px solid var(--border-color);
    color: var(--text-secondary);
    cursor: pointer;
    padding: 6px;
    border-radius: var(--border-radius);
    transition: all 0.3s;
    line-height: 0;
  }
  .hamburger:hover {
    border-color: var(--accent-blue);
    color: var(--accent-blue);
  }

  .ham-icon {
    display: block;
    transition: color 0.3s;
  }

  /* Mobile nav */
  .mobile-nav {
    display: flex;
    flex-direction: column;
    background: var(--bg-glass);
    backdrop-filter: blur(24px);
    border-top: 1px solid var(--border-color);
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
  }
  .mobile-nav.open {
    max-height: 360px;
  }

  .mobile-nav-link {
    font-family: var(--font-display);
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--text-secondary);
    text-decoration: none;
    padding: 1rem 2rem;
    border-bottom: 1px solid var(--border-color);
    transition:
      color 0.3s,
      background 0.3s,
      padding 0.3s;
    display: flex;
    align-items: center;
    gap: 0.8rem;
  }
  .mobile-nav-link:hover {
    color: var(--accent-blue);
    background: rgba(78, 168, 222, 0.04);
    padding-left: 2.4rem;
  }

  .mobile-link-icon {
    color: var(--accent-blue);
    font-size: 0.5rem;
    opacity: 0.5;
  }

  @media (max-width: 768px) {
    .nav-links {
      display: none;
    }
    .hamburger {
      display: flex;
    }
  }
</style>
