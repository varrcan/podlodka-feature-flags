<template>
  <div
    v-if="shouldShow"
    class="last-click-indicator"
  />
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  at: number // Номер клика, на котором появится индикатор
}>()

const shouldShow = computed(() => {
  return $slidev.nav.clicks >= props.at
})
</script>

<style scoped>
.last-click-indicator {
  position: fixed;
  bottom: 10px;
  left: 10px;
  width: 4px;
  height: 4px;
  background-color: #000;
  border-radius: 2px;
  z-index: 1000;
  opacity: 0.8;
}
</style>

