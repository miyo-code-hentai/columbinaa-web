<script lang="ts">
  import { onMount } from "svelte";

  interface Petal {
    id: number;
    size: number;
    left: number;
    duration: number;
    delay: number;
    color: string;
    blur: string;
    borderRadius: string;
  }

  // Hydro / moonlight colors — blues, silvers, whites
  const petalColors = [
    "rgba(78, 168, 222, 0.5)",
    "rgba(123, 184, 232, 0.4)",
    "rgba(200, 232, 248, 0.35)",
    "rgba(196, 212, 232, 0.3)",
    "rgba(232, 244, 255, 0.25)",
  ];

  let petals: Petal[] = [];

  onMount(() => {
    petals = Array.from({ length: 20 }, (_, i) => ({
      id: i,
      size: Math.random() * 7 + 3,
      left: Math.random() * 106 - 3,
      duration: Math.random() * 16 + 12,
      delay: Math.random() * 22,
      color: petalColors[Math.floor(Math.random() * petalColors.length)],
      blur:
        Math.random() > 0.5
          ? `blur(${(Math.random() * 1.5).toFixed(1)}px)`
          : "none",
      borderRadius: Math.random() > 0.4 ? "50% 0" : "50%",
    }));
  });
</script>

<div class="petals-container" aria-hidden="true">
  {#each petals as p (p.id)}
    <div
      class="petal"
      style="
      width:{p.size}px; height:{p.size}px; left:{p.left}%;
      top:-20px; background:{p.color}; border-radius:{p.borderRadius};
      animation:petals {p.duration}s linear {p.delay}s infinite;
      filter:{p.blur};
    "
    ></div>
  {/each}
</div>

<style>
  .petals-container {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 2;
    overflow: hidden;
  }
  .petal {
    position: absolute;
    opacity: 0;
  }
</style>
