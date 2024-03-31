<template>
  <div class="group">
    <div class="">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        data-slot="icon"
        class="text-neutral-400"
        :class="sizeClass"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z"
        />
      </svg>
    </div>
    <div class="relative">
      <div
        class="absolute top-2 left-0 w-48 z-50 rounded-lg px-3 py-2 shadow-my-lg bg-white/80 text-xs text-neutral-600 border border-neutral-250/70 backdrop-blur-sm hidden opacity-0 group-hover:block group-hover:opacity-100 transition-all duration-200"
      >
        {{ explanationText }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";

const props = withDefaults(
  defineProps<{
    explanationText: string;
    size: number | string;
  }>(),
  {
    size: 6,
  },
);

const sizeClass = computed(() => {
  return `w-${props.size} h-${props.size}`;
});
</script>
