<script setup>
defineProps({
  programacion: Array
})
</script>

<template>
  <section class="py-16 px-4 bg-gray-900 text-white">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-3xl font-bold mb-8 text-center">Programación</h2>
      <div class="grid gap-6 md:grid-cols-2">
        <div v-for="dia in programacion" :key="dia.dia" class="bg-gray-800 rounded-xl p-6">
          <h3 class="text-xl font-bold text-purple-300 mb-4">{{ dia.dia }} - {{ dia.fecha }}</h3>
          <ul class="space-y-3">
            <li v-for="evento in dia.eventos" :key="evento.id" class="flex gap-4 border-b border-gray-700 pb-2">
              <span class="font-semibold text-gray-300 w-16">{{ evento.hora }}</span>
              <div>
                <p class="font-medium">{{ evento.nombre }}</p>
                <p class="text-sm text-gray-400">{{ evento.escenario }}</p>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>
