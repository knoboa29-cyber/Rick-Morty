<template>
  <div class="app-container">
    <div class="container py-4">
      <!-- Contenedor principal con fondo animado -->
      <div class="d-flex flex-column flex-md-row gap-3 align-items-md-end justify-content-between mb-3">
        <div>
          <h1 class="h3 mb-1 text-white">Rick & Morty API Viewer</h1>
          <div class="text-muted small text-white">
            Base: <code>https://rickandmortyapi.com/api</code>
          </div>
        </div>

        <!-- Paginación y formulario -->
        <div class="d-flex gap-2 align-items-end">
          <div>
            <label class="form-label mb-1 text-white">Recurso</label>
            <select class="form-select" v-model="resource" @change="onChangeResource">
              <option value="character">Character</option>
              <option value="location">Location</option>
              <option value="episode">Episode</option>
            </select>
          </div>

          <div>
            <label class="form-label mb-1 text-white">Página</label>
            <input
              class="form-control"
              type="number"
              min="1"
              :max="info?.pages ?? 999"
              v-model.number="pageInput"
              @keyup.enter="goToPage(pageInput)"
            />
          </div>

          <button class="btn btn-outline-light" :disabled="loading" @click="goToPage(pageInput)">
            <span v-if="loading" class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>
            Ir
          </button>
        </div>
      </div>

      <!-- Paginación -->
      <div class="d-flex flex-wrap gap-2 align-items-center mb-3">
        <button class="btn btn-outline-light" :disabled="!info || page <= 1 || loading" @click="goToPage(1)">
          « Primera
        </button>
        <button class="btn btn-outline-light" :disabled="!info || !info.prev || loading" @click="goToPage(page - 1)">
          ‹ Anterior
        </button>

        <span class="badge text-bg-light border">
          Página <strong>{{ page }}</strong> de <strong>{{ info?.pages ?? '—' }}</strong>
          <span v-if="info?.count" class="text-muted"> · total: {{ info.count }}</span>
        </span>

        <button class="btn btn-outline-light" :disabled="!info || !info.next || loading" @click="goToPage(page + 1)">
          Siguiente ›
        </button>
        <button class="btn btn-outline-light" :disabled="!info || !info.pages || page >= info.pages || loading" @click="goToPage(info.pages)">
          Última »
        </button>
      </div>

      <!-- Error handling -->
      <div v-if="error" class="alert alert-danger">
        <strong>Error:</strong> {{ error }}
      </div>

      <!-- Resultados (mostrando solo tres tarjetas por pantalla) -->
      <div class="row g-3 mb-3" v-if="!error">
        <div class="col-12 col-md-4" v-for="item in results.slice(0, 3)" :key="item.id">
          <div class="card h-100 shadow-lg">
            <img
              v-if="resource === 'character'"
              :src="item.image"
              class="card-img-top"
              :alt="item.name"
              loading="lazy"
            />
            <div class="card-body">
              <h5 class="card-title mb-2">{{ item.name }}</h5>
              <div class="small" v-if="resource === 'character'">
                <div><strong>Status:</strong> {{ item.status }}</div>
                <div><strong>Species:</strong> {{ item.species }}</div>
                <div><strong>Gender:</strong> {{ item.gender }}</div>
                <div class="text-muted"><strong>Location:</strong> {{ item.location?.name }}</div>
              </div>
            </div>
            <div class="card-footer bg-white">
              <a class="link-primary small" :href="item.url" target="_blank" rel="noreferrer">
                Ver recurso (URL)
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- JSON crudo -->
      <div class="mt-4">
        <button class="btn btn-sm btn-outline-light" type="button" data-bs-toggle="collapse" data-bs-target="#rawJson">
          Mostrar/ocultar JSON
        </button>
        <div id="rawJson" class="collapse show mt-2">
          <pre class="bg-light border rounded p-3 overflow-auto" style="max-height: 420px;">
            {{ prettyJson }}
          </pre>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const BASE_URL = 'https://rickandmortyapi.com/api'

