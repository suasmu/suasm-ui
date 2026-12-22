<script setup lang="ts">
// SUASM UI — GlassButton (shadcn style: copy it into your project and own it)
withDefaults(defineProps<{ disabled?: boolean }>(), { disabled: false })
</script>

<template>
  <button class="glass-button" :disabled="disabled">
    <slot />
  </button>
</template>

<style scoped>
.glass-button {
  padding: 10px 20px;
  border-radius: 999px;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 22%);
  backdrop-filter: blur(14px) saturate(1.6);
  -webkit-backdrop-filter: blur(14px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 65%), 0 8px 24px rgb(0 0 0 / 12%);
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  transition: transform .18s ease, background .18s ease;
}
.glass-button:hover { background: rgb(255 255 255 / 32%); }
.glass-button:active { transform: scale(.97); }
.glass-button:disabled { opacity: .45; cursor: not-allowed; }
</style>
