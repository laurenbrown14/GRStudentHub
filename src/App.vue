<script setup lang="ts">
import { ref, computed } from "vue";
</script>

<template>
  <main class="container">
    <h1>GR Student Hub</h1>
    <p>Your place to fill all things Grand Rapids.</p>
  </main>
</template>

<style lang="scss">
.container {
  max-width: 800px;
  margin: 0 auto;
  font-family: sans-serif;
  text-align: center;
  color: #2c3e50;

  h1 {
    color: #0032a0; /* Vue Green */
  }
}
</style>
