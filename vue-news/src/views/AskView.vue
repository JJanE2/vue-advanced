<template>
  <div>
    ask
  </div>
</template>

<script>
import { fetchAsk } from '../api/index.js';

export default {
  created() {
    fetchAsk()
  }
}
</script>

<style>

</style>
