<script setup>
defineProps({
  entradas: Array
})
</script>

<template>
  <section class="py-16 px-4 bg-gray-950 text-white">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-3xl font-bold mb-8 text-center">Entradas</h2>
      <div class="grid gap-6 md:grid-cols-3">
        <article
          v-for="entrada in entradas"
          :key="entrada.id"
          class="rounded-xl p-6 border"
          :class="entrada.recomendada ? 'border-purple-500 bg-purple-950 scale-105' : 'border-gray-700 bg-gray-900'"
        >
          <p v-if="entrada.recomendada" class="text-sm font-semibold text-purple-300 mb-2">Recomendada</p>
          <h3 class="text-2xl font-bold mb-2">{{ entrada.nombre }}</h3>
          <p class="text-3xl font-bold mb-4">{{ entrada.precio }} €</p>
          <ul class="space-y-2 mb-6">
            <li v-for="beneficio in entrada.beneficios" :key="beneficio" class="text-gray-300">
              • {{ beneficio }}
            </li>
          </ul>
          <button class="w-full rounded-lg py-2 font-medium transition duration-200 hover:opacity-90 focus:outline-none focus:ring-2 focus:ring-purple-400"
            :class="entrada.recomendada ? 'bg-purple-500 text-white' : 'bg-white text-black'">
            Comprar
          </button>
        </article>
      </div>
    </div>
  </section>
</template>
