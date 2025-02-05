<!-- TabsComponent.vue -->
<template>
  <div
    class="min-h-[2.5rem] flex text-sm font-medium text-center border-b text-gray-500 dark:text-gray-400 dark:border-gray-700"
  >
    <ul class="pt-1 flex flex-wrap">
      <li
        v-for="(tab, index) in tabs"
        :key="index"
        class="px-6 flex text-center items-center -mb-px"
        :class="[
          'rounded-t-lg',
          selectedTab === tab ? 'border-b' : 'hover:text-gray-600 hover:border-neutral-300 dark:hover:text-gray-300',
          disabledTabs.includes(tab) ? 'opacity-50 cursor-not-allowed' : 'cursor-pointer',
        ]"
        :style="
          selectedTab === tab
            ? {
                color: color,
                borderColor: color,
              }
            : {}
        "
        @click.prevent="!disabledTabs.includes(tab) && selectTab(tab)"
      >
        <span class="flex items-center">
          <slot :name="`icon-${index}`" /> <span>{{ noTabsLabels ? "" : tab }}</span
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
    noTabsLabels?: boolean;
    color?: string;
    disabledTabs?: string[];
  }>(),
  {
    tabs: () => [],
    noTabsLabels: false,
    color: "#f59e0b",
    disabledTabs: () => [],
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
