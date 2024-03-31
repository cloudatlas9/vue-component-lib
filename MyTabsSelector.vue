<!-- TabsComponent.vue -->
<template>
  <div
    class="h-[2.5rem] min-h-[2.5rem] flex text-sm font-medium text-center text-gray-500 border-b border-gray-200 dark:text-gray-400 dark:border-gray-700"
  >
    <ul class="pt-1 flex flex-wrap">
      <li
        v-for="(tab, index) in tabs"
        :key="index"
        class="px-6 flex text-center items-center -mb-px border-b cursor-pointer"
        :class="[
          'rounded-t-lg',
          selectedTab === tab
            ? 'text-amber-600  border-amber-500'
            : '  hover:text-gray-600 hover:border-neutral-300 dark:hover:text-gray-300',
        ]"
        @click.prevent="selectTab(tab)"
      >
        <span class="flex items-center">
          <slot :name="`icon-${index}`" /> <span>{{ tab }}</span
          ><slot :name="`postfix-${index}`"
        /></span>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref, watch } from "vue";

// Props and Emits
const props = withDefaults(
  defineProps<{
    modelValue: string;
    tabs: string[];
  }>(),
  {
    tabs: () => [],
  },
);

const emit = defineEmits(["update:modelValue"]);

// Internal State
const selectedTab = ref(props.modelValue);

// Watch for external changes
watch(
  () => props.modelValue,
  (newVal) => {
    selectedTab.value = newVal;
  },
);

const selectTab = (index: string) => {
  selectedTab.value = index;
  emit("update:modelValue", selectedTab.value);
};

onMounted(() => {
  selectTab(props.tabs[0]);
});
</script>
