<script setup>

</script>

<template>
<footer id="footer">
  <div class="container">
    <nav class="nav-menu">
      <div class="nav-item">
        <a href="#" class="nav">Главная</a>
        <a href="#" class="nav">О предприятии</a>
        <a href="#" class="nav">Новости</a>
        <a href="#" class="nav">Продукция</a>
        <a href="#" class="nav">Услуги</a>
      </div>
      <div class="nav-item">
        <a href="#" class="nav">Поддержка</a>
        <a href="#" class="nav">География поставок</a>
        <a href="#" class="nav">Контакты</a>
      </div>
      <div class="nav-item">
        <a href="#" class="nav">Файлы</a>
        <a href="#" class="nav">Поддержка</a>
        <a href="#" class="nav">Политика конфиденциальности</a>
      </div>
    </nav>
  </div>
  <p id="annotate">1994 — 2025 ООО «ПИОНЕР»</p>
</footer>
</template>

<style scoped>
#footer {
  margin-top: 5%;
  width: 100%;
  height: 361px;
  background-color: var(--color-text);
}
.container {
  display: flex;
  justify-content: space-between;
  padding-left: 50%;
  padding-top: 4%;
  padding-bottom: 5%;
}
.nav-menu {
  display: flex;
  gap: 5%;
}
.nav-item {
  min-width: 35%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.nav {
  color: var(--color-primary-white);
  font: var(--font);
  font-size: 15px;
}
#annotate {
  padding: 1%;
  text-align: center;
  color: var(--color-primary-white);
}
</style>