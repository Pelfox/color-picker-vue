<script setup lang="ts">
import type { RGB } from './lib/colorUtils';
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import Button from './components/Button.vue';
import ColorPreview from './components/ColorPreview.vue';
import { getContrast, getTextColor, hexToRGB, hslToRgb, rgbToHsl } from './lib/colorUtils';

const STORAGE_KEY = 'color-picker-saved-palettes';
interface PaletteEntry {
  id: string;
  name: string;
  colors: RGB[];
  favorite: boolean;
  updatedAt: number;
}

function generateRandomPalette(length: number = 5) {
  function getRandomRGBColor() {
    const r = Math.floor(Math.random() * 256);
    const g = Math.floor(Math.random() * 256);
    const b = Math.floor(Math.random() * 256);
    return [r, g, b] as RGB;
  }

  return Array.from({ length }, () => getRandomRGBColor());
}

const paletteSize = ref(5);
const paletteType = ref<'random' | 'monochrome' | 'triad' | 'complementary'>('random');
const vibe = ref<'none' | 'chill' | 'energetic' | 'professional'>('none');
const baseColorInput = ref('');
const collectionName = ref('');
const searchQuery = ref('');
const showFavoritesOnly = ref(false);

const activePalette = ref<RGB[]>([]);
const pinnedColors = ref<{ position: number; color: RGB }[]>([]);
const savedPalettes = ref<PaletteEntry[]>([]);

const hasSavedPalettes = computed(() => savedPalettes.value.length > 0);
const currentPaletteHex = computed<string[]>(() =>
  activePalette.value.map((color) => colorToHEX(color)),
);
const mockColors = computed<RGB[]>(() =>
  Array.from({ length: 5 }, (_, index) => getColorAt(index)),
);
const accentColors = computed<RGB[]>(() => {
  if (!activePalette.value.length) return [];
  const base = activePalette.value[0]!;
  return [...activePalette.value]
    .map((color, index) => ({ color, index }))
    .sort((a, b) => getContrast(base, b.color) - getContrast(base, a.color))
    .filter((entry, idx) => !(entry.index === 0 && idx === 0))
    .slice(0, 2)
    .map((entry) => entry.color);
});
const contrastInfo = computed<{
  ratio: number;
  level: 'AAA' | 'AA' | 'Недостаточно' | 'Нет данных';
  textColor: string;
}>(() => {
  if (!activePalette.value.length) {
    return { ratio: 0, level: 'Нет данных', textColor: '#000' };
  }
  const bg = activePalette.value[0]!;
  const textColor = getTextColor(bg) === '#FFF' ? ([255, 255, 255] as RGB) : ([0, 0, 0] as RGB);
  const ratio = getContrast(bg, textColor);
  const level = ratio >= 7 ? 'AAA' : ratio >= 4.5 ? 'AA' : 'Недостаточно';
  return { ratio: Number(ratio.toFixed(2)), level, textColor: getTextColor(bg) };
});
const colorCirclePoints = computed<{ color: RGB; angle: number }[]>(() =>
  activePalette.value.map((color, index) => {
    const angle = (index / activePalette.value.length) * 360;
    return { color, angle };
  }),
);
const filteredPalettes = computed(() => {
  const query = searchQuery.value.trim().toLowerCase();
  return savedPalettes.value
    .filter((entry) => (showFavoritesOnly.value ? entry.favorite : true))
    .filter((entry) => (query ? entry.name.toLowerCase().includes(query) : true))
    .sort((a, b) => Number(b.favorite) - Number(a.favorite) || b.updatedAt - a.updatedAt);
});

function newPalette() {
  const fresh = generatePalette(activePalette.value.length || paletteSize.value);
  activePalette.value = applyPins(fresh);
}

function parseBaseColor(): RGB | null {
  if (!baseColorInput.value) return null;
  return hexToRGB(baseColorInput.value);
}

function clamp(value: number, min: number, max: number) {
  return Math.min(Math.max(value, min), max);
}

