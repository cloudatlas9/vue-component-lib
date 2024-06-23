<template>
  <div class="" :class="{ 'pointer-events-none opacity-50': disabled }">
    <label v-if="label" for="range-slider" class="flex h-[20px] pl-1 text-2xs text-neutral-400/90 dark:text-white">{{
      label
    }}</label>
    <div class="flex items-center">
      <input
        id="range-slider"
        type="range"
        :min="min"
        :max="max"
        v-model="inputValue"
        :step="step"
        class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer dark:bg-gray-700"
      />

      <div class="ml-1 text-sm text-neutral-500">
        {{ inputValue }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";

withDefaults(
  defineProps<{
    label?: string;
    min: string | number;
    max: string | number;
    step?: string | number;
    disabled?: boolean;
  }>(),
  {
    step: 0,
  },
);

const modelValue = defineModel<number>({ required: true });

const inputValue = computed({
  get: () => modelValue.value,
  set: (val: string | number) => {
    modelValue.value = Number(val);
  },
});
</script>
