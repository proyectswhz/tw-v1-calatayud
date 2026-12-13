<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  fechaObjetivo: {
    type: String,
    required: true
  }
})

const dias = ref(0)
const horas = ref(0)
const minutos = ref(0)
const segundos = ref(0)

let intervalo = null

const calcularTiempo = () => {
  const ahora = new Date().getTime()
  const objetivo = new Date(props.fechaObjetivo).getTime()
  const diferencia = objetivo - ahora

  if (diferencia <= 0) {
    dias.value = 0
    horas.value = 0
    minutos.value = 0
    segundos.value = 0
    return
  }

  dias.value = Math.floor(diferencia / (1000 * 60 * 60 * 24))
  horas.value = Math.floor((diferencia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
  minutos.value = Math.floor((diferencia % (1000 * 60 * 60)) / (1000 * 60))
  segundos.value = Math.floor((diferencia % (1000 * 60)) / 1000)
}

onMounted(() => {
  calcularTiempo()
  intervalo = setInterval(calcularTiempo, 1000)
})

onUnmounted(() => {
  clearInterval(intervalo)
})
</script>

<template>
  <section class="py-14 px-4 bg-black text-white text-center">
    <h2 class="text-2xl md:text-3xl font-bold mb-8">Cuenta atrás para el festival</h2>

    <div class="max-w-4xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-4">
      <div class="bg-gray-900 rounded-xl p-6">
        <p class="text-4xl font-bold text-purple-400">{{ dias }}</p>
        <p class="text-gray-300 mt-2">Días</p>
      </div>
      <div class="bg-gray-900 rounded-xl p-6">
        <p class="text-4xl font-bold text-purple-400">{{ horas }}</p>
        <p class="text-gray-300 mt-2">Horas</p>
      </div>
      <div class="bg-gray-900 rounded-xl p-6">
        <p class="text-4xl font-bold text-purple-400">{{ minutos }}</p>
        <p class="text-gray-300 mt-2">Minutos</p>
      </div>
      <div class="bg-gray-900 rounded-xl p-6">
        <p class="text-4xl font-bold text-purple-400">{{ segundos }}</p>
        <p class="text-gray-300 mt-2">Segundos</p>
      </div>
    </div>
  </section>
</template>