function applyVibe([h, s, l]: [number, number, number]): [number, number, number] {
  if (vibe.value === 'chill') {
    return [h, clamp(s * 0.7, 5, 90), clamp(l + 8, 0, 100)];
  }
  if (vibe.value === 'energetic') {
    return [h, clamp(s * 1.15, 5, 100), clamp(l + 2, 0, 100)];
  }
  if (vibe.value === 'professional') {
    return [h, clamp(s * 0.6, 5, 70), clamp(l, 20, 70)];
  }
  return [h, s, l];
}

function getBaseColor(): RGB {
  const parsed = parseBaseColor();
  if (parsed) return parsed;
  return generateRandomPalette(1)[0] as RGB;
}

function generatePalette(length: number) {
  const base = getBaseColor();
  const [baseH, baseS, baseL] = rgbToHsl(...base);
  let palette: RGB[] = [];

  if (paletteType.value === 'monochrome') {
    palette = Array.from({ length }, (_, i) => {
      const step = (i - (length - 1) / 2) * 10;
      const hsl: [number, number, number] = [
        baseH,
        clamp(baseS + step * 0.3, 5, 95),
        clamp(baseL + step, 5, 95),
      ];
      const adjusted = applyVibe(hsl);
      return hslToRgb(...adjusted);
    });
  } else if (paletteType.value === 'triad') {
    const hues = [baseH, (baseH + 120) % 360, (baseH + 240) % 360];
    palette = Array.from({ length }, (_, i) => {
      const h = hues[i % hues.length] ?? baseH;
      const l = clamp(baseL + (i % 2 === 0 ? 8 : -6), 10, 90);
      const hsl: [number, number, number] = [h, clamp(baseS * 0.9, 20, 95), l];
      const adjusted = applyVibe(hsl);
      return hslToRgb(...adjusted);
    });
  } else if (paletteType.value === 'complementary') {
    const hues = [baseH, (baseH + 180) % 360];
    palette = Array.from({ length }, (_, i) => {
      const h = hues[i % hues.length] ?? baseH;
      const l = clamp(baseL + (i % 2 === 0 ? 6 : -4), 10, 90);
      const hsl: [number, number, number] = [h, clamp(baseS * 1.05, 15, 95), l];
      const adjusted = applyVibe(hsl);
      return hslToRgb(...adjusted);
    });
  } else {
    palette = generateRandomPalette(length);
  }

  return palette.map((color) => [...color] as RGB);
}

function pinColor(position: number, color: RGB) {
  const index = pinnedColors.value.findIndex((c) => c.position === position);

  if (index !== -1) {
    pinnedColors.value.splice(index, 1);
  } else {
    pinnedColors.value.push({ position, color });
  }
}

function colorToHEX(color: RGB) {
  const toHex = (number: number) => number.toString(16).padStart(2, '0');
  return `#${toHex(color[0])}${toHex(color[1])}${toHex(color[2])}`;
}

function generateId() {
  return `pal-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 7)}`;
}

function savePalette() {
  const snapshot = activePalette.value.map((color) => [...color] as RGB);
  const name = collectionName.value.trim() || `Коллекция ${savedPalettes.value.length + 1}`;
  const entry: PaletteEntry = {
    id: generateId(),
    name,
    colors: snapshot,
    favorite: false,
    updatedAt: Date.now(),
  };
  savedPalettes.value = [...savedPalettes.value, entry];
  collectionName.value = '';
}

function removeSavedPalette(id: string) {
  savedPalettes.value = savedPalettes.value.filter((entry) => entry.id !== id);
}

function applySavedPalette(colors: RGB[]) {
  paletteSize.value = colors.length;
  activePalette.value = applyPins(colors.map((color) => [...color] as RGB));
}

function renamePalette(entry: PaletteEntry) {
  // eslint-disable-next-line no-alert
  const next = window.prompt('Новое название коллекции:', entry.name);
  if (!next) return;
  savedPalettes.value = savedPalettes.value.map((item) =>
    item.id === entry.id ? { ...item, name: next.trim(), updatedAt: Date.now() } : item,
  );
}

