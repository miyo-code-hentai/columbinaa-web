<script lang="ts">
  import { onMount } from "svelte";

  // 🖼️ Add your images here — place files in public/images/gallery/
  const galleryImages = [
    {
      src: "/images/gallery/gallery-01.jpg",
      alt: "Columbina — Official Art",
      caption: "Official Character Art",
      size: "tall",
    },
    {
      src: "/images/gallery/gallery-02.jpg",
      alt: "Columbina — Fan Art 1",
      caption: "Fan Art",
      size: "normal",
    },
    {
      src: "/images/gallery/gallery-03.jpg",
      alt: "Columbina — Harbinger Lineup",
      caption: "Among the Harbingers",
      size: "wide",
    },
    {
      src: "/images/gallery/gallery-04.jpg",
      alt: "Columbina — Detail Art",
      caption: "Character Detail",
      size: "normal",
    },
    {
      src: "/images/gallery/gallery-05.jpg",
      alt: "Columbina — Illustration",
      caption: "Story Illustration",
      size: "tall",
    },
    {
      src: "/images/gallery/gallery-06.jpg",
      alt: "Columbina — Scenic Art",
      caption: "Scenic Art",
      size: "normal",
    },
  ];

  // Lightbox state
  let lightboxOpen = false;
  let lightboxIndex = 0;
  let brokenImages = new Set<number>();

  $: validImages = galleryImages.filter((_, i) => !brokenImages.has(i));
  $: lightboxImage = validImages[lightboxIndex] ?? null;

  function openLightbox(src: string) {
    const idx = validImages.findIndex((img) => img.src === src);
    if (idx === -1) return;
    lightboxIndex = idx;
    lightboxOpen = true;
    document.body.style.overflow = "hidden";
  }

  function closeLightbox() {
    lightboxOpen = false;
    document.body.style.overflow = "";
  }

  function showPrev() {
    lightboxIndex =
      (lightboxIndex - 1 + validImages.length) % validImages.length;
  }

  function showNext() {
    lightboxIndex = (lightboxIndex + 1) % validImages.length;
  }

  function onImageError(i: number) {
    brokenImages = new Set([...brokenImages, i]);
  }

  onMount(() => {
    const onKeydown = (e: KeyboardEvent) => {
      if (!lightboxOpen) return;
      if (e.key === "Escape") closeLightbox();
      if (e.key === "ArrowLeft") showPrev();
      if (e.key === "ArrowRight") showNext();
    };

    window.addEventListener("keydown", onKeydown);
    return () => window.removeEventListener("keydown", onKeydown);
  });
</script>

