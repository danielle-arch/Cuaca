<template>
  <ion-page>
    <ion-header class="ion-no-border">
      <ion-toolbar class="custom-toolbar">
        <ion-title class="app-title">Cuaca App ⛅</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="dark-content">
      <!-- Loading -->
      <div v-if="isLoading" class="status-box">
        <ion-spinner name="crescent" color="secondary"></ion-spinner>
        <p>Mengambil data cuaca...</p>
      </div>

      <!-- Error -->
      <div v-else-if="errorMsg" class="status-box">
        <p>{{ errorMsg }}</p>
      </div>

      <!-- Konten Utama -->
      <div v-else class="wrapper">
        <!-- Judul Lokasi -->
        <div class="lokasi-header">
          <h1>Jakarta, Indonesia</h1>
          <p>Informasi cuaca terkini</p>
        </div>

        <!-- Kartu Suhu Utama -->
        <div class="hero-card" v-if="cuacaSaatIni">
          <div class="hero-suhu">{{ Math.round(cuacaSaatIni.suhu) }}°C</div>
          <div class="hero-kondisi">
            {{ cuacaSaatIni.kondisi }} {{ cuacaSaatIni.ikon }}
          </div>
          <div class="hero-lokasi">Jakarta, Indonesia</div>
        </div>

        <!-- Bagian Informasi Cuaca (2 Kolom) -->
        <h2 class="section-title">Informasi Cuaca</h2>
        <div class="info-grid" v-if="cuacaSaatIni">
          <div class="info-card">
            <div class="info-icon">💧</div>
            <div class="info-label">Kelembapan</div>
            <div class="info-value">{{ cuacaSaatIni.kelembapan }}%</div>
          </div>

          <div class="info-card">
            <div class="info-icon">💨</div>
            <div class="info-label">Kecepatan Angin</div>
            <div class="info-value">{{ cuacaSaatIni.kecepatanAngin }} km/jam</div>
          </div>
        </div>

        <!-- Bagian Prakiraan Per Jam -->
        <h2 class="section-title">Prakiraan Per Jam</h2>
        <div class="hourly-card">
          <div
            v-for="(item, index) in cuacaPerJam"
            :key="index"
            class="hourly-row"
          >
            <span class="hourly-time">{{ item.jam }}</span>
            <span class="hourly-temp">{{ item.suhu }}°C</span>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonSpinner
} from '@ionic/vue';

interface CuacaSaatIni {
  suhu: number;
  kelembapan: number;
  kecepatanAngin: number;
  kondisi: string;
  ikon: string;
}

interface CuacaPerJam {
  jam: string;
  suhu: number;
}

const cuacaSaatIni = ref<CuacaSaatIni | null>(null);
const cuacaPerJam = ref<CuacaPerJam[]>([]);
const isLoading = ref<boolean>(true);
const errorMsg = ref<string>('');

// Pemetaan WMO Weather Code dari Open-Meteo ke teks & emoji
const getInfoCuaca = (code: number): { kondisi: string; ikon: string } => {
  if (code === 0) return { kondisi: 'Cerah', ikon: '☀️' };
  if (code === 1 || code === 2) return { kondisi: 'Cerah Berawan', ikon: '⛅' };
  if (code === 3) return { kondisi: 'Berawan', ikon: '☁️' };
  if (code === 45 || code === 48) return { kondisi: 'Berkabut', ikon: '🌫️' };
  if (code >= 51 && code <= 57) return { kondisi: 'Gerimis', ikon: '🌦️' };
  if ((code >= 61 && code <= 67) || (code >= 80 && code <= 82)) {
    return { kondisi: 'Hujan', ikon: '🌧️' };
  }
  if (code >= 95 && code <= 99) return { kondisi: 'Hujan Petir', ikon: '⛈️' };
  return { kondisi: 'Berawan', ikon: '⛅' };
};

const fetchCuaca = async () => {
  try {
    const url =
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&hourly=temperature_2m&timezone=auto';

    const response = await fetch(url);
    if (!response.ok) throw new Error('Gagal terhubung ke server API');
    const data = await response.json();

    // Data cuaca saat ini
    const info = getInfoCuaca(data.current.weather_code);
    cuacaSaatIni.value = {
      suhu: data.current.temperature_2m,
      kelembapan: data.current.relative_humidity_2m,
      kecepatanAngin: data.current.wind_speed_10m,
      kondisi: info.kondisi,
      ikon: info.ikon
    };

    // Data prakiraan per jam dimulai dari jam sekarang (24 jam ke depan)
    const times: string[] = data.hourly.time;
    const temperatures: number[] = data.hourly.temperature_2m;
    const currentHourPrefix = data.current.time.slice(0, 13);
    const foundIndex = times.findIndex((t) => t.startsWith(currentHourPrefix));
    const startIndex = foundIndex >= 0 ? foundIndex : 0;

    cuacaPerJam.value = times
      .slice(startIndex, startIndex + 24)
      .map((timeStr, idx) => ({
        jam: timeStr.slice(11, 16),
        suhu: temperatures[startIndex + idx]
      }));
  } catch (error) {
    console.error('Gagal mengambil data:', error);
    errorMsg.value = 'Gagal memuat data cuaca. Periksa koneksi internet.';
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchCuaca();
});
</script>

<style scoped>
.custom-toolbar {
  --background: #344d73;
  --color: #ffffff;
}

.app-title {
  font-weight: 700;
  font-size: 1.25rem;
}

.dark-content {
  --background: #121212;
  --color: #ffffff;
}

.status-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 70vh;
  color: #b0b0b0;
}

.wrapper {
  padding: 20px 18px 36px;
}

.lokasi-header {
  text-align: center;
  margin-bottom: 20px;
}

.lokasi-header h1 {
  font-size: 1.6rem;
  font-weight: 700;
  margin: 0 0 6px;
  color: #ffffff;
}

.lokasi-header p {
  font-size: 0.95rem;
  margin: 0;
  color: #9e9e9e;
}

.hero-card {
  background: linear-gradient(135deg, #2196a6, #1d8898);
  border-radius: 20px;
  padding: 36px 20px;
  text-align: center;
  margin-bottom: 24px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
}

.hero-suhu {
  font-size: 4rem;
  font-weight: 800;
  line-height: 1.1;
  color: #ffffff;
}

.hero-kondisi {
  font-size: 1.15rem;
  font-weight: 500;
  margin-top: 12px;
  color: #f0f9fa;
}

.hero-lokasi {
  font-size: 0.9rem;
  margin-top: 4px;
  color: #d6eff2;
}

.section-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin: 0 0 12px;
  color: #ffffff;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 24px;
}

.info-card {
  background: #1e1e1e;
  border: 1px solid #2b2b2b;
  border-radius: 12px;
  padding: 16px 12px;
  text-align: center;
}

.info-icon {
  font-size: 1.5rem;
  margin-bottom: 6px;
}

.info-label {
  font-size: 0.85rem;
  color: #9e9e9e;
  margin-bottom: 6px;
}

.info-value {
  font-size: 1rem;
  font-weight: 700;
  color: #e0e0e0;
}

.hourly-card {
  background: #1c1c1c;
  border: 1px solid #2a2a2a;
  border-radius: 14px;
  padding: 4px 16px;
}

.hourly-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 4px;
  border-bottom: 1px solid #303030;
}

.hourly-row:last-child {
  border-bottom: none;
}

.hourly-time {
  font-size: 0.95rem;
  color: #9e9e9e;
}

.hourly-temp {
  font-size: 1rem;
  font-weight: 700;
  color: #e0e0e0;
}
</style>