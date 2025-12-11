<template>
  <button
    type="button"
    class="px-4 py-2 rounded-lg font-semibold transition-all active:scale-[0.98] cursor-pointer border border-black/10"
    :class="[
      intent === 'ghost'
        ? 'bg-white text-neutral-900 hover:bg-neutral-100'
        : 'bg-black text-white hover:bg-neutral-800',
    ]"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    intent?: 'solid' | 'ghost';
  }>(),
  { intent: 'solid' },
);
</script>
