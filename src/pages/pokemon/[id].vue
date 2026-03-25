<template>
  <v-container>
    <v-btn
      variant="text"
      prepend-icon="mdi-arrow-left"
      class="mb-4"
      @click="$router.back()"
    >
      Retour
    </v-btn>

    <v-alert
      v-if="!infos"
      type="error"
      variant="tonal"
    >
      Pokémon non trouvé.
    </v-alert>

    <v-card
      v-else
      max-width="800"
      class="mx-auto"
    >
      <v-img
        :src="getImageUrl(infos.img)"
        :alt="infos.name"
        height="300"
        cover
      />

      <v-card-title class="text-h4">
        {{ infos.name }}
      </v-card-title>

      <v-card-subtitle>
        Niveau {{ infos.level }}
      </v-card-subtitle>

      <v-card-text>
        <p
          v-if="infos.description"
          class="text-body-1 mb-4"
        >
          {{ infos.description }}
        </p>
      </v-card-text>
    </v-card>
  </v-container>
</template>

<script setup>
import {getImageUrl} from "@/utils/imageUrl";

const pokemonInfos = ref([])
const route = useRoute()

const infos = computed(() => {
  return pokemonInfos.value.find(p => p.id === route.params.id)
})

onMounted(async () => {
  const response = await fetch('http://localhost:3535/pokemons')
  pokemonInfos.value = await response.json()
})
</script>

<style scoped>

</style>
