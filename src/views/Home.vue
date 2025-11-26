<script setup lang="ts">
import Aside from '@/components/Aside.vue'
import Content from '@/components/Content.vue'
</script>

<template>
  <div class="home">
    <Aside />
    <Content />
  </div>
</template>

<style scoped lang="scss">
.home {
  display: flex;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}
</style>
