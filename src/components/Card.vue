<script setup>
defineProps({
  image: String,
  title: String
})
</script>

<template>
  <div class="card">
    <img :src="`${image}`" alt="Photo" id="card-img"/>
    <p id="name">{{ title }}</p>
    <a href="#" id="about">Подробнее > </a>
  </div>
</template>

<style scoped>
.card {
  padding: 2%;
  background-color: var(--color-bg-card);
  width: 380px;
  height: 435px;
  top: 1693px;
  left: 130px;
}
#card-img {
  width: 200px;
  height: 194px;
}
#name {
  margin-top: 35%;
  font: var(--font);
  font-weight: bold;
  font-size: 25px;
  color: var(--color-text);
}
#about {
  font: var(--font);
  font-size: 18px;
  color: var(--color-text-blue);
}
</style>