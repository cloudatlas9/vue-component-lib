<template>
  <MyBaseModal
    v-model="showModal"
    :modal-class="`min-h-[350px] border border-white border-opacity-30 bg-[#fafafa] backdrop-blur-sm ${modalClass}`"
    :width="width"
    :no-close-on-click-outside="noCloseOnConfirm || noCloseOnClickOutside"
  >
    <div class="flex flex-col h-full min-h-[350px]" :class="modalClass">
      <div class="flex items-start justify-between px-6 py-5 border-gray-200">
        <h3 v-if="title" class="text-lg font-semibold text-gray-700 dark:text-white">
          {{ title }}
        </h3>
        <button
          v-if="!noCloseOnConfirm && !noCloseButton"
          @click.stop="closeModal"
          :class="[
            'rounded-full  text-sm w-6 h-6 ml-auto inline-flex justify-center items-center',
            'text-black text-opacity-30 bg-black bg-opacity-5',
            'hover:text-opacity-40 hover:bg-opacity-10 dark:hover:bg-gray-600 dark:hover:text-white',
          ]"
        >
          <!-- <span class="sr-only">Close modal</span> -->
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke-width="1.5"
            stroke="currentColor"
            class="w-4 h-4"
          >
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div class="relative p-6 pt-3 h-full flex flex-col text-sm text-neutral-600">
        <div class="flex flex-col" :class="loading ? 'opacity-30' : ''">
          <slot></slot>
        </div>

        <div v-if="loading" class="absolute top-0 left-0 w-full h-full flex items-center justify-center">
          <MyLoadingIcon size="40" />
        </div>
      </div>

      <div
        v-if="!noButtons && !$slots.customButtons"
        class="flex justify-end mt-auto py-5 px-6 space-x-2 border-gray-200"
        :class="!noCancelButton ? 'justify-end' : 'justify-center'"
      >
        <MyButton v-if="!noCancelButton" dense :disabled="loading" :color="color" @click="handleCancel">
          {{ cancelLabel }}
        </MyButton>

        <MyButton filled dense :disabled="loading" :color="color" @click="handleOk">
          {{ okLabel }}
        </MyButton>
      </div>

      <div v-if="$slots.customButtons" class="flex justify-end mt-auto py-5 px-6 space-x-2 border-gray-200">
        <slot name="customButtons"></slot>
      </div>
    </div>
  </MyBaseModal>
</template>

<script setup lang="ts">
import MyButton from "./MyButton.vue";
import MyBaseModal from "./MyBaseModal.vue";
import MyLoadingIcon from "./MyLoadingIcon.vue";

const props = withDefaults(
  defineProps<{
    title?: string;
    modalClass?: string;
    okLabel?: string;
    cancelLabel?: string;
    noButtons?: boolean;
    noCancelButton?: boolean;
    noCloseOnConfirm?: boolean;
    noCloseOnClickOutside?: boolean;
    noCloseButton?: boolean;
    loading?: boolean;
    width?: number | string;
    color?: string;
    language?: string;
  }>(),
  {
    okLabel: "OK",
    cancelLabel: "Cancel",
    noCloseOnConfirm: false,
    noCloseOnClickOutside: false,
    noCloseButton: false,
    width: "600",
  },
);

const emit = defineEmits(["ok", "cancel", "close"]);

/** Use extra state variable again to control the modal's visibility
 * both from within MyBaseModal and MyDialogModal */
const showModal = defineModel<boolean>({ required: true });

// watch(
//   () => props.modelValue,
//   (newVal) => {
//     console.log("Dialog modal update internal showModal", newVal);
//     showModal.value = newVal; // this reflects the parent changes into the local state
//   },
// );

// watch(
//   () => showModal.value,
//   (newVal) => {
//     console.log("Dialog modal update modeValue", newVal);
//     emit("update:modelValue", newVal); // this sends the local changes to the parent
//   },
// );

function closeModal() {
  emit("close");
  showModal.value = false;
}

function handleOk() {
  emit("ok");
  if (!props.noCloseOnConfirm) {
    closeModal();
  }
}

function handleCancel() {
  emit("cancel");
  closeModal();
}
</script>
