<template>
  <div></div>
</template>

<script setup lang="ts">
import { watch } from 'vue'

declare global {
  interface Window {
    LemonSqueezy: any
    createLemonSqueezy: Function
  }
}

const props = withDefaults(
  defineProps<{
    modelValue: boolean
    checkoutUrl: string
  }>(),
  {
    modelValue: false,
  },
)

watch(
  () => props.modelValue,
  (newValue) => {
    if (newValue === true) {
      console.log('props.checkoutUrl', props.checkoutUrl)
      // openOverlay(props.checkoutUrl)

      /** Use directly in watcher to only execute client-side, for Nuxt app. */
      window.createLemonSqueezy()
      window.LemonSqueezy.Url.Open(props.checkoutUrl)

      emit('update:modelValue', false)
    }
  },
)

const emit = defineEmits(['update:modelValue'])
</script>
