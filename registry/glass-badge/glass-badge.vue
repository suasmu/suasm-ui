<script setup lang="ts">
// SUASM UI — GlassBadge (shadcn style: copy it into your project and own it)
</script>

<template>
  <span class="glass-badge"><slot /></span>
</template>

<style scoped>
.glass-badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 4px 12px; border-radius: 999px;
  border: 1px solid rgb(255 255 255 / 45%);
  background: rgb(255 255 255 / 22%);
  backdrop-filter: blur(12px) saturate(1.6);
  -webkit-backdrop-filter: blur(12px) saturate(1.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 65%), 0 4px 14px rgb(0 0 0 / 10%);
  font-size: 13px; font-weight: 600; line-height: 1.4;
}
</style>
