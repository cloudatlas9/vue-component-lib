<template>
  <transition name="fade">
    <div v-show="showModal" class="fixed inset-0 flex items-center justify-center z-50 bg-black bg-opacity-50">
      <div
        class="relative rounded-lg shadow-md max-w-xl mx-auto overflow-hidden"
        :class="modalClass"
        v-on-click-outside="closeModal"
      >
        <slot></slot>
      </div>
    </div>
  </transition>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";
import { vOnClickOutside } from "@vueuse/components";

const props = withDefaults(
  defineProps<{
    modelValue: boolean;
    modalClass?: string;
    noCloseOnClickOutside?: boolean;
  }>(),
  {
    noCloseOnClickOutside: false,
  },
);

const emit = defineEmits(["update:modelValue", "close"]);

const showModal = ref(false);

watch(
  () => props.modelValue,
  (value) => {
    /** We need this approach to also be able to close the modal from within this base component.
     * Which is for example favorable for handling a click outside, so this doesn't need to be
     * handled by all the components that use this base component. */
    showModal.value = value;
  },
);

function closeModal() {
  if (showModal.value) {
    showModal.value = false;
    emit("update:modelValue", false); // Update parent's v-model variable
  }
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
