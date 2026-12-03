<script setup lang="ts">
  import { onMounted, onUnmounted, ref } from "vue"

  const FALLBACK_HEIGHT_PX = 600
  /** Small buffer for Orbitype chrome; keep low so we don't invent empty space. */
  const HEIGHT_PADDING_PX = 8
  /** Safety ceiling only — never a target height. */
  const MAX_HEIGHT_PX = 1200
  const MIN_DELTA_PX = 8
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
  let lastContentHeight = 0
  let loggedOrigin = false
  let applyTimer: ReturnType<typeof setTimeout> | null = null

  function isOrbitypeOrigin(origin: string): boolean {
    try {
      const host = new URL(origin).hostname
      return host === "app.orbitype.com" || host.endsWith(".orbitype.com")
    } catch {
      return false
    }
  }

  function applyHeight(reportedContentHeight: number) {
    const iframe = iframeRef.value
    const currentIframeHeight = iframe?.clientHeight || iframeHeightPx.value

    // Same content height already applied.
    if (Math.abs(reportedContentHeight - lastContentHeight) < MIN_DELTA_PX) return

    // Feedback: shell re-reports ~current iframe size after our resize.
    if (
      Math.abs(reportedContentHeight - currentIframeHeight) <=
      HEIGHT_PADDING_PX + 4
    ) {
      return
    }

    // Feedback: tiny growth (~padding) after we already sized from content.
    if (
      lastContentHeight > 0 &&
      reportedContentHeight > lastContentHeight &&
      reportedContentHeight - lastContentHeight <= HEIGHT_PADDING_PX + 4
    ) {
      return
    }

    // Use the reported content height — do not stretch toward the safety max.
    const next = Math.min(
      reportedContentHeight + HEIGHT_PADDING_PX,
      MAX_HEIGHT_PX,
    )

    if (Math.abs(next - iframeHeightPx.value) < MIN_DELTA_PX) return

    lastContentHeight = reportedContentHeight
    iframeHeightPx.value = next
  }

  function onMessage(event: MessageEvent) {
    if (event.data?.type !== HEIGHT_MESSAGE_TYPE) return

    if (!loggedOrigin) {
      loggedOrigin = true
      console.info("[zt-calculator] postMessage origin:", event.origin)
    }

    if (!isOrbitypeOrigin(event.origin)) return

    const height = Number(event.data.height)
    if (!Number.isFinite(height) || height <= 0) return

    if (applyTimer) clearTimeout(applyTimer)
    applyTimer = setTimeout(() => {
      applyHeight(Math.round(height))
      applyTimer = null
    }, 50)
  }

  onMounted(() => {
    window.addEventListener("message", onMessage)
  })

  onUnmounted(() => {
    window.removeEventListener("message", onMessage)
    if (applyTimer) clearTimeout(applyTimer)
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
        <div class="w-full overflow-hidden rounded-[10px]">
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
   * postMessage resize from Orbitype ({ type: 'zt-calculator-height', height }).
   * Do not use frame-sizing here — it fights the postMessage loop and can grow unboundedly.
   */
  .calculator-embed {
    height: 600px;
    max-height: 1200px;
  }
</style>
