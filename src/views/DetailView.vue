<script setup>
import { useRoute, useRouter } from 'vue-router'
import { lugares } from '../data/lugares'

const route = useRoute()
const router = useRouter()

const id = parseInt(route.params.id)
const lugar = lugares.find((l) => l.id === id)

const volver = () => {
  router.push('/')
}
</script>

<template>
  <section class="detalle" v-if="lugar">
    <div class="detalle-card">
      <div class="top">
        <div class="icono">{{ lugar.icono }}</div>
        <p class="etiqueta">Detalle del clima</p>
        <h1>{{ lugar.nombre }}</h1>
        <p class="temp">{{ lugar.temperatura }}°C</p>
        <p class="estado">{{ lugar.clima }}</p>
      </div>

      <div class="bloque">
        <h2>Pronóstico semanal</h2>
        <div class="pronostico-grid">
          <div class="dia-card">
            <span>Lunes</span>
            <strong>14° / 9°</strong>
          </div>
          <div class="dia-card">
            <span>Martes</span>
            <strong>13° / 8°</strong>
          </div>
          <div class="dia-card">
            <span>Miércoles</span>
            <strong>12° / 7°</strong>
          </div>
          <div class="dia-card">
            <span>Jueves</span>
            <strong>13° / 8°</strong>
          </div>
          <div class="dia-card">
            <span>Viernes</span>
            <strong>14° / 9°</strong>
          </div>
          <div class="dia-card">
            <span>Sábado</span>
            <strong>15° / 10°</strong>
          </div>
        </div>
      </div>

      <div class="bloque estadisticas">
        <h2>Estadísticas de la semana</h2>
        <ul>
          <li>Mínima más baja: 7°</li>
          <li>Máxima más alta: 16°</li>
          <li>Promedio mínimas: 9°</li>
          <li>Promedio máximas: 14°</li>
        </ul>
      </div>

      <button class="btn-volver" @click="volver">
        ← Volver al inicio
      </button>
    </div>
  </section>
</template>

<style scoped>
.detalle {
  min-height: 100vh;
  background: linear-gradient(180deg, #eef5ff 0%, #dcecff 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 32px 16px;
}

.detalle-card {
  width: 100%;
  max-width: 760px;
  background: rgba(255, 255, 255, 0.96);
  border-radius: 28px;
  padding: 34px;
  box-shadow: 0 18px 40px rgba(63, 110, 176, 0.16);
}

.top {
  text-align: center;
  margin-bottom: 28px;
}

.icono {
  font-size: 2.4rem;
  margin-bottom: 10px;
}

.etiqueta {
  display: inline-block;
  margin: 0 0 12px;
  padding: 8px 14px;
  border-radius: 999px;
  background: #edf5ff;
  color: #57749b;
  font-size: 0.9rem;
  font-weight: 700;
}

.top h1 {
  margin: 0;
  font-size: clamp(2.2rem, 4vw, 3.5rem);
  color: #223552;
}

.temp {
  margin: 14px 0 6px;
  font-size: 2rem;
  font-weight: 800;
  color: #2d4f79;
}

.estado {
  margin: 0;
  color: #6e819d;
  font-size: 1.05rem;
}

.bloque {
  margin-top: 26px;
}

.bloque h2 {
  margin-bottom: 16px;
  color: #243552;
  font-size: 1.5rem;
}

.pronostico-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 14px;
}

.dia-card {
  background: #f4f8ff;
  border-radius: 18px;
  padding: 18px;
  text-align: center;
}

.dia-card span {
  display: block;
  color: #587091;
  margin-bottom: 8px;
}

.dia-card strong {
  color: #253654;
  font-size: 1.05rem;
}

.estadisticas ul {
  margin: 0;
  padding-left: 20px;
  color: #445977;
  line-height: 1.8;
}

.btn-volver {
  margin-top: 28px;
  border: none;
  background: linear-gradient(135deg, #4ca2ff, #2f7ee8);
  color: white;
  padding: 13px 22px;
  border-radius: 14px;
  cursor: pointer;
  font-weight: 700;
  font-size: 1rem;
  transition: 0.2s ease;
}

.btn-volver:hover {
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .detalle-card {
    padding: 24px;
  }
}
</style>