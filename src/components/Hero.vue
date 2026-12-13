<script setup>
defineProps({
  festival: Object
})
</script>

<template>
  <section class="min-h-screen bg-gradient-to-br from-purple-900 via-indigo-900 to-black flex items-center justify-center text-center px-4">
    <div>
      <p class="uppercase tracking-widest text-purple-300 mb-4">Festival de música</p>
      <h1 class="text-5xl md:text-7xl font-bold mb-4">{{ festival.nombre }}</h1>
      <p class="text-xl text-gray-300">{{ festival.fechasTexto }}</p>
    </div>
  </section>
</template>
