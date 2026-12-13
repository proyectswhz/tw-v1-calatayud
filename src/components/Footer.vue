<script setup>
defineProps({
  redes: Array
})
</script>

<template>
  <footer class="py-8 px-4 bg-black text-white border-t border-gray-800">
    <div class="max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-4">
      <p class="text-gray-400">© 2026 CalataFest. Todos los derechos reservados.</p>
      <div class="flex gap-4">
        <a
          v-for="red in redes"
          :key="red.id"
          :href="red.url"
          class="text-gray-300 hover:text-white transition duration-200 focus:outline-none focus:ring-2 focus:ring-purple-400 rounded"
        >
          {{ red.nombre }}
        </a>
      </div>
    </div>
  </footer>
</template>
