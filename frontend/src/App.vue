<template>
  <div id="app">
    <h1>Vue Frontend</h1>
    <p>Connected to Spring Boot API</p>
    <button @click="fetchData">Load Data</button>
    <div v-if="data">{{ data }}</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const data = ref(null)

const fetchData = async () => {
  try {
    const response = await fetch('/api/hello')
    data.value = await response.text()
  } catch (error) {
    console.error('Error:', error)
  }
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 50px;
}
button {
  padding: 10px 20px;
  font-size: 16px;
  cursor: pointer;
}
</style>