function replacePaletteColors(entry: PaletteEntry) {
  const snapshot = activePalette.value.map((color) => [...color] as RGB);
  savedPalettes.value = savedPalettes.value.map((item) =>
    item.id === entry.id ? { ...item, colors: snapshot, updatedAt: Date.now() } : item,
  );
}

function toggleFavorite(entry: PaletteEntry) {
  savedPalettes.value = savedPalettes.value.map((item) =>
    item.id === entry.id ? { ...item, favorite: !item.favorite, updatedAt: Date.now() } : item,
  );
}

function copyShareLink(entry: PaletteEntry) {
  const payload = encodeURIComponent(JSON.stringify(entry.colors));
  const url = `${window.location.origin}${window.location.pathname}#palette=${payload}`;
  navigator.clipboard.writeText(url);
  // eslint-disable-next-line no-alert
  alert('Ссылка на палитру скопирована');
}

function copyCurrentShare() {
  const payload = encodeURIComponent(JSON.stringify(activePalette.value));
  const url = `${window.location.origin}${window.location.pathname}#palette=${payload}`;
  navigator.clipboard.writeText(url);
  // eslint-disable-next-line no-alert
  alert('Ссылка на текущую палитру скопирована');
}

function copyText(text: string) {
  navigator.clipboard.writeText(text);
  // eslint-disable-next-line no-alert
  alert('Содержимое скопировано в буфер обмена');
}

function applySharedPaletteFromHash() {
  const hash = window.location.hash;
  const match = hash.match(/palette=([^&]+)/);
  const encoded = match?.[1];
  if (!encoded) return;
  try {
    const decoded = decodeURIComponent(encoded);
    const parsed = JSON.parse(decoded) as unknown;
    if (Array.isArray(parsed) && parsed.every((item) => Array.isArray(item))) {
      const colors = (parsed as RGB[]).map((c) => c as RGB);
      applySavedPalette(colors);
    }
  } catch (error) {
    console.error('Failed to apply shared palette', error);
  }
}

function paletteToCssVars(palette: RGB[]) {
  return palette.map((color, index) => `  --color-${index + 1}: ${colorToHEX(color)};`).join('\n');
}

function paletteToScss(palette: RGB[]) {
  return palette.map((color, index) => `$color-${index + 1}: ${colorToHEX(color)};`).join('\n');
}

function paletteToTailwind(palette: RGB[]) {
  const entries = palette
    .map((color, index) => `      "${index + 1}": "${colorToHEX(color)}",`)
    .join('\n');
  return `export default {
  theme: {
    extend: {
      colors: {
${entries}
      },
    },
  },
};`;
}

function getColorAt(index: number): RGB {
  const palette = activePalette.value;
  if (palette.length === 0) return [0, 0, 0];
  return palette[index % palette.length] ?? ([0, 0, 0] as RGB);
}

function applyPins(palette: RGB[]) {
  const filteredPins = pinnedColors.value.filter((pin) => pin.position < palette.length);
  pinnedColors.value = filteredPins;

  const next = palette.map((color) => [...color] as RGB);
  filteredPins.forEach(({ position, color }) => {
    next[position] = [...color] as RGB;
  });

  return next;
}

// initialize palette
activePalette.value = applyPins(generatePalette(paletteSize.value));

watch(paletteSize, (size) => {
  const fresh = generatePalette(size);
  activePalette.value = applyPins(fresh);
});

watch([paletteType, vibe], () => {
  activePalette.value = applyPins(generatePalette(paletteSize.value));
});

watch(baseColorInput, () => {
  activePalette.value = applyPins(generatePalette(paletteSize.value));
});

onMounted(() => {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw) as PaletteEntry[] | RGB[][];
      if (Array.isArray(parsed) && Array.isArray((parsed as RGB[][])[0])) {
        const migrated = (parsed as RGB[][]).map((colors, index) => ({
          id: generateId(),
          name: `Коллекция ${index + 1}`,
          colors,
          favorite: false,
          updatedAt: Date.now(),
        }));
        savedPalettes.value = migrated;
      } else if (Array.isArray(parsed)) {
        savedPalettes.value = parsed as PaletteEntry[];
      }
    }
  } catch (error) {
    console.error('Failed to read saved palettes', error);
  }

  applySharedPaletteFromHash();
  window.addEventListener('hashchange', applySharedPaletteFromHash);
});

