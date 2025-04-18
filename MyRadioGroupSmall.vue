<template>
  <div class="select-none">
    <label v-if="label" for="my-input" class="flex h-[20px] pl-1 text-2xs text-neutral-400/90 dark:text-white">
      <span class="flex mt-[2px] -mb-[2px]">{{ label }}</span>
    </label>
    <div
      class="inline-flex space-x-0.5 bg-neutral-400/10 rounded-md p-px"
      :class="{ 'pointer-events-none opacity-50': disabled, 'text-neutral-500': !disabled }"
    >
      <div
        v-for="(item, index) in options"
        :key="item.label"
        class="flex items-center rounded-md border transition-all duration-75"
        :class="{
          ' bg-white shadow-my-sm cursor-default': modelValue === item.value,
          ' cursor-pointer': !disabled && modelValue !== item.value,
          'text-neutral-400 hover:bg-neutral-400 hover:bg-opacity-[0.1] border-transparent':
            modelValue !== item.value,
          ' px-3 py-1': dense && !tiny,
          ' px-2 py-1': tiny && !dense,
          ' px-3 py-[7px]': !dense && !tiny,
        }"
        :style="{
          borderColor: modelValue === item.value ? color : 'transparent',
        }"
        @click="updateSelected(index)"
      >
        <template v-if="$slots[`label-${index}`]">
          <slot :name="`label-${index}`"></slot>
        </template>
        <template v-else>
          <span class=""><slot :name="`icon-${index}`" /></span>
          <span>{{ item.label }}</span>
        </template>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    modelValue: any;
    options: readonly { label: string; value: any }[];
    dense?: boolean;
    tiny?: boolean;
    disabled?: boolean;
    label?: string;
    color?: string;
  }>(),
  {
    modelValue: 0,
    dense: false,
    tiny: false,
    disabled: false,
    color: "#f59e0b" /** Default amber color */,
  },
);

const emit = defineEmits(["update:modelValue"]);

function updateSelected(index: number) {
  //   currentSelected.value = index;
  emit("update:modelValue", props.options[index].value);
}
</script>
