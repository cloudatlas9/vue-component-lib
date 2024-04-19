<template>
  <transition name="fade">
    <div
      v-if="showModal"
      class="fixed inset-0 flex items-center justify-center z-50 transition-all duration-300"
      :style="{
        'background-color': showModal ? 'rgba(0, 0, 0, 0.5)' : 'rgba(0, 0, 0, 0)',
      }"
    >
      <div
        v-if="showModal"
        class="rounded-3xl shadow-md mx-auto overflow-hidden transition-all duration-500"
        :style="{ width: `${width}px` }"
        :class="[modalClass]"
        v-on-click-outside="closeModal"
      >
        <slot></slot>
      </div>
    </div>
  </transition>
</template>

<script setup lang="ts">
import { watch } from "vue";
import { vOnClickOutside } from "@vueuse/components";

const props = withDefaults(
  defineProps<{
    modelValue: boolean;
    modalClass?: string;
    noCloseOnClickOutside?: boolean;
    width: number | string;
  }>(),
  {
    noCloseOnClickOutside: false,
    modalClass: "w-[600px]",
    width: 600,
  },
);

const emit = defineEmits(["update:modelValue", "close"]);

const showModal = defineModel<boolean>({ required: true });

watch(
  () => showModal,
  () => {
    /** Prevent background from scrolling */
    if (showModal.value) {
      document.body.style.overflow = "hidden";
      document.body.style.paddingRight = "10px";
    } else {
      document.body.style.overflow = "auto";
    }
  },
);

function closeModal() {
  if (showModal.value && !props.noCloseOnClickOutside) {
    showModal.value = false;
    emit("update:modelValue", false); // Update parent's v-model variable
  }
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