watch(
  savedPalettes,
  (palettes) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(palettes));
  },
  { deep: true },
);

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', applySharedPaletteFromHash);
});
</script>

<template>
  <div class="min-h-screen bg-white text-black">
    <div class="max-w-6xl mx-auto px-4 py-10 space-y-8">
      <header class="space-y-2">
        <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">Палитры</p>
        <h1 class="text-3xl font-bold leading-tight">Генератор цветовых палитр</h1>
        <p class="max-w-2xl text-sm text-neutral-600">
          Соберите палитру от 2 до 7 цветов, закрепляйте удачные тона, сохраняйте и экспортируйте
          наборы в нужном формате.
        </p>
      </header>

      <section class="rounded-2xl border border-black/10 bg-white p-5 space-y-4">
        <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
          <label class="flex flex-col gap-2 text-sm font-medium text-neutral-800">
            Размер палитры
            <div class="flex items-center gap-3">
              <input
                v-model="paletteSize"
                type="range"
                min="2"
                max="7"
                class="w-full accent-black"
              />
              <span class="min-w-[32px] text-sm font-semibold text-right">{{ paletteSize }}</span>
            </div>
          </label>

          <label class="flex flex-col gap-2 text-sm font-medium text-neutral-800">
            Базовый цвет (опционально)
            <div class="flex flex-wrap items-center gap-3">
              <input
                v-model="baseColorInput"
                type="color"
                class="h-10 w-12 cursor-pointer rounded-md border border-black/10 bg-white"
              />
              <input
                v-model="baseColorInput"
                type="text"
                placeholder="#3366ff"
                class="flex-1 min-w-[140px] rounded-md border border-black/10 px-3 py-2 text-sm text-neutral-900 outline-none transition focus:border-black/30"
              />
            </div>
          </label>

          <label class="flex flex-col gap-2 text-sm font-medium text-neutral-800">
            Название для сохранения
            <input
              v-model="collectionName"
              type="text"
              placeholder="Например, «Летний бриз»"
              class="rounded-md border border-black/10 px-3 py-2 text-sm text-neutral-900 outline-none transition focus:border-black/30"
            />
          </label>

          <div class="flex flex-wrap gap-3 items-center">
            <Button @click="newPalette"> Сгенерировать </Button>
            <Button intent="ghost" @click="savePalette"> Сохранить </Button>
          </div>
        </div>

        <div class="grid gap-3 md:grid-cols-2 lg:grid-cols-3">
          <label class="flex flex-col gap-1 text-sm font-medium text-neutral-800">
            Тип палитры
            <select
              v-model="paletteType"
              class="rounded-md border border-black/10 bg-white px-3 py-2 text-sm text-neutral-900 outline-none transition focus:border-black/30 cursor-pointer"
            >
              <option value="random">Случайная</option>
              <option value="monochrome">Монохром</option>
              <option value="triad">Триада</option>
              <option value="complementary">Комплементарная</option>
            </select>
          </label>

          <label class="flex flex-col gap-1 text-sm font-medium text-neutral-800">
            Настроение
            <select
              v-model="vibe"
              class="rounded-md border border-black/10 bg-white px-3 py-2 text-sm text-neutral-900 outline-none transition focus:border-black/30 cursor-pointer"
            >
              <option value="none">Без акцента</option>
              <option value="chill">Спокойное</option>
              <option value="energetic">Энергичное</option>
              <option value="professional">Сдержанное</option>
            </select>
          </label>

          <div class="flex flex-wrap items-center gap-2 text-xs">
            <span class="rounded-full border border-black/10 px-3 py-1 font-semibold">
              Тип: {{ paletteType }}
            </span>
            <span class="rounded-full border border-black/10 px-3 py-1 font-semibold">
              Настроение: {{ vibe }}
            </span>
          </div>
        </div>
      </section>

      <section class="grid gap-6 lg:grid-cols-3">
        <div class="lg:col-span-2 space-y-4 rounded-2xl border border-black/10 bg-white p-5">
          <div class="flex items-start justify-between">
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">
                Текущая палитра
              </p>
              <h2 class="text-xl font-semibold">Цветовые блоки</h2>
            </div>
            <span class="rounded-full border border-black/10 px-3 py-1 text-xs font-semibold">
              {{ paletteSize }} цветов
            </span>
          </div>

          <div class="overflow-hidden rounded-xl border border-black/10">
            <div
              class="grid w-full"
              :style="{ gridTemplateColumns: `repeat(${paletteSize}, 1fr)` }"
            >
              <ColorPreview
                v-for="(color, i) in activePalette"
                :key="i"
                :color="color"
                :is-pinned="pinnedColors.some((p) => p.position === i)"
                @click="pinColor(i, color)"
              />
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-2 text-xs">
            <span class="font-semibold uppercase tracking-wide text-neutral-700">Акценты:</span>
            <span
              v-for="(accent, index) in accentColors"
              :key="`accent-${index}`"
              class="rounded-full border border-black/10 px-3 py-1 font-semibold"
            >
              {{ colorToHEX(accent) }}
            </span>
            <span v-if="!accentColors.length" class="text-neutral-500">
              Сгенерируйте палитру, чтобы увидеть акценты.
            </span>
          </div>
        </div>

        <div class="space-y-4">
          <div class="rounded-2xl border border-black/10 bg-white p-4 space-y-2">
            <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">
              Контраст
            </p>
            <div class="flex items-center justify-between">
              <div>
                <div class="text-sm font-semibold">WCAG: {{ contrastInfo.ratio }}</div>
                <p class="text-xs text-neutral-600">Уровень: {{ contrastInfo.level }}</p>
              </div>
              <div
                class="flex h-10 items-center justify-center rounded-md px-3 text-xs font-semibold border border-black/10"
                :style="{
                  backgroundColor: `rgb(${activePalette[0]?.[0] ?? 0}, ${activePalette[0]?.[1] ?? 0}, ${activePalette[0]?.[2] ?? 0})`,
                  color: contrastInfo.textColor,
                }"
              >
                Текст
              </div>
            </div>
          </div>

          <div class="rounded-2xl border border-black/10 bg-white p-4 space-y-3">
            <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">
              Цветовой круг
            </p>
            <div class="relative mx-auto h-36 w-36">
              <div class="absolute inset-0 rounded-full border border-black/10" />
              <span
                v-for="(point, index) in colorCirclePoints"
                :key="index"
                class="absolute h-4 w-4 rounded-full border border-white"
                :style="{
                  backgroundColor: `rgb(${point.color[0]}, ${point.color[1]}, ${point.color[2]})`,
                  transform: `translate(-50%, -50%) rotate(${point.angle}deg) translate(0, -48%) rotate(${-point.angle}deg)`,
                  top: '50%',
                  left: '50%',
                }"
                :title="colorToHEX(point.color)"
              />
            </div>
          </div>

          <div class="rounded-2xl border border-black/10 bg-white p-4 space-y-3">
            <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">
              Экспорт и обмен
            </p>
            <div class="flex flex-wrap gap-2">
              <button
                class="rounded-lg border border-black/10 bg-black px-3 py-1.5 text-xs font-semibold text-white transition active:scale-95 cursor-pointer"
                @click="copyText(`:root\n${paletteToCssVars(activePalette)}`)"
              >
                CSS-переменные
              </button>
              <button
                class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                @click="copyText(paletteToScss(activePalette))"
              >
                SCSS
              </button>
              <button
                class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                @click="copyText(paletteToTailwind(activePalette))"
              >
                Tailwind
              </button>
              <button
                class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                @click="copyCurrentShare"
              >
                Поделиться
              </button>
            </div>
          </div>
        </div>
      </section>

      <section class="rounded-2xl border border-black/10 bg-white p-5 space-y-4">
        <div class="flex items-start justify-between">
          <div>
            <p class="text-xs font-semibold uppercase tracking-[0.18em] text-neutral-500">
              Пример интерфейса
            </p>
            <h2 class="text-xl font-semibold">Мокап использования палитры</h2>
          </div>
          <span class="rounded-full border border-black/10 px-3 py-1 text-xs font-semibold">
            {{ paletteSize }} цветов
          </span>
        </div>

        <div class="space-y-3">
          <div class="rounded-xl border border-black/10 p-4 space-y-3">
            <div
              class="flex items-center justify-between rounded-md px-3 py-2 text-sm font-semibold text-white"
              :style="{
                backgroundColor: `rgb(${mockColors[0]?.[0] ?? 0}, ${mockColors[0]?.[1] ?? 0}, ${mockColors[0]?.[2] ?? 0})`,
              }"
            >
              <span>Навигация</span>
              <span class="rounded-full bg-white/30 px-2 py-0.5 text-[11px]">
                {{ colorToHEX(mockColors[0] ?? ([0, 0, 0] as RGB)) }}
              </span>
            </div>

            <div class="grid gap-3 md:grid-cols-[120px,1fr]">
              <div
                class="rounded-md px-3 py-3 text-xs font-medium text-neutral-900"
                :style="{
                  backgroundColor: `rgb(${mockColors[1]?.[0] ?? 0}, ${mockColors[1]?.[1] ?? 0}, ${mockColors[1]?.[2] ?? 0})`,
                }"
              >
                Боковое меню
              </div>
              <div
                class="rounded-md border border-black/10 px-3 py-3 text-sm"
                :style="{
                  backgroundColor: `rgb(${mockColors[2]?.[0] ?? 0}, ${mockColors[2]?.[1] ?? 0}, ${mockColors[2]?.[2] ?? 0})`,
                  color: 'rgba(0,0,0,0.75)',
                }"
              >
                <div class="flex items-center justify-between text-sm font-semibold">
                  <span>Карточка</span>
                  <span class="text-[11px] uppercase tracking-wide text-neutral-700">UI</span>
                </div>
                <p class="mt-2 text-xs text-neutral-800">
                  Простая визуализация того, как палитра выглядит в интерфейсе.
                </p>
                <div class="mt-3 flex gap-2">
                  <span
                    class="rounded-full px-3 py-1 text-[11px] font-semibold text-white"
                    :style="{
                      backgroundColor: `rgb(${mockColors[3]?.[0] ?? 0}, ${mockColors[3]?.[1] ?? 0}, ${mockColors[3]?.[2] ?? 0})`,
                    }"
                  >
                    Кнопка
                  </span>
                  <span
                    class="rounded-full px-3 py-1 text-[11px] font-semibold text-neutral-900"
                    :style="{
                      backgroundColor: `rgb(${mockColors[4]?.[0] ?? 0}, ${mockColors[4]?.[1] ?? 0}, ${mockColors[4]?.[2] ?? 0})`,
                    }"
                  >
                    Чип
                  </span>
                </div>
              </div>
            </div>
          </div>

          <div class="flex flex-wrap gap-2">
            <span
              v-for="(hex, index) in currentPaletteHex"
              :key="hex + index"
              class="rounded-md border border-black/10 bg-white px-3 py-1 text-xs font-semibold"
            >
              {{ hex }}
            </span>
          </div>
        </div>
      </section>

      <section class="space-y-4 rounded-2xl border border-black/10 bg-white p-5">
        <div class="flex flex-col gap-3 md:flex-row md:items-end md:justify-between">
          <div>
            <h2 class="text-2xl font-semibold">Сохраненные палитры</h2>
            <p class="text-sm text-neutral-600">Коллекции в вашем браузере (localStorage).</p>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <label
              class="flex items-center gap-2 rounded-md border border-black/10 px-3 py-2 text-sm"
            >
              Поиск:
              <input
                v-model="searchQuery"
                type="text"
                placeholder="Название"
                class="w-40 border-none bg-transparent text-sm text-neutral-900 outline-none"
              />
            </label>
            <label class="flex items-center gap-2 text-sm text-neutral-700">
              <input v-model="showFavoritesOnly" type="checkbox" class="h-4 w-4 accent-black" />
              Только избранные
            </label>
            <span class="rounded-full border border-black/10 px-3 py-1 text-xs font-semibold">
              {{ filteredPalettes.length }} шт.
            </span>
          </div>
        </div>

        <div v-if="hasSavedPalettes && filteredPalettes.length" class="grid gap-4 md:grid-cols-2">
          <article
            v-for="paletteEntry in filteredPalettes"
            :key="paletteEntry.id"
            class="group overflow-hidden rounded-2xl border border-black/10 bg-white"
          >
            <div class="flex h-24 border-b border-black/10">
              <div
                v-for="(color, colorIndex) in paletteEntry.colors"
                :key="colorIndex"
                class="flex-1"
                :style="{ backgroundColor: `rgb(${color[0]}, ${color[1]}, ${color[2]})` }"
              />
            </div>

            <div class="flex flex-col gap-3 px-4 py-3">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-2">
                  <span
                    class="rounded-full border border-black/10 px-2 py-1 text-[11px] font-semibold uppercase tracking-wide"
                  >
                    {{ paletteEntry.favorite ? 'Избранное' : 'Коллекция' }}
                  </span>
                  <h3 class="text-base font-semibold text-neutral-900">
                    {{ paletteEntry.name }}
                  </h3>
                </div>
                <span class="text-[11px] text-neutral-500">
                  {{ new Date(paletteEntry.updatedAt).toLocaleDateString() }}
                </span>
              </div>

              <div class="flex flex-wrap gap-2 text-xs font-mono text-neutral-800">
                <span
                  v-for="(color, colorIndex) in paletteEntry.colors"
                  :key="`hex-${colorIndex}`"
                  class="rounded-md border border-black/10 bg-white px-2 py-1"
                >
                  {{ colorToHEX(color) }}
                </span>
              </div>

              <div class="flex flex-wrap gap-2">
                <button
                  class="rounded-lg border border-black/10 bg-black px-3 py-1.5 text-xs font-semibold text-white transition active:scale-95 cursor-pointer"
                  @click="applySavedPalette(paletteEntry.colors)"
                >
                  Использовать
                </button>
                <button
                  class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                  @click="replacePaletteColors(paletteEntry)"
                >
                  Обновить палитрой
                </button>
                <button
                  class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                  @click="renamePalette(paletteEntry)"
                >
                  Переименовать
                </button>
                <button
                  class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                  @click="toggleFavorite(paletteEntry)"
                >
                  {{ paletteEntry.favorite ? 'Убрать из избранного' : 'В избранное' }}
                </button>
                <button
                  class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold transition active:scale-95 cursor-pointer"
                  @click="copyShareLink(paletteEntry)"
                >
                  Поделиться
                </button>
                <button
                  class="rounded-lg border border-black/10 bg-white px-3 py-1.5 text-xs font-semibold text-red-600 transition active:scale-95 cursor-pointer"
                  @click="removeSavedPalette(paletteEntry.id)"
                >
                  Удалить
                </button>
              </div>
            </div>
          </article>
        </div>

        <div
          v-else-if="hasSavedPalettes && !filteredPalettes.length"
          class="rounded-2xl border border-dashed border-black/10 bg-white px-6 py-8 text-center"
        >
          <p class="text-neutral-800 font-medium">Нет совпадений по фильтрам.</p>
          <p class="text-sm text-neutral-600 mt-1">Снимите поиск или фильтр «Избранное».</p>
        </div>

        <div
          v-else
          class="rounded-2xl border border-dashed border-black/10 bg-white px-6 py-8 text-center"
        >
          <p class="text-neutral-800 font-medium">Сохраните первую палитру — она появится здесь.</p>
          <p class="text-sm text-neutral-600 mt-1">
            Нажмите «Сохранить», чтобы закрепить понравившиеся сочетания.
          </p>
        </div>
      </section>
    </div>
  </div>
</template>
