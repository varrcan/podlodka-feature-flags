<script setup lang="ts">
import { computed } from 'vue';
import { handleBackground } from '../layoutHelper';

const props = defineProps({
  image: {
    type: String,
  },
  class: {
    type: String,
  },
  imageColClass: {
    type: String,
    default: 'my-14 mr-14'
  }
})

const style = computed(() => handleBackground(props.image))
</script>

<template>
  <div class="slidev-layout">
    <slot name="title" />
    <div class="grid grid-cols-3 w-full h-full">
      <div class="default image-right col-span-2" :class="props.class">
        <slot />
      </div>
      <div :class="props.imageColClass" :style="style"></div>
    </div>
  </div>
</template>
