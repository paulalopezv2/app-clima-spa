<script setup>
import { ref, computed } from 'vue'
import { lugares } from '../data/lugares'

const busqueda = ref('')

const lugaresFiltrados = computed(() => {
  return lugares.filter((lugar) =>
    lugar.nombre.toLowerCase().includes(busqueda.value.toLowerCase())
  )
})
</script>

<template>
  <section class="home">
    <div class="nubes"></div>

    <div class="contenido">
      <header class="hero">
     
        <h1>Pronóstico del Clima por ciudades</h1>
        
        <p class="subtitulo">
          Selecciona una localidad para ver su clima actual, su pronóstico y estadísticas semanales.
        </p>

        <div class="buscador">
          <input
            v-model="busqueda"
            type="text"
            placeholder="Buscar ciudad..."
          />
        </div>
      </header>

      <div class="grid-ciudades">
        <article
          class="card-ciudad"
          v-for="lugar in lugaresFiltrados"
          :key="lugar.id"
        >
          <div class="icono">{{ lugar.icono }}</div>
          <h2>{{ lugar.nombre }}</h2>
          <p class="temperatura">{{ lugar.temperatura }}°C</p>
          <p class="estado">{{ lugar.clima }}</p>

          <router-link :to="`/lugar/${lugar.id}`" class="btn-detalle">
            Ver detalle
          </router-link>
        </article>
      </div>

      <p v-if="lugaresFiltrados.length === 0" class="sin-resultados">
        No se encontraron ciudades.
      </p>
    </div>
    
       <footer class="footer">
        App creada por Paula López
      </footer>
    
  </section>
</template>

<style scoped>
.home {
  min-height: 100vh;
  background: transparent;
  position: relative;
  overflow: hidden;
  padding: 40px 24px 70px;
}

.nubes {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 180px;
  background:
    radial-gradient(circle at 4% 45%, #ffffff 0 40px, transparent 41px),
    radial-gradient(circle at 12% 25%, #ffffff 0 54px, transparent 55px),
    radial-gradient(circle at 22% 45%, #ffffff 0 46px, transparent 47px),
    radial-gradient(circle at 36% 30%, #ffffff 0 58px, transparent 59px),
    radial-gradient(circle at 50% 38%, #ffffff 0 52px, transparent 53px),
    radial-gradient(circle at 64% 28%, #ffffff 0 56px, transparent 57px),
    radial-gradient(circle at 79% 40%, #ffffff 0 50px, transparent 51px),
    radial-gradient(circle at 92% 28%, #ffffff 0 54px, transparent 55px),
    linear-gradient(#ffffff, #ffffff);
  background-repeat: no-repeat;
  opacity: 0.95;
}

.contenido {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  padding-top: 90px;
}

.hero {
  text-align: center;
  margin-bottom: 36px;
}

.mini-texto {
  display: inline-block;
  margin: 0 0 12px;
  padding: 8px 14px;
  background: rgba(255, 255, 255, 0.7);
  color: #4d6b8f;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 600;
}

h1 {
  margin: 0;
  font-size: clamp(2.2rem, 4vw, 3.8rem);
  line-height: 1.1;
  color: #223552;
}

.subtitulo {
  max-width: 700px;
  margin: 14px auto 0;
  color: #4f6687;
  font-size: 1.05rem;
}

.buscador {
  margin-top: 26px;
}

.buscador input {
  width: 100%;
  max-width: 380px;
  padding: 14px 18px;
  border-radius: 16px;
  border: 2px solid #d5e6ff;
  outline: none;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.95);
  box-sizing: border-box;
  box-shadow: 0 8px 20px rgba(72, 127, 191, 0.08);
}

.grid-ciudades {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.card-ciudad {
  background: rgba(255, 255, 255, 0.96);
  border-radius: 24px;
  padding: 28px 20px;
  text-align: center;
  box-shadow: 0 12px 30px rgba(60, 108, 173, 0.16);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card-ciudad:hover {
  transform: translateY(-4px);
  box-shadow: 0 18px 36px rgba(60, 108, 173, 0.22);
}

.card{
  background:white;
  border-radius:20px;
  padding:30px;
  box-shadow:0 10px 25px rgba(0,0,0,0.1);
  transition:all .25s ease;
}

.card:hover{
  transform:translateY(-6px);
  box-shadow:0 20px 40px rgba(0,0,0,0.15);
}

.grid-ciudades{
  display:grid;
  grid-template-columns: repeat(auto-fit, minmax(200px,1fr));
  gap:30px;
  max-width:1100px;
  margin:auto;
}

.icono {
  font-size: 2rem;
  margin-bottom: 10px;
}

.card-ciudad h2 {
  margin: 0 0 8px;
  font-size: 1.3rem;
  color: #243552;
}

.card {
  background: white;
  border-radius: 20px;
  padding: 25px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.1);
  transition: all .25s ease;
}

.card:hover {
  transform: translateY(-6px);
}

.temperatura {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: #2b4d77;
}

.estado {
  margin: 8px 0 18px;
  color: #697d99;
}

.btn-detalle {
  display: inline-block;
  text-decoration: none;
  background: linear-gradient(135deg, #4ca2ff, #2f7ee8);
  color: white;
  padding: 11px 18px;
  border-radius: 12px;
  font-weight: 700;
  transition: 0.2s ease;
}

.btn-detalle:hover {
  transform: scale(1.04);
}

.sin-resultados {
  margin-top: 28px;
  text-align: center;
  color: white;
  font-weight: 700;
}

@media (max-width: 768px) {
  .home {
    padding: 30px 16px 50px;
  }

  .contenido {
    padding-top: 80px;
  }

  .grid-ciudades {
    grid-template-columns: 1fr;
  }
}
button:hover{
  transform: scale(1.05);
  transition: 0.2s;
}



</style>
