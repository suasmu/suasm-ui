# SUASM UI

Liquid Glass components in the shadcn style: copy the component into your project, own the code. No package to install, no lock-in — each component is a single Vue 3 file with scoped styles.

Live demos: [suasm.com](https://suasm.com) · Full library: [LiquidGlass-SUASM](https://github.com/suasmu/LiquidGlass-SUASM) · More resources: [awesome-liquid-glass](https://github.com/suasmu/awesome-liquid-glass)

## Components

- `glass-button` — a glass button with refraction, highlight, and press feedback.
- `glass-card` — a frosted glass surface for grouping content over colorful backdrops.
- `glass-switch` — an iOS-style toggle with a springy glass thumb, `v-model` ready.
- `glass-badge` — a small glass pill for labels and status.
- `glass-input` — a pill-shaped glass text field with `v-model`.
- `glass-tab-bar` — a floating glass tab bar with an active pill.

More components land here as they are ported from the SUASM playground.

## Usage

Copy the component file into your Vue 3 project:

```vue
<script setup>
import GlassButton from './glass-button.vue'
import GlassCard from './glass-card.vue'
import GlassSwitch from './glass-switch.vue'
import { ref } from 'vue'

const on = ref(true)
</script>

<template>
  <GlassCard>
    <GlassSwitch v-model="on" />
    <GlassButton>Click me</GlassButton>
  </GlassCard>
</template>
```

Place components over a colored or photographic backdrop so the refraction and highlights are visible. For the full 26-component library with WebGL refraction, use [LiquidGlass-SUASM](https://github.com/suasmu/LiquidGlass-SUASM).

## License

MIT. Liquid Glass engine by TuDouPn and Bilal Abdullah Gürşen; see the flagship repository for notices.
