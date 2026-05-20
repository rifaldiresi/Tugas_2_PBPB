<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title class="title-colored">Data Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding page-bg">

      <div class="card">
        <h2 class="title">Prakiraan Suhu per Jam</h2>

        <ion-grid>
          <ion-row class="header-row">
            <ion-col size="6"><strong>Waktu</strong></ion-col>
            <ion-col size="6"><strong>Suhu (°C)</strong></ion-col>
          </ion-row>

          <ion-row
            v-for="(item, index) in weatherData"
            :key="index"
            class="data-row"
          >
            <ion-col size="6">{{ item.time }}</ion-col>
            <ion-col size="6">{{ item.temp }}</ion-col>
          </ion-row>
        </ion-grid>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted } from "vue";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonGrid,
  IonRow,
  IonCol
} from "@ionic/vue";

const weatherData = ref([]);

onMounted(async () => {
  const url =
    "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

  const response = await fetch(url);
  const data = await response.json();

  const times = data.hourly.time;
  const temps = data.hourly.temperature_2m;

  weatherData.value = times.map((t, i) => ({
    time: t,
    temp: temps[i]
  }));
});
</script>

<style scoped>
/* Teks Header */
.title-colored {
  color: #091301;
  font-weight: 700;
  font-size: 22px;
  letter-spacing: 0.5px;
}

/* Background halaman */
.page-bg {
  background: #d6440b;
}

/* Card container */
.card {
  background: rgb(221, 228, 219);
  padding: 20px;
  border-radius: 14px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  margin-top: 20px;
}

/* Judul */
.title {
  text-align: center;
  color: #b30808;
  margin-bottom: 16px;
  font-weight: 600;
}

/* Header tabel */
.header-row {
  background: #548805;
  color: rgb(244, 247, 249);
  border-radius: 8px;
  padding: 10px 0;
  margin-bottom: 6px;
}

/* Baris data */
.data-row {
  background: rgb(12, 65, 139);
  padding: 8px 0;
  border-bottom: 1px solid #cbe11e;
  transition: 0.2s;
}

/* Hover effect */
.data-row:hover {
  background: #6ebee8;
}
</style>
