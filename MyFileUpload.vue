<template>
  <div class="bg-white mx-auto w-full h-full flex">
    <div class="relative w-full flex flex-col p-4 text-gray-400 border border-gray-200 rounded-xl">
      <div
        v-if="files.length == 0"
        class="relative flex h-full flex-col text-gray-400 border border-gray-200 border-dashed rounded cursor-pointer"
        :class="{ 'border-blue-400': isDragOver, 'ring-4': isDragOver, 'ring-inset': isDragOver }"
        @dragleave="dragLeave"
        @dragover="dragOver"
        @drop="dropFile"
      >
        <!-- <input
          accept="*"
          type="file"
          multiple
          class="absolute inset-0 z-50 w-full h-full p-0 m-0 outline-none opacity-0 cursor-pointer"
          @change="addFiles"
          title=""
        /> -->
        <input
          accept="*"
          type="file"
          class="absolute inset-0 z-50 w-full h-full p-0 m-0 outline-none opacity-0 cursor-pointer"
          @change="addFile($event)"
          title=""
        />

        <div class="flex flex-col w-full items-center justify-center py-10 text-center">
          <div v-if="fileType">
            <svg
              v-if="fileType === 'video'"
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-10 h-10"
            >
              <path
                stroke-linecap="round"
                d="M15.75 10.5l4.72-4.72a.75.75 0 011.28.53v11.38a.75.75 0 01-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 002.25-2.25v-9a2.25 2.25 0 00-2.25-2.25h-9A2.25 2.25 0 002.25 7.5v9a2.25 2.25 0 002.25 2.25z"
              />
            </svg>
            <svg
              v-else-if="fileType === 'audio'"
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-10 h-10"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z"
              />
            </svg>
            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-10 h-10"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m2.25 0H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z"
              />
            </svg>
          </div>
          <slot name="icon" />
          <p class="py-2 px-2 text-sm text-neutral-600">
            <b>Drop your {{ fileType ? fileType + " file" : "files" }}</b> or click in this area.
          </p>
          <p v-if="maxFileSize" class="px-2 text-xs text-neutral-400">
            Maximum file size: {{ maxFileSize }} (if yours is too large you can compress it before)
          </p>
          <p
            v-if="errorMessage"
            class="text-xs px-3 py-2 mt-2 border rounded-lg bg-red-100/50 border-red-200 text-red-600"
          >
            {{ errorMessage }}
          </p>
        </div>
      </div>

      <div
        v-if="files.length > 0"
        @drop.prevent="dropFileOnGrid"
        @dragover.prevent
        class="rounded-xl overflow-hidden"
      >
        <div
          v-for="(file, index) in files"
          :key="index"
          class="absolute top-0 left-0 w-full h-full flex items-center justify-center text-center bg-white n cursor-move select-none rounded-xl overflow-hidden"
          :class="{ 'border-blue-600': isFileDragging(index) }"
          draggable="true"
          @dragstart="dragStart($event, index)"
          @dragend="dragEnd"
          @dragenter="dragEnter($event, index)"
          @dragleave="dragLeaveGrid(index)"
        >
          <button
            class="absolute top-0 right-0 z-50 p-1 bg-white rounded-bl focus:outline-none"
            type="button"
            @click="remove(index)"
          >
            <svg
              class="w-5 h-5"
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"
              />
            </svg>
          </button>

          <div v-if="file.type.includes('audio/')" class="">
            <svg
              class="w-12 h-12 text-gray-400"
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zM9 10l12-3"
              />
            </svg>
          </div>
          <div v-else-if="file.type.includes('application/') || file.type === ''">
            <svg
              class="absolute w-12 h-12 text-gray-400 transform top-1/2 -translate-y-2/3"
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"
              />
            </svg>
          </div>
          <div v-else-if="file.type.includes('image/')">
            <img
              class="absolute inset-0 z-0 object-contain w-full h-full border-4 border-white preview rounded-xl overflow-hidden"
              :src="loadFile(file)"
            />
          </div>
          <div v-else-if="file.type.includes('video/')">
            <video
              class="absolute inset-0 object-contain w-full h-full border-4 border-white pointer-events-none preview rounded-xl overflow-hidden"
            >
              <source :src="loadFile(file)" type="video/mp4" />
            </video>
          </div>

          <div class="absolute bottom-0 left-0 right-0 flex flex-col p-2 text-xs bg-white bg-opacity-50">
            <span class="w-full font-bold text-gray-900 truncate">{{ file.name }}</span>
            <span class="text-xs text-gray-900">{{ humanFileSize(file.size) }}</span>
          </div>

          <div
            class="absolute inset-0 z-40 transition-colors duration-300"
            :class="{ 'bg-blue-200 bg-opacity-80': isFileDropping(index) && !isFileDragging(index) }"
          ></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits(["file-added", "file-removed"]);

