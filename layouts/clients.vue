<script setup lang="ts">
import { computed } from 'vue';
import { handleBackground } from '../layoutHelper';

const props = defineProps({
  background: {
    default: '',
  },
  color: {
    default: '#000000',
  },
})

const style = computed(() => handleBackground(props.background, false))
</script>

<template>
  <div class="slidev-layout cover" :style="style">
    <div class="" :style="{ color: props.color }">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.slidev-layout :deep(h2) {
  font-size: 2.2rem;
}
</style>