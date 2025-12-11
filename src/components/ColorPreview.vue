<script setup lang="ts">
import type { RGB } from '../lib/colorUtils';
import { CopyIcon, PinIcon, PinOffIcon } from 'lucide-vue-next';
import { ref } from 'vue';
import PreviewButton from './PreviewButton.vue';

defineProps<{ color: RGB; isPinned: boolean }>();
const emit = defineEmits<{ (event: 'click'): void }>();

const displayFormat = ref<'RGB' | 'HEX'>('RGB');

function convertToHEX(color: RGB) {
  const toHex = (number: number) => number.toString(16).padStart(2, '0');
  return `#${toHex(color[0])}${toHex(color[1])}${toHex(color[2])}`;
}

function changeDisplayFormat() {
  displayFormat.value = displayFormat.value === 'RGB' ? 'HEX' : 'RGB';
}

function copyToClipboard(color: RGB) {
  const textToCopy =
    displayFormat.value === 'RGB' ? `rgb(${color[0]}, ${color[1]}, ${color[2]})` : convertToHEX(color);
  navigator.clipboard.writeText(textToCopy);

  // eslint-disable-next-line no-alert
  alert(`Скопировано в буфер: ${textToCopy}`);
}

function textLabel(color: RGB) {
  return displayFormat.value === 'RGB'
    ? `rgb(${color[0]}, ${color[1]}, ${color[2]})`
    : convertToHEX(color);
}
</script>

<template>
  <div
    class="relative flex h-72 items-end justify-center p-2"
    :style="{ backgroundColor: `rgb(${color[0]}, ${color[1]}, ${color[2]})` }"
  >
    <PreviewButton class="absolute top-2 left-2" @click.stop="copyToClipboard(color)">
      <CopyIcon color="white" :size="16" aria-hidden="true" />
    </PreviewButton>
    <PreviewButton class="absolute top-2 right-2" @click.stop="emit('click')">
      <PinIcon v-if="!isPinned" color="white" :size="16" aria-hidden="true" />
      <PinOffIcon v-else color="white" :size="16" aria-hidden="true" />
    </PreviewButton>
    <span
      title="Нажмите, чтобы изменить формат отображения."
      class="text-sm bg-white/80 px-1.5 py-0.5 rounded-md cursor-pointer active:scale-105 transition-all"
      @click="changeDisplayFormat"
    >
      {{ textLabel(color) }}
    </span>
  </div>
</template>
