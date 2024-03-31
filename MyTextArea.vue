<template>
  <div class="text-start w-full" :class="disabled ? '  pointer-events-none opacity-60' : ''">
    <label v-if="label" for="my-input" class="pl-1 text-2xs text-neutral-400/90 dark:text-white"
      ><span>{{ label }}</span></label
    >

    <div
      class="w-full sm:flex sm:space-x-3 bg-white border rounded-xl overflow-hidden dark:bg-slate-900 dark:border-gray-700 dark:shadow-gray-900/[.2] transition-all duration-150 ease-in-out"
      :class="{
        'border-amber-500': isFocused,
      }"
    >
      <div class="border-gray-200 sm:flex flex-grow dark:border-gray-700">
        <textarea
          v-model="modelValue"
          class="w-full p-2 text-xs outline-none rounded-xl"
          :style="{ height: `${height}px` }"
          @focus="isFocused = true"
          @blur="isFocused = false"
          :maxlength="maxLength ? maxLength : '2000'"
        >
        </textarea>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

withDefaults(
  defineProps<{
    dense?: boolean;
    disabled?: boolean;
    label?: string;
    height?: string | number;
    maxLength?: string;
  }>(),
  {
    dense: false,
    disabled: false,
    height: 100,
    maxLength: "",
  },
);

const modelValue = defineModel<string>();
const isFocused = ref(false);
</script>
