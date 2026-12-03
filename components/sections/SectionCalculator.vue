<script setup lang="ts">
  import { onMounted, onUnmounted, ref } from "vue"

  const FALLBACK_HEIGHT_PX = 600
  const HEIGHT_PADDING_PX = 16
  const HEIGHT_MESSAGE_TYPE = "zt-calculator-height"

  const props = withDefaults(
    defineProps<{
      title: string
      embedSrc?: string
      embedTitle?: string
      dividers?: boolean
    }>(),
    {
      embedSrc:
        "https://app.orbitype.com/apps/public/8d0844df-fdf7-452d-8336-ecfd15e40498",
      embedTitle: "Buchhaltungskosten-Rechner Zofingen Treuhand AG",
      dividers: true,
    },
  )

  const iframeRef = ref<HTMLIFrameElement | null>(null)
  const iframeHeightPx = ref(FALLBACK_HEIGHT_PX)
  let loggedOrigin = false

  function isOrbitypeOrigin(origin: string): boolean {
    try {
      const host = new URL(origin).hostname
      return host === "app.orbitype.com" || host.endsWith(".orbitype.com")
    } catch {
      return false
    }
  }

  function onMessage(event: MessageEvent) {
    if (event.data?.type !== HEIGHT_MESSAGE_TYPE) return

    // First matching message: log origin so we can tighten the allowlist if needed.
    if (!loggedOrigin) {
      loggedOrigin = true
      console.info("[zt-calculator] postMessage origin:", event.origin)
    }

    if (!isOrbitypeOrigin(event.origin)) return

    const height = Number(event.data.height)
    if (!Number.isFinite(height) || height <= 0) return

    iframeHeightPx.value = Math.round(height) + HEIGHT_PADDING_PX
  }

  onMounted(() => {
    window.addEventListener("message", onMessage)
  })

  onUnmounted(() => {
    window.removeEventListener("message", onMessage)
  })
</script>

<template>
  <section
    id="buchhaltungskosten-rechner"
    class="w-full scroll-mt-28 px-6 py-16 lg:px-[100px]"
  >
    <div class="mx-auto flex max-w-[1064px] flex-col items-center gap-16">
      <span v-if="dividers" class="h-px w-full bg-brand-blue/70" />
      <div class="flex w-full flex-col items-center gap-8">
        <h2
          class="whitespace-pre-line text-center font-serif text-[42px] font-bold leading-[58px] text-brand-blue"
        >
          {{ title }}
        </h2>
        <div class="w-full rounded-[10px]">
          <iframe
            ref="iframeRef"
            :src="props.embedSrc"
            :title="props.embedTitle"
            width="100%"
            :height="iframeHeightPx"
            class="calculator-embed block w-full border-0 outline-none"
            :style="{
              border: 0,
              outline: 'none',
              width: '100%',
              height: `${iframeHeightPx}px`,
              minHeight: `${iframeHeightPx}px`,
              display: 'block',
            }"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            sandbox="allow-scripts allow-modals allow-forms allow-same-origin allow-popups allow-popups-to-escape-sandbox allow-downloads allow-pointer-lock allow-presentation"
            allow="*"
            allowfullscreen
          />
        </div>
      </div>
      <span v-if="dividers" class="h-px w-full bg-brand-blue/70" />
    </div>
  </section>
</template>

<style scoped>
  /*
   * Fallback until Orbitype postMessage ({ type: 'zt-calculator-height', height })
   * arrives. frame-sizing alone is not enough: the public Orbitype shell does not
   * expose responsive-embedded-sizing on the top-level document.
   * See https://developer.chrome.com/blog/responsive-iframes
   */
  .calculator-embed {
    height: 600px;
    min-height: 600px;
  }

  @supports (frame-sizing: content-height) {
    .calculator-embed {
      frame-sizing: content-height;
    }
  }
</style>