const props = withDefaults(
  defineProps<{
    fileType?: "image" | "video" | "audio";
    dense?: boolean;
    square?: boolean;
    disabled?: boolean;
    loading?: boolean;
    maxFileSize?: string;
  }>(),
  {
    disabled: false,
  },
);

let files = ref<File[]>([]);
// let file = ref<File | null>(null);
let fileDragging = ref<number | null>(null);
let fileDropping = ref<number | null>(null);
let isDragOver = ref<boolean>(false);
let errorMessage = ref<string>("");

function humanFileSize(size: number) {
  const i = Math.floor(Math.log(size) / Math.log(1024));
  return (size / Math.pow(1024, i)).toFixed(2) + " " + ["B", "kB", "MB", "GB", "TB"][i];
}

function remove(index: number) {
  files.value.splice(index, 1);
  emit("file-removed", index);
}

function dropFile() {
  if (fileDragging.value !== null && fileDropping.value !== null) {
    const removed = files.value.splice(fileDragging.value, 1);
    files.value.splice(fileDropping.value, 0, ...removed);

    fileDropping.value = null;
    fileDragging.value = null;
  }
}

function dragEnter(e: DragEvent, index: number) {
  fileDropping.value = index;
}

function dragStart(e: DragEvent, index: number) {
  console.log("dragStart", e, index);
  //   if (!e.dataTransfer) throw new Error("No dataTransfer found");
  //   fileDragging.value = index;
  //   e.dataTransfer.effectAllowed = "move";
}

function dragEnd() {
  fileDragging.value = null;
}

function dragOver() {
  isDragOver.value = true;
}

function dragLeave() {
  isDragOver.value = false;
}

function dropFileOnGrid(e: DragEvent) {
  if (!e.dataTransfer) throw new Error("No dataTransfer found");
  e.dataTransfer.dropEffect = "move";
}

function loadFile(file: File) {
  return URL.createObjectURL(file);
}

// function addFiles(e: Event) {
//   let inputElement = e.target as HTMLInputElement;
//   if (inputElement.files) {
//     for (let file of inputElement.files) {
//       files.value.push(file);
//     }
//   }
// }

function addFile(e: Event) {
  isDragOver.value = false;
  errorMessage.value = ""; // Reset error message
  let inputElement = e.target as HTMLInputElement;

  if (inputElement.files && inputElement.files.length > 0) {
    const file = inputElement.files[0];
    const fileTypeMatch = checkFileType(file);

    if (!fileTypeMatch) {
      errorMessage.value = `Invalid file type. Expected ${props.fileType}.`;
      return; // Exit the function if file type is incorrect
    }

    files.value = [file];
    emit("file-added", files.value[0]);
  }
}

function checkFileType(file: File): boolean {
  if (!props.fileType) return true; // If no fileType prop is specified, accept any file
  const fileTypePatterns = {
    video: "video/*",
    audio: "audio/*",
    image: "image/*",
  };
  const mimeType = fileTypePatterns[props.fileType];
  return file.type.match(mimeType) ? true : false;
}

function isFileDragging(index: number) {
  return fileDragging.value === index;
}

function dragLeaveGrid(index: number) {
  if (fileDropping.value === index) {
    fileDropping.value = null;
  }
}

function isFileDropping(index: number) {
  return fileDropping.value === index;
}
</script>
