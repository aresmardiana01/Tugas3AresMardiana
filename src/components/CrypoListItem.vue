<template>
    <ion-item>
        <ion-label>
            <h2>#{{ crypto.rank }} - {{ crypto.name }} ({{ crypto.symbol }})</h2>
            <p>USD {{ crypto.price_usd }}</p>
        </ion-label>
    </ion-item>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import { IonItem,IonLabel } from '@ionic/vue';

export default defineComponent({
    name: 'CryptoListItem',
    components: { IonItem,IonLabel },
    props: { crypto: { type: Object,required: true } }
});

</script>