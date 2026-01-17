# Vue Component Library

A collection of reusable Vue 3 components with Tailwind CSS styling.

## Components

| Component | Description |
|-----------|-------------|
| `MyButton` | Versatile button with variants, loading states, icons |
| `MyInput` | Text input with label, validation, icons |
| `MyTextArea` | Textarea with auto-resize option |
| `MyDropdown` | Select dropdown with search |
| `MyToggleSwitch` | Toggle switch component |
| `MyCheckbox` | Checkbox with label |
| `MyRadioGroup` | Radio button group |
| `MyRadioGroupSmall` | Compact radio group variant |
| `MyBaseModal` | Base modal wrapper |
| `MyDialogModal` | Dialog/confirmation modal |
| `MyFileUpload` | Drag & drop file upload |
| `MyTabsSelector` | Tab navigation |
| `MyLoadingIcon` | Animated loading spinner |
| `MyExplanationTooltip` | Info tooltip |
| `MyRangeSlider` | Range slider input |
| `MyStarRating` | Star rating component |

## Usage

```vue
<script setup>
import MyButton from './vue-base/MyButton.vue'
</script>

<template>
  <MyButton variant="primary" @click="handleClick">
    Click me
  </MyButton>
</template>
```

## Requirements

- Vue 3
- Tailwind CSS

---

Built with ❤️ by [HeyMetrix](https://heymetrix.com) — the all-in-one marketing analytics dashboard.
