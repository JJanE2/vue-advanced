<template>
  <div>
    item
  </div>
</template>

<script>
import { fetchItem } from '../api/index.js';

export default {
  created() {
    fetchItem(1)
  }
}
</script>

<style>

</style>
