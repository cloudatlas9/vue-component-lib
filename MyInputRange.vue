<template>
  <div class="relative w-full h-2" ref="sliderRef" @click.prevent="handleClick">
    <div class="absolute inset-0 h-1 mt-0.5 bg-gray-300 rounded-full"></div>
    <div
      class="absolute h-1 mt-0.5 rounded-full bg-amber-500/80"
      :style="{ width: `${((modelValue - min) / (max - min)) * 100}%` }"
    ></div>
    <div
      class="absolute top-0 left-0 h-2 rounded-full bg-transparent cursor-pointer"
      :style="{ width: `${((modelValue - min) / (max - min)) * 100}%` }"
    ></div>
    <div
      class="absolute top-1/2 transform -translate-x-1/2 -translate-y-1/2 w-4 h-4 bg-white rounded-full shadow-sm border border-gray-300 cursor-pointer"
      :style="{ left: `${((modelValue - min) / (max - min)) * 100}%` }"
      @mousedown="startDrag"
      @touchstart="startDrag"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps<{
  modelValue: number;
  min: number;
  max: number;
}>();

const emit = defineEmits(["update:modelValue", "input"]);

const sliderRef = ref<null | HTMLElement>(null);
const isDragging = ref(false);
const startX = ref(0);
const startValue = ref(0);

onMounted(() => {
  window.addEventListener("mousemove", handleDrag);
  window.addEventListener("touchmove", handleDrag);
  window.addEventListener("mouseup", stopDrag);
  window.addEventListener("touchend", stopDrag);
});

onBeforeUnmount(() => {
  window.removeEventListener("mousemove", handleDrag);
  window.removeEventListener("touchmove", handleDrag);
  window.removeEventListener("mouseup", stopDrag);
  window.removeEventListener("touchend", stopDrag);
});

function startDrag(event: MouseEvent | TouchEvent) {
  isDragging.value = true;
  startX.value = event instanceof MouseEvent ? event.clientX : event.touches[0].clientX;
  startValue.value = props.modelValue;
}

function handleDrag(event: MouseEvent | TouchEvent) {
  if (!isDragging.value || !sliderRef.value) return;

  const currentX = event instanceof MouseEvent ? event.clientX : event.touches[0].clientX;
  const rect = sliderRef.value.getBoundingClientRect();
  const sliderWidth = rect.width;

  const delta = currentX - startX.value;
  const newValue = Math.min(
    Math.max(startValue.value + (delta / sliderWidth) * (props.max - props.min), props.min),
    props.max,
  );

  emit("update:modelValue", newValue);
  emit("input", newValue);
}

function stopDrag() {
  isDragging.value = false;
}

function handleClick(event: MouseEvent) {
  const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
  const sliderWidth = rect.width;
  const sliderMin = rect.left;
  const mouseX = event.clientX;
  const newValue = Math.min(
    Math.max(((mouseX - sliderMin) / sliderWidth) * (props.max - props.min) + props.min, props.min),
    props.max,
  );
  emit("update:modelValue", newValue);
  emit("input", newValue);
}
</script>
