/** `focus:ring-2 focus:ring-${color}-200 dark:focus:ring-${color}-800 focus:outline-none focus:z-10`, */
<template>
  <button
    type="button"
    :disabled="disabled || loading"
    class="relative inline-flex items-center text-center focus:shadow-sm"
    :class="[
      {
        'text-white btn-filled ': filled && !text && !outlined,
        'btn-red text-red-600 border-red-200 hover:bg-red-100 hover:border-red-200 focus:bg-red-200': red,
        'btn-main text-neutral-800': !filled && !red && !text && !menu && !outlined,
        'p-1.5 text-sm': dense && square,
        'px-3 py-1 text-sm': dense && !square,
        'px-3 py-0.5 text-sm': narrow && !square,
        'p-2.5 text-base': !dense && square,
        'px-5 py-1.5 text-base': !dense && !square && !medium && !narrow && !text,
        'px-5 py-[6px] text-sm': medium,
        'pl-2 pr-2 justify-start': alignLeft,
        'justify-center ': !alignLeft,
        'opacity-50 cursor-default pointer-events-none': disabled || loading,
        'opacity-100': !disabled && !loading,
        'rounded-md': !flat && !pill,
        'rounded-full': !flat && pill,
        'w-full': block,
        ' min-w-[160px]': !block && !square && !text && !outlined && !narrow,
        'hover:bg-neutral-100 focus:bg-neutral-200 font-normal': menu,
        'text-neutral-800/70 hover:text-neutral-800/90 font-normal hover:underline': text,
        'text-neutral-800/70 hover:text-neutral-800/90 font-normal border-neutral-400/30 hover:border-neutral-400/50':
          outlined,
        'font-semibold': bold,
        border: !text && !menu,
      },
      customClass,
    ]"
    :style="buttonStyle"
    @mouseup="unfocus"
    @mouseleave="unfocus"
    @click="handleClick"
  >
    <div
      class="absolute top-0 left-0 h-full w-full flex items-center justify-center transition-all duration-500"
      :class="loading ? 'opacity-100' : 'opacity-0'"
    >
      <MyLoadingIcon v-if="loading" no-margin :size="dense ? 16 : 20" />
    </div>

    <div
      class="inline-flex w-full items-center transition-all duration-200"
      :class="[
        loading ? 'opacity-0' : 'opacity-100',
        {
          'justify-center': !alignLeft,
          'justify-start': alignLeft,
        },
      ]"
    >
      <slot name="icon" />

      <!-- main slot -->
      <slot></slot>

      <span
        v-if="coins"
        class="ml-2 flex items-center rounded-lg py-0.5 px-1 -m-0.5 -mr-3 border-neutral-200/50"
        :class="dense ? 'text-xs' : 'text-sm'"
        ><svg width="16px" height="16px" viewBox="0 0 21 21" xmlns="http://www.w3.org/2000/svg" fill="#000000">
          <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
          <g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g>
          <g id="SVGRepo_iconCarrier">
            <g
              fill="none"
              fill-rule="evenodd"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              transform="translate(1 3)"
            >
              <path
                d="m17.5 8.5v3c0 1.2994935-3.1340068 3-7 3-3.86599325 0-7-1.7005065-7-3 0-.4275221 0-1.2608554 0-2.5"
              ></path>
              <path
                d="m3.79385803 9.25873308c.86480173 1.14823502 3.53999333 2.22489962 6.70614197 2.22489962 3.8659932 0 7-1.60524016 7-2.98595204 0-.77476061-.9867994-1.62391104-2.5360034-2.22001882"
              ></path>
              <path
                d="m14.5 3.5v3c0 1.29949353-3.1340068 3-7 3-3.86599325 0-7-1.70050647-7-3 0-.64128315 0-2.35871685 0-3"
              ></path>
              <path
                d="m7.5 6.48363266c3.8659932 0 7-1.60524012 7-2.985952 0-1.38071187-3.1340068-2.99768066-7-2.99768066-3.86599325 0-7 1.61696879-7 2.99768066 0 1.38071188 3.13400675 2.985952 7 2.985952z"
              ></path>
            </g>
          </g>
        </svg>
        {{ coins }}</span
      >
    </div>
  </button>
</template>

<script setup lang="ts">
import { computed } from "vue";

import MyLoadingIcon from "./MyLoadingIcon.vue";

const props = withDefaults(
  defineProps<{
    filled?: boolean;
    dense?: boolean;
    narrow?: boolean;
    text?: boolean;
    menu?: boolean;
    block?: boolean;
    square?: boolean;
    flat?: boolean;
    pill?: boolean;
    alignLeft?: boolean;
    disabled?: boolean;
    loading?: boolean;
    red?: boolean;
    bold?: boolean;
    medium?: boolean;
    outlined?: boolean;
    coins?: number | string;
    color?: string;
    customClass?: string;
  }>(),
  {
    disabled: false,
    red: false,
    block: false,
    pill: false,
    alignLeft: false,
    color: "#f59e0b",
  },
);

const emit = defineEmits(["click"]);

const buttonStyle = computed(() => ({
  "--button-color": props.color,
}));

function unfocus(event: any) {
  const targetRef = event.currentTarget;
  setTimeout(() => {
    targetRef.blur();
  }, 110);
}

function handleClick(event: any) {
  unfocus(event);

  if (!props.loading) {
    emit("click");
  }
}
</script>

<style scoped>
/* :root {
  --highlight-light: inset 0px -0.5px 0px 0px rgba(0, 0, 0, 0.1), inset 0px 0.5px 0px 0px rgba(255, 255, 255, 0.25);
} */
.btn-main {
  box-shadow: inset 0px -0.5px 0px 0px rgba(0, 0, 0, 0.1), inset 0px 0.5px 0px 0px rgba(255, 255, 255, 0.25),
    inset 0px 0px 0px 1px #e0e0e0;
  border: none;
  background-image: linear-gradient(#fefefe, #f9f9f9);
}
.btn-main:hover {
  background-color: #f1f1f1;
  background-image: none;
}

.btn-filled {
  box-shadow: inset 0px -0.9px 0px 0px rgba(0, 0, 0, 0.08), inset 0px 0.5px 0px 0px rgba(255, 255, 255, 0.35),
    inset 0px 0px 0px 1px color-mix(in srgb, var(--button-color) 95%, transparent);
  border: none;
  background-image: linear-gradient(
    color-mix(in srgb, var(--button-color) 90%, rgba(255, 255, 255, 0.2)),
    var(--button-color)
  );
}
.btn-filled:hover {
  background-color: color-mix(in srgb, var(--button-color) 95%, black);
  background-image: none;
}

.btn-red {
  box-shadow: inset 0px -0.5px 0px 0px rgba(0, 0, 0, 0.15), inset 0px 0.5px 0px 0px rgba(255, 255, 255, 0.3),
    inset 0px 0px 0px 1px rgb(254 210 210);
  border: none;
  background-image: linear-gradient(rgb(254 242 242), rgb(252, 240, 240));
}
.btn-red:hover {
  background-color: rgba(254, 226, 226, 0.75);
  background-image: none;
}
</style>
