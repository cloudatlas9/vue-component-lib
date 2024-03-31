<template>
  <div></div>
</template>

<script setup lang="ts">
import { watch } from "vue";

declare global {
  interface Window {
    LemonSqueezy: any;
  }
}

const props = withDefaults(
  defineProps<{
    modelValue: boolean;
    checkoutUrl: string;
  }>(),
  {
    modelValue: false,
  },
);

watch(
  () => props.modelValue,
  (newValue) => {
    if (newValue === true) {
      openOverlay(props.checkoutUrl);
      emit("update:modelValue", false);
    }
  },
);

const emit = defineEmits(["update:modelValue"]);

function openOverlay(checkoutUrl: string) {
  window.LemonSqueezy.Url.Open(checkoutUrl);
}
</script>
