<script setup>
  const images=[{
  image : "https://plus.unsplash.com/premium_photo-1680667682187-52fd5e203efb?q=80&w=1332&auto",
  title : "Dark Night Theme",
  link : "https://unsplash.com/photos/a-view-of-a-city-skyline-at-dusk-DEKef3v8KJA",
  }]
</script>

<template>
  <img :src="images[0].image">
  <h3>{{images[0].title}}</h3>
  <a :href="images[0].link">Click to View City Skyline Image</a>
</template>

<style scoped>
  img{
    width:400px;
  }
</style>