<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>🌦️ Prakiraan Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding" color="light">
      <ion-card>
        <ion-card-header>
          <ion-card-title>Data Suhu Per Jam</ion-card-title>
          <ion-card-subtitle>Sumber: Open-Meteo API</ion-card-subtitle>
        </ion-card-header>

        <!-- Indikator Loading saat mengambil data dari API -->
        <div v-if="isLoading" class="ion-text-center ion-padding">
          <ion-spinner name="crescent" color="primary"></ion-spinner>
          <p>Mengambil data cuaca...</p>
        </div>

        <!-- List data cuaca (Muncul setelah data selesai diambil) -->
        <ion-list v-else>
          <ion-item v-for="(item, index) in cuacaList" :key="index">
            <ion-label>
              <h2>{{ item.waktu }}</h2>
            </ion-label>
            <!-- Menampilkan suhu di sebelah kanan list -->
            <ion-note slot="end" color="primary" class="suhu-teks">
              {{ item.suhu }}°C
            </ion-note>
          </ion-item>
        </ion-list>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, 
  IonCard, IonCardHeader, IonCardTitle, IonCardSubtitle,
  IonList, IonItem, IonLabel, IonNote, IonSpinner
} from '@ionic/vue';

// Interface tipe data untuk TypeScript
interface Cuaca {
  waktu: string;
  suhu: number;
}

// State untuk menyimpan daftar cuaca dan status loading
const cuacaList = ref<Cuaca[]>([]);
const isLoading = ref<boolean>(true);

// Fungsi untuk mengambil data dari API Open-Meteo
const fetchCuaca = async () => {
  try {
    const url = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';
    const response = await fetch(url);
    const data = await response.json();
    
    // API memisahkan array time dan temperature_2m. 
    // Kita gabungkan agar mudah ditampilkan di HTML.
    const times = data.hourly.time;
    const temperatures = data.hourly.temperature_2m;
    
    // Ambil 24 jam pertama saja agar list tidak terlalu panjang (API mengirim 168 data / 7 hari)
    cuacaList.value = times.slice(0, 24).map((timeStr: string, index: number) => {
      
      // Memperbaiki format penulisan waktu agar lebih enak dibaca
      const dateObj = new Date(timeStr);
      const jam = dateObj.getHours().toString().padStart(2, '0');
      const menit = dateObj.getMinutes().toString().padStart(2, '0');
      const tanggal = dateObj.toLocaleDateString('id-ID', { day: 'numeric', month: 'short' });

      return {
        waktu: `${tanggal}, ${jam}:${menit}`,
        suhu: temperatures[index]
      };
    });
  } catch (error) {
    console.error('Gagal mengambil data:', error);
  } finally {
    isLoading.value = false;
  }
};

// lifecycle hook: Jalankan fetchCuaca saat aplikasi pertama kali dimuat
onMounted(() => {
  fetchCuaca();
});
</script>

<style scoped>
ion-content {
  --background: #f4f5f8;
}

.suhu-teks {
  font-size: 1.2rem;
  font-weight: bold;
}
</style>