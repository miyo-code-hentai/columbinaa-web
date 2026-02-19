<script lang="ts">
    import { onMount } from "svelte";

    let visible = true;
    let progress = 0;
    let statusText = "Initializing...";

    const messages = [
        "Calling upon the Frost Moon...",
        "Weaving moonlight...",
        "Summoning the Damselette...",
        "The Moon Goddess awaits...",
    ];

    onMount(() => {
        let msgIdx = 0;
        const msgInterval = setInterval(() => {
            msgIdx = (msgIdx + 1) % messages.length;
            statusText = messages[msgIdx];
        }, 700);

        // Simulate loading progress
        const start = performance.now();
        const duration = 2800;

        const tick = (now: number) => {
            const elapsed = now - start;
            progress = Math.min(100, (elapsed / duration) * 100);
            if (progress < 100) {
                requestAnimationFrame(tick);
            } else {
                clearInterval(msgInterval);
                statusText = "Welcome, Traveler.";
                setTimeout(() => {
                    visible = false;
                }, 600);
            }
        };

        requestAnimationFrame(tick);
    });
</script>

{#if visible}
    <div class="loading-screen" class:fade-out={progress >= 100}>
        <!-- Radial glow bg -->
        <div class="loading-bg" aria-hidden="true">
            <div class="glow glow-1"></div>
            <div class="glow glow-2"></div>
            <div class="orbit-ring ring-1"></div>
            <div class="orbit-ring ring-2"></div>
        </div>

        <!-- Center content -->
        <div class="loading-center">
            <!-- Character image frame -->
            <div class="loading-img-frame">
                <!--
          🖼️ Place your Columbina image at: public/images/columbina-loading.png
          Recommended: portrait / splash art, transparent bg preferred
          ~500×700 or similar
        -->
                <img
                    src="/images/columbinaa.jpg"
                    alt="Columbina"
                    class="loading-char-img"
                    on:error={(e) =>
                        ((e.currentTarget as HTMLImageElement).style.display =
                            "none")}
                />

                <!-- Crescent decoration when no image -->
                <div class="crescent-fallback" aria-hidden="true">
                    <svg
                        viewBox="0 0 120 120"
                        fill="none"
                        xmlns="http://www.w3.org/2000/svg"
                    >
                        <circle
                            cx="60"
                            cy="60"
                            r="55"
                            stroke="rgba(78,168,222,0.15)"
                            stroke-width="1"
                        />
                        <path
                            d="M60 15 C40 15, 20 35, 20 60 C20 85, 40 105, 60 105 C45 100, 35 82, 35 60 C35 38, 45 20, 60 15 Z"
                            fill="rgba(78,168,222,0.35)"
                        />
                        <circle
                            cx="60"
                            cy="60"
                            r="28"
                            stroke="rgba(78,168,222,0.2)"
                            stroke-width="0.5"
                            fill="none"
                        />
                    </svg>
                </div>

                <!-- Corner ornaments -->
                <div class="corner tl"></div>
                <div class="corner tr"></div>
                <div class="corner bl"></div>
                <div class="corner br"></div>
            </div>

            <!-- Title -->
            <div class="loading-title-wrap">
                <p class="loading-eyebrow">
                    ✦ &nbsp; Genshin Impact Fan Site &nbsp; ✦
                </p>
                <h1 class="loading-title">Columbina</h1>
                <p class="loading-subtitle">Hyposelenia</p>
                <p class="loading-tagline">
                    <em>Kuutar — The Moon Maiden of Nod-Krai</em>
                </p>
            </div>

            <!-- Progress bar -->
            <div class="loading-bar-wrap">
                <div class="loading-bar">
                    <div
                        class="loading-bar-fill"
                        style="width: {progress}%"
                    ></div>
                    <div
                        class="loading-bar-shimmer"
                        style="left: {Math.max(0, progress - 10)}%"
                    ></div>
                </div>
                <p class="loading-status">{statusText}</p>
            </div>
        </div>

        <!-- Bottom ornament -->
        <div class="loading-bottom" aria-hidden="true">
            <span class="loading-symbol">✦</span>
            <span class="loading-divider"></span>
            <span class="loading-symbol">✦</span>
        </div>
    </div>
{/if}

<style>
    .loading-screen {
        position: fixed;
        inset: 0;
        z-index: 99999;
        background: #04080f;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        transition:
            opacity 0.6s ease,
            visibility 0.6s ease;
    }

    .loading-screen.fade-out {
        animation: loadFadeOut 0.7s ease forwards;
        pointer-events: none;
    }

    /* Background glows */
    .loading-bg {
        position: absolute;
        inset: 0;
        pointer-events: none;
    }

    .glow {
        position: absolute;
        border-radius: 50%;
        filter: blur(100px);
    }

    .glow-1 {
        width: 600px;
        height: 600px;
        background: radial-gradient(
            circle,
            rgba(78, 168, 222, 0.12),
            transparent 70%
        );
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        animation: moonGlow 4s ease-in-out infinite;
    }

    .glow-2 {
        width: 300px;
        height: 300px;
        background: radial-gradient(
            circle,
            rgba(123, 184, 232, 0.08),
            transparent 70%
        );
        top: 20%;
        right: 10%;
        animation: moonGlow 6s ease-in-out infinite 2s;
    }

    /* Orbit rings */
    .orbit-ring {
        position: absolute;
        border-radius: 50%;
        border: 1px solid rgba(78, 168, 222, 0.08);
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        animation: rotateSlow linear infinite;
    }

    .ring-1 {
        width: 500px;
        height: 500px;
        animation-duration: 20s;
    }
    .ring-2 {
        width: 700px;
        height: 700px;
        animation-duration: 35s;
        animation-direction: reverse;
    }

    /* Center layout */
    .loading-center {
        position: relative;
        z-index: 1;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 2rem;
        padding: 2rem;
        max-width: 420px;
        width: 100%;
    }

    /* Image frame */
    .loading-img-frame {
        position: relative;
        width: 200px;
        height: 260px;
        display: flex;
        align-items: center;
        justify-content: center;
        animation: floatY 5s ease-in-out infinite;
    }

    .loading-char-img {
        width: 100%;
        height: 100%;
        object-fit: contain;
        object-position: top;
        filter: drop-shadow(0 0 24px rgba(78, 168, 222, 0.5));
        position: relative;
        z-index: 1;
    }

    /* Crescent fallback (shown when no image) */
    .crescent-fallback {
        position: absolute;
        width: 120px;
        height: 120px;
        animation: crescentSpin 3s ease-in-out infinite;
    }

    /* When image loads, hide fallback */
    .loading-char-img:not([style*="display: none"]) ~ .crescent-fallback {
        display: none;
    }

    /* Corner ornaments */
    .corner {
        position: absolute;
        width: 16px;
        height: 16px;
        border-color: rgba(78, 168, 222, 0.5);
        border-style: solid;
        transition: all 0.3s;
    }
    .corner.tl {
        top: 0;
        left: 0;
        border-width: 1.5px 0 0 1.5px;
    }
    .corner.tr {
        top: 0;
        right: 0;
        border-width: 1.5px 1.5px 0 0;
    }
    .corner.bl {
        bottom: 0;
        left: 0;
        border-width: 0 0 1.5px 1.5px;
    }
    .corner.br {
        bottom: 0;
        right: 0;
        border-width: 0 1.5px 1.5px 0;
    }

    /* Title */
    .loading-title-wrap {
        text-align: center;
    }

    .loading-eyebrow {
        font-family: var(--font-display);
        font-size: 0.5rem;
        letter-spacing: 0.35em;
        text-transform: uppercase;
        color: rgba(78, 168, 222, 0.6);
        margin-bottom: 0.8rem;
    }

    .loading-title {
        font-family: var(--font-display);
        font-size: clamp(2.5rem, 8vw, 4rem);
        background: linear-gradient(
            135deg,
            #e8f4ff 0%,
            #4ea8de 50%,
            #c4d4e8 100%
        );
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: 0.08em;
        line-height: 1;
        margin-bottom: 0.2rem;
        filter: drop-shadow(0 0 30px rgba(78, 168, 222, 0.3));
    }

    .loading-subtitle {
        font-family: var(--font-heading);
        font-size: 1rem;
        letter-spacing: 0.5em;
        text-transform: uppercase;
        color: rgba(78, 168, 222, 0.7);
        margin-bottom: 0.6rem;
    }

    .loading-tagline {
        font-family: var(--font-heading);
        font-size: 0.9rem;
        color: rgba(139, 184, 216, 0.6);
        font-style: italic;
    }

    /* Progress bar */
    .loading-bar-wrap {
        width: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0.8rem;
    }

    .loading-bar {
        width: 100%;
        height: 2px;
        background: rgba(78, 168, 222, 0.1);
        border-radius: 1px;
        overflow: hidden;
        position: relative;
    }

    .loading-bar-fill {
        height: 100%;
        background: linear-gradient(90deg, #4ea8de, #7bb8e8, #c8e8f8);
        border-radius: 1px;
        transition: width 0.15s ease;
        box-shadow: 0 0 8px rgba(78, 168, 222, 0.6);
    }

    .loading-bar-shimmer {
        position: absolute;
        top: 0;
        width: 40px;
        height: 100%;
        background: linear-gradient(
            90deg,
            transparent,
            rgba(255, 255, 255, 0.6),
            transparent
        );
        animation: shimmer 1s ease-in-out infinite;
    }

    .loading-status {
        font-family: var(--font-display);
        font-size: 0.55rem;
        letter-spacing: 0.25em;
        text-transform: uppercase;
        color: rgba(78, 168, 222, 0.5);
        animation: loadTextBlink 1.4s ease-in-out infinite;
    }

    /* Bottom ornament */
    .loading-bottom {
        position: absolute;
        bottom: 2rem;
        left: 50%;
        transform: translateX(-50%);
        display: flex;
        align-items: center;
        gap: 1rem;
    }

    .loading-symbol {
        color: rgba(78, 168, 222, 0.3);
        font-size: 0.6rem;
    }

    .loading-divider {
        width: 120px;
        height: 1px;
        background: linear-gradient(
            90deg,
            transparent,
            rgba(78, 168, 222, 0.2),
            transparent
        );
    }

    @media (max-width: 480px) {
        .loading-img-frame {
            width: 160px;
            height: 200px;
        }
    }
</style>
