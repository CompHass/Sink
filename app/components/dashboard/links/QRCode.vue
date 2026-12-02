<script setup lang="ts">
import { Download } from '@lucide/vue'
import QRCodeStyling from 'qr-code-styling'

const props = withDefaults(defineProps<{
  data: string
  image?: string
}>(), {
  image: '',
})
const color = ref('#000000')
const embeddedImage = shallowRef('')
const options = computed(() => ({
  width: 256,
  height: 256,
  data: props.data,
  type: 'svg' as const,
  margin: 10,
  qrOptions: { typeNumber: 0 as const, mode: 'Byte' as const, errorCorrectionLevel: 'Q' as const },
  imageOptions: { hideBackgroundDots: true, imageSize: 0.4, margin: 2, saveAsBlob: false },
  dotsOptions: { type: 'dots' as const, color: color.value },
  backgroundOptions: { color: '#ffffff' },
  image: embeddedImage.value,
  cornersSquareOptions: { type: 'extra-rounded' as const, color: color.value },
  cornersDotOptions: { type: 'dot' as const, color: color.value },
}))

const qrCode = new QRCodeStyling(options.value)
const qrCodeEl = useTemplateRef<HTMLElement>('qrCodeEl')

watch(options, (value) => {
  qrCode.update(value)
})

watch(() => props.image, async (source, _, onCleanup) => {
  embeddedImage.value = ''
  if (!source)
    return

  let active = true
  onCleanup(() => {
    active = false
  })

  // Keep the plain QR usable while the optional logo loads.
  const logo = new Image()
  logo.crossOrigin = 'anonymous'
  logo.src = source
  try {
    await logo.decode()
    if (!active)
      return

    const canvas = document.createElement('canvas')
    canvas.width = logo.naturalWidth
    canvas.height = logo.naturalHeight
    const context = canvas.getContext('2d')
    if (context) {
      context.drawImage(logo, 0, 0)
      embeddedImage.value = canvas.toDataURL('image/png')
    }
  }
  catch {
    // A failed logo must leave the preview and export usable.
  }
}, { immediate: true })

async function downloadQRCode() {
  const slug = props.data.split('/').pop()
  // Export a snapshot so that logo or color updates cannot interrupt the download.
  await new QRCodeStyling(options.value).download({
    extension: 'png',
    name: `qr_${slug}`,
  })
}

onMounted(() => {
  if (qrCodeEl.value) {
    qrCode.append(qrCodeEl.value)
  }
})
</script>

<template>
  <div class="flex flex-col items-center gap-4">
    <div
      ref="qrCodeEl"
      :data-text="data"
      role="img"
      :aria-label="$t('links.qr.text_alternative', { url: data })"
      class="rounded-lg border border-border bg-white p-1 shadow-sm"
    />
    <div class="flex items-center gap-4">
      <div class="relative flex items-center">
        <label
          class="
            relative size-11 cursor-pointer overflow-hidden rounded-full border
            border-input ring-offset-background
            focus-within:ring-3 focus-within:ring-ring/50
            lg:size-9
          "
          :style="{ backgroundColor: color }"
          :title="$t('links.change_qr_color')"
        >
          <input
            v-model="color"
            type="color"
            class="absolute inset-0 size-full cursor-pointer opacity-0"
            :aria-label="$t('links.change_qr_color')"
            :title="$t('links.change_qr_color')"
          >
        </label>
      </div>
      <Button
        variant="outline"
        size="sm"
        class="
          min-h-11
          lg:min-h-8
        "
        @click="downloadQRCode"
      >
        <Download aria-hidden="true" class="mr-2 size-4" />
        {{ $t('links.download_qr_code') }}
      </Button>
    </div>
  </div>
</template>
