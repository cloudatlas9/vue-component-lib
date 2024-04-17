<template>
  <div class="flex items-center">
    <div class="flex justify-center items-center" :class="[disabled ? 'cursor-none pointer-events-none' : '']">
      <span class=""> </span>
      <!-- Switch Container -->
      <div
        :class="{
          'bg-amber-500': modelValue,
          'bg-gray-300': !modelValue && !disabled,
          'bg-gray-200': disabled,
          'h-[21px] w-[42px]': dense,
          'w-12 h-6': !dense,
        }"
        class="flex items-center rounded-full px-1 cursor-pointer"
        @click="toggleValue"
      >
        <!-- Switch -->
        <div
          class="bg-white rounded-full shadow-sm transform duration-200"
          :class="{
            'w-[14px] h-[14px]': dense,
            'w-4 h-4': !dense,
            'translate-x-5': modelValue && dense,
            'translate-x-6': modelValue && !dense,
          }"
        ></div>
      </div>
      <span class=""> </span>
    </div>

    <label v-if="label" class="ml-1 flex h-[20px] pl-1 text-sm text-neutral-600/90 dark:text-white">{{
      label
    }}</label>
  </div>
</template>

<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    label?: string;
    modelValue?: boolean;
    dense?: boolean;
    disabled?: boolean;
  }>(),
  {
    dense: false,
    disabled: false,
  },
);

const emit = defineEmits(["update:modelValue"]);

function toggleValue() {
  emit("update:modelValue", !props.modelValue);
}
</script>
