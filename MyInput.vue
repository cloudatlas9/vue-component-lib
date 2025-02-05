<template>
  <div :class="disabled ? 'opacity-70 pointer-events-none' : ''">
    <label v-if="label" for="my-input" class="pl-1 font-medium text-2xs text-neutral-600/90 dark:text-white"
      ><span>{{ label }}</span></label
    >
    <div
      class="w-full sm:flex sm:space-x-3 bg-white border rounded-md dark:bg-slate-900 dark:border-gray-700 dark:shadow-gray-900/[.2] transition-all duration-150 ease-in-out"
      :class="{
        'px-1 py-[4px] pl-2.5 text-sm': dense,
        'p-1.5 pl-2.5 text-sm': !dense && !large,
        'p-2 pl-4 text-base': large,
        'border-red-400': errorText,
        'border-green-400': validated,
      }"
      :style="{
        maxWidth: width ? `${width}px` : '100%',
        width: width ? `${width}px` : '100%',
        borderColor: isFocused ? props.color : undefined,
      }"
    >
      <div class="border-gray-300 sm:flex flex-grow dark:border-gray-700">
        <input
          :value="inputValue"
          @input="onInput"
          @focus="isFocused = true"
          @blur="isFocused = false"
          id="my-input"
          :type="type ? type : autoType"
          class="mb-2 sm:mb-0 block w-full border-transparent rounded-md dark:bg-slate-900 dark:border-transparent dark:text-gray-400"
          :class="['outline-none', dense ? ' ' : 'py-0.5']"
          :placeholder="placeholder"
          :autocomplete="noAutocomplete ? 'off' : ''"
          @keyup.enter="emit('submit')"
        />
        <span v-if="unit" class="text-neutral-400 pr-1 bg-white">{{ unit }}</span>
      </div>
      <MyButton v-if="btnText" medium :filled="primaryBtn" @click="emit('submit')">
        <MyLoadingIcon v-if="loading" />

        {{ btnText }}
      </MyButton>
    </div>

    <div v-if="errorText" class="pl-1 text-xs text-red-600">
      {{ errorText }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";

import MyLoadingIcon from "./MyLoadingIcon.vue";
import MyButton from "./MyButton.vue";

const props = withDefaults(
  defineProps<{
    modelValue: any;
    dense?: boolean;
    large?: boolean;
    disabled?: boolean;
    width?: number | string; // no default! So 100%
    label?: string;
    unit?: string;
    placeholder?: string;
    type?: "number" | "text";
    loading?: boolean;
    btnText?: string;
    primaryBtn?: boolean;
    noAutocomplete?: boolean;
    errorText?: string;
    validated?: boolean;
    color?: string;
  }>(),
  {
    disabled: false,
    color: "#f59e0b",
    noAutocomplete: true,
  },
);

const emit = defineEmits(["update:modelValue", "submit"]);
const isFocused = ref(false);
const autoType = typeof props.modelValue === "number" ? "number" : "text";
const inputValue = ref(props.modelValue.toString()); // Keep as string for internal representation

// Watch for external modelValue changes to update internal value
watch(
  () => props.modelValue,
  (newVal) => {
    inputValue.value = newVal.toString();
  },
);

function onInput(event: Event) {
  const target = event.target as HTMLInputElement;
  inputValue.value = target.value; // Always deal with it as string internally
  if (props.type === "number") {
    if (!isNaN(parseFloat(inputValue.value))) {
      emit("update:modelValue", parseFloat(inputValue.value));
    }
    // if NaN, just don't update
  } else {
    emit("update:modelValue", inputValue.value);
  }
}
</script>
