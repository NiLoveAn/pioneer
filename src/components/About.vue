<script setup>

</script>

<template>
  <div class="about">
    <p id="about-text">О предприятии</p>

    <div class="texts">
      <p class="text">За 20 лет развития в структуре завода сформирован мощный производственный потенциал,
        научно-технический центр, испытательная лаборатория, современная база, учебный центр и широкая сеть региональных
        и международных представительств в Российской Федерации, Республике Беларусь, Узбекистане и Казахстане.
      </p>
      <p class="text">В номенклатуре выпускаемой НПП «ПИОНЕР» продукции найдется все, что необходимо для успешного
        решения задачи автоматизации технологических процессов на любом предприятии. Все средства измерения производства
        «ПИОНЕР» внесены в Государственный реестр СИ и имеют необходимые разрешительные документы.
      </p>
      <p class="text">Ежегодно НПП «ПИОНЕР» реализует несколько проектов по модернизации серийных и разработке новых
        приборов, призванные в наибольшей степени удовлетворять возрастающие требования наших заказчиков.
      </p>
    </div>

    <div class="images">
      <img src="../assets/img/about1.jpg" alt="Photo" class="img"/>
      <img src="../assets/img/about2.jpg" alt="Photo" class="img"/>
    </div>
  </div>
</template>

<style scoped>
.about {
  margin-top: 5%;
  width: 1180px;
  height: 602px;
  top: 921px;
  left: 130px;
}
#about-text {
  font: var(--font);
  font-size: 38px;
  font-weight: bold;
  margin: 1% auto;
}
.texts {
  margin: 2% auto;
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 20px 2%;
}
.text {
  width: 49%;
  font: var(--font);
  font-size: 15.2px;
}
.images {
  display: flex;
  justify-content: space-between;
}
.img {
  width: 580px;
  height: 280px;
  top: 1243px;
  left: 730px;
}
</style>