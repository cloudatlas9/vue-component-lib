<template>
  <div class="relative text-left" :class="[`${width}`, disabled ? 'pointer-events-none opacity-50' : 'opacity-100']">
    <label v-if="label" for="my-input" class="pl-1 text-2xs text-neutral-400/90 dark:text-white"
      ><span>{{ label }}</span></label
    >
    <div>
      <button
        type="button"
        class="inline-flex items-center rounded-md text-sm ring-1 ring-inset ring-gray-300/70 hover:bg-white/20 hover:ring-gray-300"
        :class="[
          `${width}`,
          {
            'px-3 py-1': dense,
            'px-3 py-2': !dense && !medium,
            'px-3 py-[5px]': medium,
            'text-neutral-700 bg-white/10': !disabled,
            'text-neutral-700/60 bg-white/30': disabled,
          },
        ]"
        id="menu-button"
        aria-expanded="true"
        aria-haspopup="true"
        @click="expanded = !expanded"
        v-on-click-outside="clickedOutside"
      >
        <slot name="icon"></slot>
        <span class="line-clamp-1"
          >{{
            optionsValue ? options.find((e) => e[optionsValue ?? 0] == modelValue)?.[optionsLabel ?? ""] : modelValue
          }}
        </span>

        <span class="ml-auto text-neutral-400">
          <svg class="w-3 h-3" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 15.75l7.5-7.5 7.5 7.5" />
          </svg>
          <svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-3 h-3 -mt-1">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
          </svg>
        </span>
      </button>
    </div>

    <!--
    Dropdown menu, show/hide based on menu state.

    Entering: "transition ease-out duration-100"
      From: "transform opacity-0 scale-95"
      To: "transform opacity-100 scale-100"
    Leaving: "transition ease-in duration-75"
      From: "transform opacity-100 scale-100"
      To: "transform opacity-0 scale-95"
  -->

    <div
      v-show="expanded"
      class="absolute right-0 z-10 origin-top-right rounded-md bg-white shadow-xl ring-1 ring-black ring-opacity-5 focus:outline-none"
      :class="[`${width} max-h-60 overflow-y-auto`]"
      role="menu"
      aria-orientation="vertical"
      aria-labelledby="menu-button"
      tabindex="-1"
    >
      <div class="py-0" role="none">
        <!-- Active: "bg-gray-100 text-gray-900", Not Active: "text-gray-700" -->

        <div
          v-for="option in options"
          :key="optionsValue ? option[optionsValue] : option"
          class="flex items-center px-3 py-2 cursor-pointer text-gray-700 text-sm hover:bg-gray-100 hover:text-gray-900 group"
          @click="selectOption(optionsValue ? option[optionsValue] : option)"
          role="menuitem"
        >
          <slot name="icon"></slot>

          <div>
            {{ optionsLabel ? option[optionsLabel] : option }}
          </div>

          <div
            v-if="showDelete || option.canDelete"
            @click.stop="emit('delete', option.value)"
            class="ml-auto -mr-1 opacity-30 hover:opacity-50 hidden group-hover:block"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-4 h-4"
            >
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18 18 6M6 6l12 12" />
            </svg>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { vOnClickOutside } from "@vueuse/components";

const expanded = ref(false);

withDefaults(
  defineProps<{
    modelValue: any;
    options: readonly any[];
    optionsValue?: string;
    optionsLabel?: string;
    filled?: boolean;
    dense?: boolean;
    medium?: boolean;
    disabled?: boolean;
    width?: number | string;
    label?: string;
    showDelete?: boolean;
  }>(),
  {
    disabled: false,
    width: "w-72",
    optionsLabel: "label",
    optionsValue: "value",
    showDelete: false,
  },
);

const emit = defineEmits(["update:modelValue", "submit", "delete"]);

function clickedOutside() {
  if (expanded.value == true) {
    expanded.value = false;
  }
}

function selectOption(option: any) {
  expanded.value = false;
  emit("update:modelValue", option);
}
</script>
