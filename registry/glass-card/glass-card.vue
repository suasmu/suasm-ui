<script setup lang="ts">
// SUASM UI — GlassCard (shadcn style: copy it into your project and own it)
withDefaults(defineProps<{ padding?: string }>(), { padding: '20px' })
</script>

<template>
  <div class="glass-card" :style="{ padding }">
    <slot />
  </div>
</template>

<style scoped>
.glass-card {
  border-radius: 24px;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 18%);
  backdrop-filter: blur(18px) saturate(1.6);
  -webkit-backdrop-filter: blur(18px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 60%), 0 12px 32px rgb(0 0 0 / 14%);
}
</style>
