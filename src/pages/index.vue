<template>
  <!-- Conteneur principal pour structurer la disposition de la page -->
  <v-container>
    <!--
    Titre de la page
      * text-h3 applique le style titre de niveau 3
      * text-center permet de centrer le texte
      * my-6 ajoute une marge verticale de 6 unités
    -->
    <h1 class="text-h3 text-center my-6">
      Pokédex
    </h1>

    <!-- Chargement (skeleton) -->
    <v-row v-if="loading">
      <v-col
        v-for="n in 8"
        :key="n"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-skeleton-loader type="image, heading, text" />
      </v-col>
    </v-row>

    <!-- Erreur -->
    <v-alert
      v-else-if="error"
      type="error"
      class="my-4"
    >
      {{ error }}
    </v-alert>
    <!-- TODO: Afficher les Pokémon ici -->
    <v-row>
      <v-col
        v-for="pokemon in pokemons"
        :key="pokemon.id"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-card :to="`/pokemon/${pokemon.id}`">
          <v-img
            :src="getImageUrl(pokemon.img)"
            :alt="pokemon.name"
            height="200"
            cover
          />
          <v-card-title>
            {{ pokemon.name }}
          </v-card-title>
          <v-card-subtitle>
            Niveau {{ pokemon.level }}
          </v-card-subtitle>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
// Vos scripts ou imports ici
import {getImageUrl} from "@/utils/imageUrl";

const pokemons = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:3535/pokemons')
    pokemons.value = await response.json()
  } catch (e) {
    error.value = `Impossible de charger les pokemons : ${e.message}`
  } finally {
    loading.value = false
  }
})
</script>
