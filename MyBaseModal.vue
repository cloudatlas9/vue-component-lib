<template>
  <div
    v-if="showModal"
    class="fixed inset-0 flex items-center justify-center z-50 transition-all duration-300"
    :style="{
      'background-color': showModal ? 'rgba(0, 0, 0, 0.5)' : 'rgba(0, 0, 0, 0)',
    }"
  >
    <div
      v-show="showModal"
      class="rounded-lg shadow-md mx-auto overflow-hidden min-w-[600px]"
      :class="modalClass"
      v-on-click-outside="closeModal"
    >
      <slot></slot>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";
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

const showModal = ref(false);

watch(
  () => props.modelValue,
  (value) => {
    /** We need this approach to also be able to close the modal from within this base component.
     * Which is for example favorable for handling a click outside, so this doesn't need to be
     * handled by all the components that use this base component. */
    showModal.value = value;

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
