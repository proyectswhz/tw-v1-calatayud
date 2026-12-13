<script setup>
defineProps({
  artistas: Array
})
</script>

<template>
  <section class="py-16 px-4 bg-gray-950 text-white">
    <div class="max-w-6xl mx-auto">
      <h2 class="text-3xl font-bold mb-8 text-center">Cartel</h2>
      <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
        <article v-for="artista in artistas" :key="artista.id" class="bg-gray-900 rounded-xl overflow-hidden transition duration-300 hover:scale-105">
          <img :src="artista.imagen" :alt="artista.nombre" class="w-full h-56 object-cover">
          <div class="p-4">
            <h3 class="text-xl font-semibold">{{ artista.nombre }}</h3>
            <p class="text-purple-300">{{ artista.genero }}</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
