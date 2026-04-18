<script setup>
  const image = "https://plus.unsplash.com/premium_photo-1680667682187-52fd5e203efb?q=80&w=1332&auto"
  const title = "Dark Night Theme"
  const link = "https://unsplash.com/photos/a-view-of-a-city-skyline-at-dusk-DEKef3v8KJA"
</script>

<template>
  <img :src="image">
  <h3>{{title}}</h3>
  <a :href="link">Click to View City Skyline Image</a>
</template>

<style scoped>
  img{
    width:400px;
  }
</style>