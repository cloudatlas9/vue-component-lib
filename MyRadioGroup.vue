<template>
  <div class="flex flex-col max-w-full" :class="disabled ? 'opacity-70 pointer-events-none' : ''">
    <label v-if="label" class="pl-1 text-2xs text-neutral-400/90 dark:text-white"
      ><span>{{ label }}</span></label
    >
    <div class="flex space-x-2 overflow-x-auto w-full pb-1.5">
      <div
        v-for="(item, index) in options"
        :key="item.label"
        class="flex flex-grow basis-0 px-2 py-1.5 border rounded-lg cursor-pointer group hover:opacity-100"
        :class="{
          'border-amber-500/50 shadow-my-sm opacity-90': JSON.stringify(modelValue) === JSON.stringify(item.value),
          'border-neutral-500/50  opacity-70': JSON.stringify(modelValue) !== JSON.stringify(item.value),
          'border-neutral-500/20 pointer-events-none': 'disabled' in item && item.disabled == true,
        }"
        @click="updateValue(item.value)"
      >
        <div class="flex items-center h-5">
          <slot :name="`icon-${index}`" />

          <div
            class="w-4 h-4 flex rounded-full border"
            :class="{
              'border-amber-500  ': JSON.stringify(modelValue) === JSON.stringify(item.value),
              'border-neutral-500': JSON.stringify(modelValue) !== JSON.stringify(item.value) && !item.disabled,
              'border-neutral-300': 'disabled' in item && item.disabled,
            }"
          >
            <div
              class="w-2.5 h-2.5 m-auto rounded-full"
              :class="{
                'bg-amber-500': JSON.stringify(modelValue) === JSON.stringify(item.value),
                'bg-transparent': JSON.stringify(modelValue) !== JSON.stringify(item.value),
              }"
            ></div>
          </div>
        </div>

        <div class="flex flex-col ml-2 text-[13px]">
          <div class="relative flex min-w-[60px] items-center">
            <label
              for="export-to-file"
              class="font-medium dark:text-gray-300 leading-4 mt-0.5"
              :class="{
                'text-amber-500': JSON.stringify(modelValue) === JSON.stringify(item.value),
                'text-neutral-800': JSON.stringify(modelValue) !== JSON.stringify(item.value) && !item.disabled,
                'text-neutral-400': 'disabled' in item && item.disabled,
              }"
              >{{ item.label }}</label
            >
            <span
              v-if="'disabled' in item && item.disabled == true"
              class="absolute -top-4 right-0 flex items-center text-xs text-[10px] bg-amber-100 border-amber-200 text-neutral-400 border rounded-md px-1 py-0"
              >Coming soon</span
            >
          </div>

          <div
            class="flex flex-col h-full mt-px text-[11px] text-neutral-400 dark:text-gray-300 leading-[1.1]"
            :class="{
              'text-neutral-450': JSON.stringify(modelValue) === JSON.stringify(item.value),
              'text-neutral-500': JSON.stringify(modelValue) !== JSON.stringify(item.value),
              'text-neutral-300': 'disabled' in item && item.disabled == true,
            }"
          >
            {{ item.description }}

            <slot :name="`description-${index}`" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    options: readonly { label: string; value: typeof modelValue.value; description?: string; disabled?: boolean }[];
    label?: string;
    disabled?: boolean;
  }>(),
  {
    disabled: false,
  },
);

const modelValue = defineModel<any>("modelValue");

function updateValue(value: any) {
  modelValue.value = value;
}
</script>
