<script setup>
import product1 from '../assets/img/product1.png'
import product2 from '../assets/img/product2.png'
import product3 from '../assets/img/product3.png'
import product4 from '../assets/img/product4.png'
import product5 from '../assets/img/product5.png'
import product6 from '../assets/img/product6.png'

import Card from "@/components/Card.vue";
</script>

<template>
  <div class="products">
    <p id="products-text">Продукция</p>
    <div id="products-list">
      <Card
          :image="product1"
          :title="'Сигнализатор уровня'"
      />
      <Card
          :image="product2"
          :title="'Датчики давления'"
      />
      <Card
          :image="product3"
          :title="'ПИД-регуляторы'"
      />
      <Card
          :image="product4"
          :title="'Калибратор давления'"
      />
      <Card
          :image="product5"
          :title="'Корректор расхода газа'"
      />
      <Card
          :image="product6"
          :title="'Манометры'"
      />
    </div>
  </div>
</template>

<style scoped>
.products {
  margin-top: 5%;
}
#products-text {
  font: var(--font);
  font-size: 38px;
  font-weight: bold;
  margin: 1% auto;
}
#products-list {
  margin-top: 2%;
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 30px 1%;
}
</style>