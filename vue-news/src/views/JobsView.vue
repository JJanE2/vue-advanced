<template>
  <div>
    jobs
  </div>
</template>

<script>
import { fetchJobs } from '../api/index.js';

export default {
  created() {
    fetchJobs()
  }
}
</script>

<style>

</style>
