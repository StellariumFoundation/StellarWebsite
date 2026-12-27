<script lang="ts">
  import { Images, X, ChevronLeft, ChevronRight, ZoomIn, RefreshCw } from '@lucide/svelte';
  import { fade } from 'svelte/transition';

  let images = $state<string[]>([]);
  let isLoading = $state(true);
  let errorMsg = $state<string | null>(null);
  let activeIndex = $state<number | null>(null);
  let touchStartX = $state(0);

  async function loadGallery() {
    isLoading = true;
    errorMsg = null;
    try {
      const res = await fetch('/gallery.json');
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = await res.json();
      images = Array.isArray(data) ? data.filter((item): item is string => typeof item === 'string') : [];
    } catch (e) {
      errorMsg = 'Could not load the gallery. Please try again.';
      console.warn('Gallery load failed', e);
    } finally {
      isLoading = false;
    }
  }

  $effect(() => {
    loadGallery();
  });

  function openAt(index: number) {
    activeIndex = index;
  }

  function close() {
    activeIndex = null;
  }

  function showPrev() {
    if (activeIndex === null || images.length === 0) return;
    activeIndex = (activeIndex - 1 + images.length) % images.length;
  }

  function showNext() {
    if (activeIndex === null || images.length === 0) return;
    activeIndex = (activeIndex + 1) % images.length;
  }

  function onTouchStart(e: TouchEvent) {
    touchStartX = e.touches[0]?.clientX ?? 0;
  }

  function onTouchEnd(e: TouchEvent) {
    const endX = e.changedTouches[0]?.clientX ?? touchStartX;
    const dx = endX - touchStartX;
    if (Math.abs(dx) < 50) return;
    if (dx < 0) showNext();
    else showPrev();
  }

  $effect(() => {
    if (activeIndex === null) return;

    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') close();
      else if (e.key === 'ArrowLeft') showPrev();
      else if (e.key === 'ArrowRight') showNext();
    };

    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  });

  $effect(() => {
    if (activeIndex === null || images.length < 2) return;
    for (const offset of [-1, 1]) {
      const i = (activeIndex + offset + images.length) % images.length;
      const preload = new Image();
      preload.src = images[i];
    }
  });
</script>

