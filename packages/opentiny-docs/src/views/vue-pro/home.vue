<template>
  <div class="vue-pro-home">
    <TinyProHome />
  </div>
</template>

<script lang="ts" setup>
  import TinyProHome from '../../../../home/src/views/tiny-pro-home/index.vue';
</script>

<style lang="less">
  .vue-pro-home {
    min-height: calc(100vh - 60px);
    background: #fff;
  }
</style>
