<script setup>

</script>

<template>
  <header class="header">
    <div class="header-top">
      <div class="icon-pioneer">
        <img src="../assets/icons/logo.svg" alt="Logo">
      </div>
      <div class="question">
        <p class="nav">По вопросам и предложениям</p>
        <a href="#" class="nav-link" id="question">pionerrr@example.com</a>
      </div>
      <div class="consult">
        <p class="nav">Для консультаций</p>
        <a href="#" class="nav-link" id="consult">+7(495)987-65-43</a>
      </div>
    </div>
    <div class="navigate">
    <nav class="nav-menu">
      <a href="#" class="nav">Главная</a>
      <a href="#" class="nav">О предприятии</a>
      <a href="#" class="nav">Новости</a>
      <a href="#" class="nav">Продукция</a>
      <a href="#" class="nav">Услуги</a>
      <a href="#" class="nav">Поддержка</a>
      <a href="#" class="nav">География поставок</a>
      <a href="#" class="nav">Контакты</a>
    </nav>
    <div class="call">
      <img src="../assets/icons/call.svg" alt="Call">
      <a href="#" class="nav-link" id="caller-me">Перезвоните мне</a>
    </div>
    </div>
  </header>
</template>

<style scoped>
.header {
  width: 1180px;
  height: 113px;
  top: 32px;
  left: 130px;
}
.icon-pioneer {
  margin-right: 45%;
}
.icon-pioneer img {
  max-width: 100%;
  height: auto;
}
.header-top {
  display: flex;
  justify-content: space-between;
  padding-bottom: 2%;
  margin-bottom: 1%;
  border-bottom: 1px solid var(--color-line-header);
}

.navigate {
  display: flex;
  justify-content: space-between;
}
.nav {
  color: var(--color-text);
  font: var(--font);
  font-size: 14px;
  margin-left: 4%;
}
.question {
  margin: 0 auto;
}
.nav-link {
  font: var(--font);
  color: var(--color-text-blue)
}
.nav-menu {
  width: 951px;
  height: 19px;
  top: 126px;
  left: 130px;
}
#question {
  text-decoration: underline;
  font-weight: bold;
  font-size: 20px;
}
#consult {
  font-weight: bold;
  font-size: 20px;
}
#caller-me {
  text-transform: uppercase;
}
.consult {
  display: grid;
}
.question {
  display: grid;
}
</style>