<template>
  <div class="text-start w-full" :class="disabled ? '  pointer-events-none opacity-60' : ''">
    <label v-if="label" for="my-input" class="pl-1 text-2xs text-neutral-400/90 dark:text-white"
      ><span>{{ label }}</span></label
    >

    <div
      class="w-full sm:flex sm:space-x-3 bg-white border rounded-xl overflow-hidden dark:bg-slate-900 dark:border-gray-700 dark:shadow-gray-900/[.2] transition-all duration-150 ease-in-out"
      :class="{
        ' shadow-sm': isFocused,
      }"
      :style="{ borderColor: isFocused ? color : '' }"
    >
      <div class="border-gray-200 sm:flex flex-grow dark:border-gray-700">
        <textarea
          v-model="modelValue"
          class="w-full p-2 outline-none rounded-xl"
          :class="{ 'text-xs': dense, 'text-sm': !dense }"
          :style="{ height: `${height}px` }"
          @focus="isFocused = true"
          @blur="isFocused = false"
          :maxlength="maxLength ? maxLength : '2000'"
          :placeholder="placeholder"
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
    placeholder?: string;
    color?: string;
  }>(),
  {
    dense: false,
    disabled: false,
    height: 100,
    maxLength: "",
    color: "#f59e0b",
  },
);

const modelValue = defineModel<string>();
const isFocused = ref(false);
</script>