<section class="gallery section-padding" id="gallery">
  <div class="container">
    <div class="gallery-header" data-animate>
      <p class="section-eyebrow">✦ &nbsp; Gallery</p>
      <h2 class="section-title">Visual Collection</h2>
      <p class="gallery-intro">
        Fan art, official art, and illustrations celebrating the Damselette.
      </p>
    </div>

    <div class="ornament-divider"><span>✦</span></div>

    <div class="gallery-grid" data-animate>
      {#each galleryImages as image, i}
        <div
          class="gallery-item gallery-item--{image.size}"
          class:broken={brokenImages.has(i)}
          style="animation-delay: {i * 0.08}s"
          role="button"
          tabindex="0"
          on:click={() => !brokenImages.has(i) && openLightbox(image.src)}
          on:keydown={(e) =>
            e.key === "Enter" &&
            !brokenImages.has(i) &&
            openLightbox(image.src)}
        >
          <div class="gallery-img-wrap">
            {#if !brokenImages.has(i)}
              <img
                src={image.src}
                alt={image.alt}
                loading="lazy"
                class="gallery-img"
                on:error={() => onImageError(i)}
              />
              <div class="gallery-overlay">
                <p class="gallery-caption">{image.caption}</p>
                <span class="gallery-zoom-icon">⤢</span>
              </div>
            {:else}
              <div class="gallery-placeholder">
                <span>✦</span>
                <p>{image.src}</p>
              </div>
            {/if}
          </div>
        </div>
      {/each}
    </div>

    <!--
    <p class="gallery-note" data-animate>
      ✦ &nbsp; Add images to <code>/public/images/gallery/</code> and update the
      array in
      <code>GallerySection.svelte</code>
    </p>
    -->
  </div>
</section>

<!-- Lightbox -->
{#if lightboxOpen && lightboxImage}
  <div
    class="lightbox"
    role="dialog"
    aria-modal="true"
    aria-label="Image viewer"
  >
    <!-- svelte-ignore a11y-click-events-have-key-events -->
    <!-- svelte-ignore a11y-no-static-element-interactions -->
    <div class="lightbox-backdrop" on:click={closeLightbox}></div>

    <button class="lightbox-close" on:click={closeLightbox} aria-label="Close"
      >✕</button
    >

    <div class="lightbox-content">
      <img
        src={lightboxImage.src}
        alt={lightboxImage.alt}
        class="lightbox-img"
      />
      <p class="lightbox-caption">{lightboxImage.caption}</p>
    </div>

    <button class="lightbox-nav prev" on:click={showPrev} aria-label="Previous"
      >‹</button
    >
    <button class="lightbox-nav next" on:click={showNext} aria-label="Next"
      >›</button
    >
  </div>
{/if}

<style>
  .gallery-header {
    text-align: center;
    margin-bottom: 1rem;
  }

  .section-eyebrow {
    font-family: var(--font-display);
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--accent-rose);
    margin-bottom: 0.8rem;
    display: block;
  }

  .section-title {
    font-size: clamp(1.8rem, 4vw, 3rem);
    margin-bottom: 1rem;
  }

  .gallery-intro {
    font-family: var(--font-heading);
    font-size: 1.05rem;
    color: var(--text-muted);
    font-style: italic;
  }

  /* Grid */
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 240px;
    gap: 1rem;
  }

  @media (max-width: 900px) {
    .gallery-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
  @media (max-width: 600px) {
    .gallery-grid {
      grid-template-columns: 1fr;
      grid-auto-rows: 260px;
    }
  }

  .gallery-item--tall {
    grid-row: span 2;
  }
  .gallery-item--wide {
    grid-column: span 2;
  }

  @media (max-width: 600px) {
    .gallery-item--tall,
    .gallery-item--wide {
      grid-row: span 1;
      grid-column: span 1;
    }
  }

  .gallery-item {
    position: relative;
    overflow: hidden;
    border: 1px solid var(--border-color);
    cursor: pointer;
    transition: border-color 0.3s;
  }

  .gallery-item:hover {
    border-color: var(--border-glow);
  }
  .gallery-item:focus-visible {
    outline: 2px solid var(--accent-rose);
    outline-offset: 2px;
  }

  .gallery-img-wrap {
    width: 100%;
    height: 100%;
    position: relative;
  }

  .gallery-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
  }

  .gallery-item:hover .gallery-img {
    transform: scale(1.06);
  }

  /* Placeholder */
  .gallery-placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    width: 100%;
    height: 100%;
    background: var(--bg-secondary);
    color: var(--text-muted);
    text-align: center;
    padding: 1rem;
    font-size: 0.72rem;
    word-break: break-all;
    border: 1px dashed var(--border-color);
  }

  .gallery-placeholder span {
    font-size: 1.4rem;
    color: var(--accent-rose);
    opacity: 0.2;
  }

  /* Overlay */
  .gallery-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to top,
      rgba(10, 5, 9, 0.85) 0%,
      transparent 50%
    );
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    padding: 1rem;
    opacity: 0;
    transition: opacity 0.4s;
  }

  .gallery-item:hover .gallery-overlay {
    opacity: 1;
  }

  .gallery-caption {
    font-family: var(--font-heading);
    font-size: 0.9rem;
    color: var(--text-primary);
    font-style: italic;
  }

  .gallery-zoom-icon {
    color: var(--text-secondary);
    font-size: 1.1rem;
    line-height: 1;
    transition: color 0.3s;
  }

  .gallery-item:hover .gallery-zoom-icon {
    color: var(--accent-rose);
  }

  /* Note */
  .gallery-note {
    text-align: center;
    margin-top: 2rem;
    font-size: 0.8rem;
    color: var(--text-muted);
  }

  /*
  .gallery-note code {
    color: var(--accent-pink);
    font-size: 0.75rem;
    background: rgba(78, 168, 222, 0.08);
    padding: 2px 5px;
  }
  */

  /* Lightbox */
  .lightbox {
    position: fixed;
    inset: 0;
    z-index: 9000;
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fadeIn 0.3s ease;
  }

  .lightbox-backdrop {
    position: absolute;
    inset: 0;
    background: rgba(5, 2, 5, 0.95);
    backdrop-filter: blur(10px);
    cursor: pointer;
  }

  .lightbox-content {
    position: relative;
    z-index: 1;
    max-width: 90vw;
    max-height: 90vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    animation: fadeInUp 0.3s ease;
  }

  .lightbox-img {
    max-width: 100%;
    max-height: 80vh;
    object-fit: contain;
    border: 1px solid var(--border-color);
    box-shadow: 0 0 60px rgba(78, 168, 222, 0.2);
  }

  .lightbox-caption {
    font-family: var(--font-heading);
    font-style: italic;
    font-size: 1rem;
    color: var(--text-muted);
  }

  .lightbox-close {
    position: absolute;
    top: 1.5rem;
    right: 1.5rem;
    z-index: 2;
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    color: var(--text-secondary);
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.3s;
    border-radius: 50%;
  }

  .lightbox-close:hover {
    border-color: var(--accent-rose);
    color: var(--accent-rose);
  }

  .lightbox-nav {
    position: absolute;
    z-index: 2;
    top: 50%;
    transform: translateY(-50%);
    background: var(--bg-glass);
    border: 1px solid var(--border-color);
    color: var(--text-secondary);
    width: 48px;
    height: 48px;
    font-size: 1.8rem;
    line-height: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.3s;
    border-radius: 50%;
  }

  .lightbox-nav:hover {
    border-color: var(--accent-rose);
    color: var(--accent-rose);
  }

  .lightbox-nav.prev {
    left: 1.5rem;
  }
  .lightbox-nav.next {
    right: 1.5rem;
  }
</style>
