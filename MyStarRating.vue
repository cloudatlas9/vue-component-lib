<template>
  <div
    class="flex flex-col py-2 px-3 text-xs border rounded-lg shadow-my-lg text-neutral-600 bg-indigo-50 border-indigo-100"
  >
    <div class="flex items-center">
      <div class="text-indigo-600 font-bold">{{ title }}</div>
    </div>
    <div class="mt-2">
      <div class="flex">
        <div v-for="index in 5" :key="index">
          <div
            class="pr-1 cursor-pointer transition-all duration-200"
            :class="index <= hovered || (!isHovering && index <= selected) ? 'text-amber-500' : 'text-neutral-400'"
            @mouseenter="handleMouseEnter(index)"
            @mouseleave="handleMouseLeave"
            @click="selectRating(index)"
          >
            <svg
              version="1.0"
              id="Layer_1"
              xmlns="http://www.w3.org/2000/svg"
              xmlns:xlink="http://www.w3.org/1999/xlink"
              width="16px"
              height="16px"
              viewBox="0 0 64 64"
              enable-background="new 0 0 64 64"
              xml:space="preserve"
              fill="currentColor"
            >
              <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
              <g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g>
              <g id="SVGRepo_iconCarrier">
                <path
                  fill="currentColor"
                  d="M63.893,24.277c-0.238-0.711-0.854-1.229-1.595-1.343l-19.674-3.006L33.809,1.15 C33.479,0.448,32.773,0,31.998,0s-1.48,0.448-1.811,1.15l-8.815,18.778L1.698,22.935c-0.741,0.113-1.356,0.632-1.595,1.343 c-0.238,0.71-0.059,1.494,0.465,2.031l14.294,14.657L11.484,61.67c-0.124,0.756,0.195,1.517,0.822,1.957 c0.344,0.243,0.747,0.366,1.151,0.366c0.332,0,0.666-0.084,0.968-0.25l17.572-9.719l17.572,9.719c0.302,0.166,0.636,0.25,0.968,0.25 c0.404,0,0.808-0.123,1.151-0.366c0.627-0.44,0.946-1.201,0.822-1.957l-3.378-20.704l14.294-14.657 C63.951,25.771,64.131,24.987,63.893,24.277z"
                ></path>
              </g>
            </svg>
          </div>
        </div>
      </div>

      <div class="text-[10px] text-neutral-400 mt-1 h-3">{{ labels[isHovering ? hovered : selected] }}</div>
    </div>

    <div class="mt-2 text-2xs">
      <textarea
        v-model="feedbackText"
        id="message"
        rows="3"
        class="py-1.5 px-2 w-full text-gray-900 bg-gray-50 rounded-md border border-neutral-250 focus:ring-blue-500 focus:border-blue-500 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white dark:focus:ring-blue-500 dark:focus:border-blue-500"
        placeholder="(optional) What can we do better?"
      ></textarea>
    </div>

    <div v-if="displayThanks" class="flex flex-col">
      <div>Thank you for your feedback!</div>
      <div>You're awesome! 🎉</div>
    </div>
    <div v-else class="flex items-center">
      <div
        class="p-0.5 rounded-md cursor-pointer transition-all duration-100 text-neutral-500 hover:text-neutral-700"
        @click="emit('dismiss')"
      >
        Don't show again
      </div>

      <div class="ml-auto">
        <MyButton dense :disabled="!selected" @click="submit">Submit</MyButton>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import MyButton from "./MyButton.vue";

withDefaults(
  defineProps<{
    title: string;
  }>(),
  {},
);

const emit = defineEmits(["dismiss", "submit"]);

const labels = ["", "Really not good...", "Meh...", "It's okay...", "I like it!", "Super awesome!"];

const hovered = ref(0);
const isHovering = ref(false);
const selected = ref(0);
const feedbackText = ref("");
const displayThanks = ref(false);

function handleMouseEnter(index: number) {
  isHovering.value = true;
  hovered.value = index;
}

function handleMouseLeave() {
  isHovering.value = false;
  hovered.value = 0;
}

function selectRating(index: number) {
  selected.value = index;
}

function submit() {
  emit("submit", selected.value, feedbackText.value);
  displayThanks.value = true;
}
</script>