<div class="flex flex-col h-full overflow-y-auto no-scrollbar w-full max-w-5xl lg:max-w-7xl mx-auto p-4 sm:p-6 lg:p-10 xl:p-12 items-center bg-transparent">
  <div class="mb-6 lg:mb-10 flex flex-col items-center">
    <div class="bg-[var(--color-tertiary)]/10 text-[var(--color-tertiary)] border border-[var(--color-tertiary)]/20 p-2.5 lg:p-3.5 rounded-full mb-3 shrink-0">
      <Images size={24} class="lg:w-8 lg:h-8" />
    </div>
    <h1 class="text-2xl sm:text-3xl lg:text-5xl xl:text-6xl font-normal text-center uppercase tracking-widest text-[var(--color-primary)]">Stellarium Gallery</h1>
    <p class="text-center text-xs sm:text-sm lg:text-base xl:text-lg text-gray-400 mt-2 lg:mt-4 max-w-sm lg:max-w-xl xl:max-w-2xl tracking-wide leading-relaxed">
      Moments and milestones from the Stellarium Foundation.
    </p>
    {#if !isLoading && !errorMsg && images.length > 0}
      <span class="mt-3 text-[10px] lg:text-xs uppercase tracking-[0.25em] text-gray-500 font-mono">{images.length} Images</span>
    {/if}
  </div>

  {#if isLoading}
    <div class="flex justify-center items-center h-48">
      <div class="w-8 h-8 border-4 border-[var(--color-tertiary)] border-t-transparent rounded-full animate-spin" />
    </div>
  {:else if errorMsg}
    <div class="flex flex-col items-center gap-4 text-center p-4 bg-red-900/20 border border-red-900/50 rounded-xl max-w-md mx-auto">
      <p class="text-red-400 text-sm">{errorMsg}</p>
      <button onclick={loadGallery} class="inline-flex items-center gap-2 px-4 py-2 bg-white/5 hover:bg-white/10 border border-white/10 rounded-lg text-xs uppercase tracking-wider text-gray-200 transition-colors cursor-pointer">
        <RefreshCw size={14} /> Retry
      </button>
    </div>
  {:else if images.length === 0}
    <div class="text-center text-gray-400 text-sm py-16">No images in the gallery yet.</div>
  {:else}
    <div class="w-full columns-2 sm:columns-3 lg:columns-4 xl:columns-5 gap-3 lg:gap-4 pb-32 lg:pb-40">
      {#each images as src, index}
        <button
          type="button"
          onclick={() => openAt(index)}
          class="group relative mb-3 lg:mb-4 block w-full break-inside-avoid overflow-hidden rounded-xl border border-white/10 bg-black/30 hover:border-[var(--color-tertiary)]/50 transition-all duration-300 hover:shadow-[0_0_25px_rgba(0,255,255,0.15)] focus:outline-none focus:ring-2 focus:ring-[var(--color-tertiary)]/40 cursor-pointer"
          aria-label={`Open image ${index + 1} of ${images.length}`}
        >
          <img
            src={src}
            alt={`Stellarium gallery image ${index + 1}`}
            loading="lazy"
            decoding="async"
            class="w-full h-auto block transition-transform duration-500 group-hover:scale-[1.04]"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none flex items-end justify-between p-2.5">
            <span class="text-[10px] text-white/90 font-mono tracking-wider">{String(index + 1).padStart(2, '0')}</span>
            <ZoomIn size={16} class="text-[var(--color-tertiary)]" />
          </div>
        </button>
      {/each}
    </div>
  {/if}
</div>

{#if activeIndex !== null}
  <div
    transition:fade={{ duration: 180 }}
    class="fixed inset-0 z-[200] bg-black/95 backdrop-blur-md flex flex-col select-none"
    role="dialog"
    aria-modal="true"
    aria-label="Gallery image viewer"
    onclick={close}
  >
    <div class="flex items-center justify-between px-4 py-3 lg:px-6 lg:py-4 shrink-0 safe-top">
      <span class="text-xs lg:text-sm font-mono tracking-[0.2em] text-gray-300">
        {String(activeIndex + 1).padStart(2, '0')} / {String(images.length).padStart(2, '0')}
      </span>
      <button
        type="button"
        onclick={(e) => { e.stopPropagation(); close(); }}
        aria-label="Close gallery"
        class="p-2 rounded-full bg-white/10 hover:bg-white/20 text-white transition-colors cursor-pointer active:scale-95"
      >
        <X size={22} />
      </button>
    </div>

    <div
      class="relative flex-1 min-h-0 flex items-center justify-center px-3 sm:px-16 lg:px-24 pb-6"
      ontouchstart={onTouchStart}
      ontouchend={onTouchEnd}
    >
      <button
        type="button"
        onclick={(e) => { e.stopPropagation(); showPrev(); }}
        aria-label="Previous image"
        class="absolute left-2 sm:left-5 lg:left-8 z-10 p-2 sm:p-3 rounded-full bg-black/60 hover:bg-[var(--color-tertiary)]/20 border border-white/15 hover:border-[var(--color-tertiary)]/50 text-white hover:text-[var(--color-tertiary)] transition-all cursor-pointer active:scale-95"
      >
        <ChevronLeft size={24} class="sm:w-7 sm:h-7" />
      </button>

      {#key activeIndex}
        <img
          in:fade={{ duration: 160 }}
          src={images[activeIndex]}
          alt={`Stellarium gallery image ${activeIndex + 1}`}
          class="max-w-full max-h-full w-auto h-auto object-contain rounded-lg shadow-2xl"
          draggable="false"
          onclick={(e) => e.stopPropagation()}
        />
      {/key}

      <button
        type="button"
        onclick={(e) => { e.stopPropagation(); showNext(); }}
        aria-label="Next image"
        class="absolute right-2 sm:right-5 lg:right-8 z-10 p-2 sm:p-3 rounded-full bg-black/60 hover:bg-[var(--color-tertiary)]/20 border border-white/15 hover:border-[var(--color-tertiary)]/50 text-white hover:text-[var(--color-tertiary)] transition-all cursor-pointer active:scale-95"
      >
        <ChevronRight size={24} class="sm:w-7 sm:h-7" />
      </button>
    </div>

    <div class="shrink-0 flex items-center justify-center gap-2 pb-4 lg:pb-6 safe-bottom">
      {#each images as _, i}
        <button
          type="button"
          onclick={(e) => { e.stopPropagation(); openAt(i); }}
          aria-label={`Go to image ${i + 1}`}
          class="h-1.5 rounded-full transition-all cursor-pointer {i === activeIndex ? 'w-6 bg-[var(--color-tertiary)]' : 'w-1.5 bg-white/30 hover:bg-white/60'}"
        ></button>
      {/each}
    </div>
  </div>
{/if}
