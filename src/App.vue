<script setup>
import Hero from './components/Hero.vue'
import Countdown from './components/Countdown.vue'
import Lineup from './components/Lineup.vue'
import Schedule from './components/Schedule.vue'
import Tickets from './components/Tickets.vue'
import Footer from './components/Footer.vue'

const festival = {
  nombre: 'CalataFest 2026',
  fechasTexto: '15 - 16 de agosto de 2026 · Calatayud',
  fechaObjetivo: '2026-08-15T18:00:00'
}

const artistas = [
  { id: 1, nombre: 'Luna Eléctrica', genero: 'Pop / Electrónica', imagen: 'https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3?w=800&h=600&fit=crop' },
  { id: 2, nombre: 'The Midnight', genero: 'Indie Rock', imagen: 'https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?w=800&h=600&fit=crop' },
  { id: 3, nombre: 'DJ Norte', genero: 'Techno', imagen: 'https://images.unsplash.com/photo-1571266028243-e4733b0f0bb1?w=800&h=600&fit=crop' },
  { id: 4, nombre: 'Aria', genero: 'R&B', imagen: 'https://images.unsplash.com/photo-1516280440614-37939bbacd81?w=800&h=600&fit=crop' },
  { id: 5, nombre: 'Los Barrancos', genero: 'Rock alternativo', imagen: 'https://images.unsplash.com/photo-1524368535928-5b5e00ddc76b?w=800&h=600&fit=crop' },
  { id: 6, nombre: 'Nerea Beats', genero: 'Hip Hop', imagen: 'https://images.unsplash.com/photo-1501386761578-eac5c94b800a?w=800&h=600&fit=crop' }
]

const programacion = [
  {
    dia: 'Viernes',
    fecha: '15 agosto',
    eventos: [
      { id: 1, hora: '18:00', nombre: 'Apertura de puertas', escenario: 'Escenario Principal' },
      { id: 2, hora: '19:00', nombre: 'Nerea Beats', escenario: 'Escenario Urbano' },
      { id: 3, hora: '21:00', nombre: 'Luna Eléctrica', escenario: 'Escenario Principal' },
      { id: 4, hora: '23:00', nombre: 'DJ Norte', escenario: 'Escenario Electrónico' }
    ]
  },
  {
    dia: 'Sábado',
    fecha: '16 agosto',
    eventos: [
      { id: 5, hora: '18:00', nombre: 'Apertura de puertas', escenario: 'Escenario Principal' },
      { id: 6, hora: '19:30', nombre: 'Aria', escenario: 'Escenario Principal' },
      { id: 7, hora: '21:30', nombre: 'Los Barrancos', escenario: 'Escenario Principal' },
      { id: 8, hora: '23:30', nombre: 'The Midnight', escenario: 'Escenario Principal' }
    ]
  }
]

const entradas = [
  {
    id: 1,
    nombre: 'General',
    precio: 25,
    recomendada: false,
    beneficios: ['Acceso a todos los conciertos', 'Zona general', 'Pulsera del festival']
  },
  {
    id: 2,
    nombre: 'VIP',
    precio: 60,
    recomendada: true,
    beneficios: ['Acceso a todos los conciertos', 'Zona preferente', 'Bebida incluida', 'Merchandising oficial']
  },
  {
    id: 3,
    nombre: 'Backstage',
    precio: 120,
    recomendada: false,
    beneficios: ['Todo lo incluido en VIP', 'Acceso backstage', 'Meet & greet', 'Parking reservado']
  }
]

const redes = [
  { id: 1, nombre: 'Instagram', url: '#' },
  { id: 2, nombre: 'TikTok', url: '#' },
  { id: 3, nombre: 'YouTube', url: '#' },
  { id: 4, nombre: 'X', url: '#' }
]
</script>

<template>
  <div class="min-h-screen bg-gray-950 text-white">
    <Hero :festival="festival" />
    <Countdown :fecha-objetivo="festival.fechaObjetivo" />
    <Lineup :artistas="artistas" />
    <Schedule :programacion="programacion" />
    <Tickets :entradas="entradas" />
    <Footer :redes="redes" />
  </div>
</template>
