<script setup>

</script>

<template>
  <div class="hero-main">
    <div class="hero-text">
      <p id="name">Российский завод силовых машин</p>
      <p id="text">научно-производственное предприятие, занимающееся разработкой и производством силовых машин.</p>
    </div>
    <div class="hero-image">
      <img src="../assets/img/hero-image.jpg" alt="" id="img"/>
    </div>
  </div>
</template>

<style scoped>
.hero-main{
  margin-top: 5%;
  width: 1180px;
  height: 616px;
  top: 32px;
  left: 130px;
}
.hero-text {
  display: flex;
}
#name {
  width: 580px;
  height: 144px;
  top: 225px;
  left: 130px;
  font: var(--font);
  font-size: 50px;
  font-weight: bold;
}
#text {
  width: 379px;
  height: 94px;
  top: 251px;
  left: 730px;
  font: var(--font);
  font-size: 16px;
  padding-top: 4%;
}
.hero-image {
  position: relative;
  z-index: 1;
}
#img {
  margin-top: 30px;
  width: 1180px;
  height: 440px;
  top: 401px;
  left: 130px;

}
</style>