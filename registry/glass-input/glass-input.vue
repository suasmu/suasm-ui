<script setup lang="ts">
// SUASM UI — GlassInput (shadcn style: copy it into your project and own it)
const model = defineModel<string>({ default: '' })
withDefaults(defineProps<{ placeholder?: string; type?: string }>(), { placeholder: '', type: 'text' })
</script>

<template>
  <input v-model="model" class="glass-input" :type="type" :placeholder="placeholder">
</template>

<style scoped>
.glass-input {
  width: 100%; padding: 12px 18px; border-radius: 999px; font: inherit; outline: none;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 18%);
  backdrop-filter: blur(14px) saturate(1.6);
  -webkit-backdrop-filter: blur(14px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 60%), 0 8px 24px rgb(0 0 0 / 10%);
}
.glass-input:focus { background: rgb(255 255 255 / 30%); }
</style>
