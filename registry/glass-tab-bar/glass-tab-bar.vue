<script setup lang="ts">
// SUASM UI — GlassTabBar (shadcn style: copy it into your project and own it)
const model = defineModel<string>({ default: '' })
defineProps<{ tabs: { value: string; label: string }[] }>()
</script>

<template>
  <nav class="glass-tab-bar">
    <button
      v-for="tab in tabs" :key="tab.value"
      :class="{ active: model === tab.value }" @click="model = tab.value"
    >
      {{ tab.label }}
    </button>
  </nav>
</template>

<style scoped>
.glass-tab-bar {
  display: inline-flex; gap: 4px; padding: 6px; border-radius: 999px;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 20%);
  backdrop-filter: blur(18px) saturate(1.6);
  -webkit-backdrop-filter: blur(18px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 65%), 0 12px 32px rgb(0 0 0 / 16%);
}
.glass-tab-bar button {
  padding: 8px 18px; border: 0; border-radius: 999px; background: transparent;
  font: inherit; font-weight: 600; cursor: pointer; transition: background .2s ease;
}
.glass-tab-bar button.active { background: rgb(255 255 255 / 55%); box-shadow: 0 2px 10px rgb(0 0 0 / 12%); }
</style>
