<script lang="ts">
  import { onMount, onDestroy } from "svelte";

  let audio: HTMLAudioElement;
  let isPlaying = false;
  let isMuted = true; // default muted

  onMount(() => {
    audio = document.getElementById("bg-audio") as HTMLAudioElement;
    if (!audio) return;

    audio.muted = isMuted;

    const onPlay = () => (isPlaying = true);
    const onPause = () => (isPlaying = false);

    audio.addEventListener("play", onPlay);
    audio.addEventListener("pause", onPause);

    return () => {
      audio.removeEventListener("play", onPlay);
      audio.removeEventListener("pause", onPause);
    };
  });

  function togglePlay() {
    if (!audio) return;
    if (isPlaying) {
      audio.pause();
    } else {
      audio.play().catch(() => {});
    }
  }

  function toggleMute() {
    isMuted = !isMuted;
    if (audio) audio.muted = isMuted;
  }
</script>

<!--
  🎵 Place your audio file at: public/music/columbina-theme.mp3
  Supported: .mp3 / .ogg
-->
<audio id="bg-audio" loop preload="metadata" muted>
  <source src="/music/nod-krai.mp3" type="audio/mpeg" />
  <source src="/music/columbina-theme.ogg" type="audio/ogg" />
</audio>

<div class="music-player" class:playing={isPlaying} class:muted={isMuted}>
  <div class="player-inner">
    <!-- Play / Pause -->
    <button
      class="player-btn play-btn"
      on:click={togglePlay}
      aria-label={isPlaying ? "Pause" : "Play"}
    >
      {#if isPlaying}
        <!-- Pause icon -->
        <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor">
          <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z" />
        </svg>
      {:else}
        <!-- Play icon -->
        <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor">
          <path d="M8 5v14l11-7z" />
        </svg>
      {/if}
    </button>

    <!-- Animated notes + label -->
    <div class="music-info">
      <div class="music-notes">
        <span class="note n1">♪</span>
        <span class="note n2">♫</span>
        <span class="note n3">♩</span>
      </div>
      <span class="music-label">Columbina's Theme</span>
    </div>

    <!-- Mute / Unmute -->
    <button
      class="player-btn vol-btn"
      on:click={toggleMute}
      aria-label={isMuted ? "Unmute" : "Mute"}
    >
      {#if isMuted}
        <!-- Muted icon -->
        <svg viewBox="0 0 24 24" width="15" height="15" fill="currentColor">
          <path
            d="M16.5 12c0-1.77-1.02-3.29-2.5-4.03v2.21l2.45 2.45c.03-.2.05-.41.05-.63zm2.5 0c0 .94-.2 1.82-.54 2.64l1.51 1.51C20.63 14.91 21 13.5 21 12c0-4.28-2.99-7.86-7-8.77v2.06c2.89.86 5 3.54 5 6.71zM4.27 3L3 4.27 7.73 9H3v6h4l5 5v-6.73l4.25 4.25c-.67.52-1.42.93-2.25 1.18v2.06c1.38-.31 2.63-.95 3.69-1.81L19.73 21 21 19.73l-9-9L4.27 3zM12 4L9.91 6.09 12 8.18V4z"
          />
        </svg>
      {:else}
        <!-- Sound icon -->
        <svg viewBox="0 0 24 24" width="15" height="15" fill="currentColor">
          <path
            d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02z"
          />
        </svg>
      {/if}
    </button>
  </div>
</div>

<style>
  .music-player {
    position: fixed;
    bottom: 1.5rem;
    right: 1.5rem;
    z-index: 200;
  }

  .player-inner {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    background: var(--bg-glass);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid var(--border-color);
    border-radius: 50px;
    padding: 0.5rem 0.8rem;
    box-shadow: 0 4px 20px var(--shadow-color);
    transition:
      border-color 0.3s,
      box-shadow 0.3s;
  }

  .player-inner:hover {
    border-color: var(--border-glow);
    box-shadow:
      0 0 16px rgba(232, 67, 106, 0.15),
      0 4px 20px var(--shadow-color);
  }

  .player-btn {
    background: none;
    border: none;
    color: var(--text-secondary);
    cursor: pointer;
    padding: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition:
      color 0.3s,
      background 0.3s;
  }

  .player-btn:hover {
    color: var(--accent-rose);
    background: rgba(232, 67, 106, 0.1);
  }

  .play-btn {
    width: 30px;
    height: 30px;
    border: 1px solid var(--border-color) !important;
    color: var(--accent-rose);
    border-radius: 50%;
  }

  .play-btn:hover {
    background: rgba(232, 67, 106, 0.15) !important;
    border-color: var(--accent-rose) !important;
  }

  /* Music info */
  .music-info {
    display: flex;
    flex-direction: column;
    gap: 1px;
    min-width: 80px;
  }

  .music-label {
    font-family: var(--font-display);
    font-size: 0.48rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    white-space: nowrap;
  }

  /* Animated notes */
  .music-notes {
    display: flex;
    gap: 3px;
    height: 14px;
    align-items: flex-end;
  }

  .note {
    font-size: 0.7rem;
    color: var(--accent-rose);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .playing .note {
    opacity: 1;
  }

  .playing .n1 {
    animation: noteBounce 1.4s ease-in-out infinite 0s;
  }
  .playing .n2 {
    animation: noteBounce 1.4s ease-in-out infinite 0.25s;
  }
  .playing .n3 {
    animation: noteBounce 1.4s ease-in-out infinite 0.5s;
  }

  @keyframes noteBounce {
    0%,
    100% {
      transform: translateY(0);
      opacity: 0.4;
    }
    50% {
      transform: translateY(-6px);
      opacity: 1;
    }
  }

  .muted .player-inner {
    opacity: 0.7;
  }
</style>
