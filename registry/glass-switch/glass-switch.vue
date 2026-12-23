<script setup lang="ts">
// SUASM UI — GlassSwitch (shadcn style: copy it into your project and own it)
const model = defineModel<boolean>({ default: false })
withDefaults(defineProps<{ disabled?: boolean }>(), { disabled: false })
</script>

<template>
  <button
    class="glass-switch" :class="{ on: model }" :disabled="disabled"
    role="switch" :aria-checked="model" @click="model = !model"
  >
    <span class="thumb" />
  </button>
</template>

<style scoped>
.glass-switch {
  width: 56px; height: 32px; padding: 3px; border-radius: 999px; cursor: pointer;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 22%);
  backdrop-filter: blur(14px) saturate(1.6);
  -webkit-backdrop-filter: blur(14px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 60%), 0 6px 18px rgb(0 0 0 / 12%);
  transition: background .25s ease;
}
.glass-switch.on { background: rgb(52 199 89 / 55%); }
.glass-switch:disabled { opacity: .45; cursor: not-allowed; }
.thumb {
  display: block; width: 24px; height: 24px; border-radius: 50%;
  background: rgb(255 255 255 / 85%);
  box-shadow: inset 0 1px 0 #fff, 0 2px 8px rgb(0 0 0 / 25%);
  transition: transform .25s cubic-bezier(.34, 1.4, .64, 1);
}
.glass-switch.on .thumb { transform: translateX(24px); }
</style>
