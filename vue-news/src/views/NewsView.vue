<template>
  <div>
    news
  </div>
</template>

<script>
import { fetchNews } from '../api/index.js';

export default {
  created() {
    fetchNews()
  }
}
</script>

<style>

</style>
