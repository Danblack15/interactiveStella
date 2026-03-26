<template>
  <div class="app">
    <VideoPage />
  </div>
</template>

<script setup lang="ts">
import VideoPage from '@/components/VideoPage.vue'
</script>

<style>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

body {
  font-family: sans-serif;
  /* overflow: hidden; */
}

.app {
  width: 100vw;
  height: 100dvh;
  background: white;
  /* overflow: hidden; */
}
</style>
