<script setup lang="ts">
import { computed } from 'vue';
import { handleBackground } from '../layoutHelper';

const props = defineProps({
  background: {
    default: '',
  },
})

const style = computed(() => handleBackground(props.background, true))
</script>

<template>
  <div class="slidev-layout section w-full h-full grid" :style="style">
    <div class="mx-auto mt-25 text-center stub">
      <slot />
    </div>
  </div>
</template>
