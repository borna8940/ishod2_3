<template>
    <q-page-container>
    <q-page>
     
    <q-input outlined v-model="ime" label="Ime" />

    <q-card class="my-card">
    <q-card-section>
      {{ ime.value() }}
    </q-card-section>
  </q-card>
    <q-btn color="white" text-color="black" label="Pozdrav" @click="pozdrav()" />
    </q-page>
  </q-page-container>
</template>

<script setup>
import {ref} from 'vue'
const ime=ref('')

function pozdrav() {
    ime=ime.value()
   
}
</script>