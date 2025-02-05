<template>
  <div
    class="flex flex-col flex-grow w-full h-full text-start"
    :class="disabled ? '  pointer-events-none opacity-60' : ''"
  >
    <label v-if="label" for="my-input" class="pl-1 text-2xs text-neutral-400/90 dark:text-white"
      ><span>{{ label }}</span></label
    >

    <div
      class="w-full flex-grow sm:flex sm:space-x-3 bg-white border rounded-xl overflow-hidden dark:bg-slate-900 dark:border-gray-700 dark:shadow-gray-900/[.2] transition-all duration-150 ease-in-out"
      :style="{
        borderColor: isFocused ? color : undefined,
      }"
    >
      <div class="w-full flex-grow border-gray-200 sm:flex dark:border-gray-700">
        <textarea
          v-model="modelValue"
          class="w-full h-full p-2 outline-none rounded-xl resize-none"
          :class="{ 'text-xs': dense, 'text-sm': !dense }"
          @focus="isFocused = true"
          @blur="isFocused = false"
          :maxlength="maxLength ? maxLength : '2000'"
          :placeholder="placeholder"
        >
        </textarea>
        <!-- :rows="textRows" -->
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
    maxLength?: string;
    placeholder?: string;
    textRows?: number;
    color?: string;
  }>(),
  {
    dense: false,
    disabled: false,
    height: 100,
    maxLength: "",
    textRows: 5,
    color: "#f59e0b",
  },
);

const modelValue = defineModel<string>();
const isFocused = ref(false);
</script>