const resource = ref('character')
const page = ref(1)
const pageInput = ref(1)

const info = ref(null)
const results = ref([])
const loading = ref(false)
const error = ref('')

function onChangeResource() {
  page.value = 1
  pageInput.value = 1
}

async function fetchPage() {
  loading.value = true
  error.value = ''

  try {
    const url = `${BASE_URL}/${resource.value}/?page=${page.value}`
    const res = await fetch(url)

    if (!res.ok) {
      const txt = await res.text()
      throw new Error(`HTTP ${res.status} - ${txt}`)
    }

    const data = await res.json()
    info.value = data.info
    results.value = data.results ?? []

    pageInput.value = page.value
  } catch (e) {
    info.value = null
    results.value = []
    error.value = e?.message ?? String(e)
  } finally {
    loading.value = false
  }
}

function goToPage(p) {
  const target = Number(p)
  if (!Number.isFinite(target) || target < 1) return

  const max = info.value?.pages
  if (max && target > max) {
    page.value = max
    return
  }

  page.value = target
}

watch([resource, page], fetchPage, { immediate: true })

const prettyJson = computed(() =>
  JSON.stringify({ info: info.value, results: results.value }, null, 2)
)
</script>

<style scoped>
/* Estilo del fondo animado */
.app-container {
  background: url('https://www.laizquierdadiario.com/IMG/arton82819.jpg') no-repeat center center fixed;
  background-size: cover;
  height: 100vh;
  animation: galaxy-animation 80s infinite linear; /* Aumento del tiempo de animación */
  position: relative;
}

/* Animación para el movimiento suave del fondo */
@keyframes galaxy-animation {
  0% { background-position: 0 0; }
  50% { background-position: 100% 100%; }
  100% { background-position: 0 0; }
}

/* Efecto parallax al hacer scroll */
.app-container::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: inherit;
  z-index: -1;
  transform: translateY(0); /* Parallax effect */
  animation: parallax-animation 150s infinite linear;
}

@keyframes parallax-animation {
  0% { transform: translateY(0); }
  100% { transform: translateY(30px); }
}

/* Mejor presentación de las tarjetas */
.card {
  background-color: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(15px); /* Mejorar el desenfoque */
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease, box-shadow 0.3s ease; /* Transición suave */
}

/* Efecto al pasar el ratón */
.card:hover {
  transform: translateY(-10px); /* Desplaza la tarjeta hacia arriba */
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3); /* Sombra más intensa */
}

/* Estilo para el título y contenido de la tarjeta */
.card-title {
  font-size: 1.3rem;
  font-weight: bold;
  color: #333;
}

.card-body {
  color: #555;
  font-size: 1rem;
  padding: 1.2rem;
}

/* Mejorar presentación del pie de la tarjeta */
.card-footer {
  background-color: rgba(255, 255, 255, 0.5);
  border-top: 1px solid #ccc;
  font-size: 0.9rem;
}

/* Botones mejorados */
.btn-outline-light {
  border-color: #fff;
  color: #fff;
  font-size: 1.1rem;
  padding: 0.8rem 1.3rem;
  border-radius: 30px;
  transition: background-color 0.3s ease, color 0.3s ease;
  margin-right: 10px;
}

/* Botón con hover */
.btn-outline-light:hover {
  background-color: #fff;
  color: #000;
  transform: scale(1.05); /* Efecto de aumento */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2); /* Sombra suave */
}

/* Botón deshabilitado */
.btn-outline-light:disabled {
  background-color: #dcdcdc;
  border-color: #dcdcdc;
  color: #a1a1a1;
}

/* Texto de la paginación */
.badge {
  background-color: rgba(255, 255, 255, 0.7);
  color: #000;
  font-weight: bold;
}

/* Texto de error */
.alert-danger {
  background-color: rgba(255, 0, 0, 0.1);
  border-color: #f5c6cb;
  color: #721c24;
}
</style>
