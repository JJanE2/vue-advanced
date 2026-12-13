<template>
  <div>
    user
  </div>
</template>

<script>
import { fetchUser } from '../api/index.js';

export default {
  created() {
    fetchUser('davideast')
  }
}
</script>

<style>

</style>
