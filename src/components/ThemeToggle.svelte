<script lang="ts">
    import { onMount } from "svelte";

    let theme: "dark" | "light" = "dark";

    onMount(() => {
        const saved =
            (localStorage.getItem("columbina-theme") as "dark" | "light") ||
            "dark";
        theme = saved;
        document.documentElement.setAttribute("data-theme", saved);
    });

    function toggle() {
        theme = theme === "dark" ? "light" : "dark";
        document.documentElement.setAttribute("data-theme", theme);
        localStorage.setItem("columbina-theme", theme);
    }
</script>

<button
    class="theme-toggle"
    on:click={toggle}
    aria-label="Switch to {theme === 'dark' ? 'light' : 'dark'} mode"
    title="Switch to {theme === 'dark' ? 'light' : 'dark'} mode"
>
    <!-- Moon SVG (dark mode active) -->
    <span class="icon" class:active={theme === "dark"} aria-hidden="true">
        <svg
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            width="18"
            height="18"
        >
            <path
                d="M21 12.79A9 9 0 1 1 11.21 3a7 7 0 1 0 9.79 9.79z"
                fill="currentColor"
                opacity="0.9"
            />
            <circle cx="17" cy="4" r="1" fill="currentColor" opacity="0.5" />
            <circle cx="20" cy="8" r="0.6" fill="currentColor" opacity="0.4" />
            <circle cx="19" cy="2" r="0.5" fill="currentColor" opacity="0.3" />
        </svg>
    </span>

    <!-- Sun SVG (light mode active) -->
    <span class="icon" class:active={theme === "light"} aria-hidden="true">
        <svg
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            width="18"
            height="18"
        >
            <circle cx="12" cy="12" r="5" fill="currentColor" />
            <line
                x1="12"
                y1="2"
                x2="12"
                y2="5"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="12"
                y1="19"
                x2="12"
                y2="22"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="2"
                y1="12"
                x2="5"
                y2="12"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="19"
                y1="12"
                x2="22"
                y2="12"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="4.22"
                y1="4.22"
                x2="6.34"
                y2="6.34"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="17.66"
                y1="17.66"
                x2="19.78"
                y2="19.78"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="4.22"
                y1="19.78"
                x2="6.34"
                y2="17.66"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
            <line
                x1="17.66"
                y1="6.34"
                x2="19.78"
                y2="4.22"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
            />
        </svg>
    </span>
</button>

<style>
    .theme-toggle {
        position: fixed;
        bottom: 5.5rem;
        right: 1.5rem;
        z-index: 200;
        width: 44px;
        height: 44px;
        border-radius: 50%;
        border: 1px solid var(--border-color);
        background: var(--bg-glass);
        backdrop-filter: blur(16px);
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all 0.3s ease;
        box-shadow: 0 4px 16px var(--shadow-color);
        overflow: hidden;
        color: var(--accent-blue);
    }

    .theme-toggle:hover {
        border-color: var(--border-glow);
        transform: scale(1.08);
        box-shadow: 0 0 20px rgba(78, 168, 222, 0.2);
    }

    .icon {
        position: absolute;
        display: flex;
        align-items: center;
        justify-content: center;
        opacity: 0;
        transform: translateY(16px) rotate(-30deg);
        transition:
            opacity 0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
            transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
        pointer-events: none;
    }

    .icon.active {
        opacity: 1;
        transform: translateY(0) rotate(0deg);
    }
</style>
