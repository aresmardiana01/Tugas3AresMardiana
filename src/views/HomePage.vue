
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Crypto Viewer</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <ion-button expand="block" @click="refreshData">
        Refresh
      </ion-button>

      <ion-list>
        <CryptoListItem
        v-for="coin in coins"
        :key="coin.id"
        :crypto="coin"
        />
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import{
  IonPage, IonHeader, IonToolbar, IonTitle, 
  IonContent, IonButton, IonList
} from '@ionic/vue';
import CryptoListItem from '@/components/CrypoListItem.vue';

export default defineComponent({
  name: 'HomePage',
  components: {
    IonPage, IonHeader, IonToolbar, IonTitle, 
    IonContent, IonButton, IonList, CryptoListItem
  },
  data() {
      return { 
        coins: [] as any []
      };
  },
  mounted() {
    this.refreshData();
  },

  methods:{
    refreshData(){
      this.axios
      .get('https://api.coinlore.net/api/tickers/')
      .then((res: any)=>{
        this.coins = res.data.data;
      })
      .catch((err: any) => {
        console.error("Gagal mengambil data:", err)
      });
    }
  }
})

</script>
