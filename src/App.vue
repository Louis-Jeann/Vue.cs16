
<script setup>
import { ref } from 'vue'

const nombre = ref('')
const apellido = ref('')
const genero = ref('')
const carrera = ref('')
const nacionalidad = ref('Dominicano(a)')

const participantes = ref([])

function inscribirParticipante() {
  if (
    !nombre.value.trim() ||
    !apellido.value.trim() ||
    !genero.value ||
    !carrera.value ||
    !nacionalidad.value
  ) {
    alert('Por favor, completa todos los campos.')
    return
  }

  participantes.value.push({
    id: Date.now(),
    nombre: nombre.value.trim(),
    apellido: apellido.value.trim(),
    genero: genero.value,
    carrera: carrera.value,
    nacionalidad: nacionalidad.value
  })

  // Limpiar el formulario después de inscribir
  nombre.value = ''
  apellido.value = ''
  genero.value = ''
  carrera.value = ''
  nacionalidad.value = 'Dominicano(a)'
}

function eliminarParticipante(id) {
  participantes.value = participantes.value.filter(
    participante => participante.id !== id
  )
}
</script>

<template>
  <main class="container">

    <header class="header">
      <p class="subtitle">TORNEO GAMING</p>
      <h1>COUNTER-STRIKE <span>1.6</span></h1>
      <p>Formulario oficial de inscripción</p>
    </header>

    <!-- FORMULARIO -->
    <section class="form-card">
      <h2>Inscripción de participante</h2>

      <form @submit.prevent="inscribirParticipante">

        <div class="form-group">
          <label>Nombre</label>
          <input
            v-model="nombre"
            type="text"
            placeholder="Ingrese su nombre"
            maxlength="50"
            required
          >
        </div>

        <div class="form-group">
          <label>Apellido</label>
          <input
            v-model="apellido"
            type="text"
            placeholder="Ingrese su apellido"
            maxlength="50"
            required
          >
        </div>

        <div class="form-group">
          <label>Género</label>

          <div class="radio-group">
            <label>
              <input
                type="radio"
                value="Masculino"
                v-model="genero"
                required
              >
              Masculino
            </label>

            <label>
              <input
                type="radio"
                value="Femenino"
                v-model="genero"
              >
              Femenino
            </label>
          </div>
        </div>

        <!-- CARRERA -->
        <div class="form-group">
          <label>Carrera</label>

          <select v-model="carrera" required>
            <option value="" disabled>
              Seleccione su carrera
            </option>
            <option>Ingeniería en Sistemas</option>
            <option>Ingeniería Industrial</option>
            <option>Administración de Empresas</option>
            <option>Contabilidad</option>
            <option>Derecho</option>
            <option>Psicología</option>
            <option>Educación</option>
            <option>Otra</option>
          </select>
        </div>

        <!-- NACIONALIDAD -->
        <div class="form-group">
          <label>Nacionalidad</label>

          <select v-model="nacionalidad" required>
            <option>Dominicano(a)</option>
            <option>Colombiano(a)</option>
            <option>Mexicano(a)</option>
            <option>Venezolano(a)</option>
            <option>Puertorriqueño(a)</option>
            <option>Estadounidense</option>
            <option>Español(a)</option>
            <option>Otro</option>
          </select>
        </div>

        <button type="submit" class="btn-register">
          INSCRIBIR PARTICIPANTE
        </button>

      </form>
    </section>

    <!-- TABLA DE PARTICIPANTES -->
    <section class="table-card">

      <div class="table-header">
        <h2>Participantes inscritos</h2>
        <span>{{ participantes.length }} inscritos</span>
      </div>

      <div class="table-container">
        <table>

          <thead>
            <tr>
              <th>#</th>
              <th>Nombre</th>
              <th>Apellido</th>
              <th>Género</th>
              <th>Carrera</th>
              <th>Nacionalidad</th>
              <th>Acción</th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="(participante, index) in participantes"
              :key="participante.id"
            >
              <td>{{ index + 1 }}</td>
              <td>{{ participante.nombre }}</td>
              <td>{{ participante.apellido }}</td>
              <td>{{ participante.genero }}</td>
              <td>{{ participante.carrera }}</td>
              <td>{{ participante.nacionalidad }}</td>

              <td>
                <button
                  class="btn-delete"
                  @click="eliminarParticipante(participante.id)"
                >
                  Eliminar
                </button>
              </td>
            </tr>

            <tr v-if="participantes.length === 0">
              <td colspan="7" class="empty">
                Todavía no hay participantes inscritos.
              </td>
            </tr>
          </tbody>

        </table>
      </div>

    </section>

    <footer>
      <p>Vue.cs1_6 | Torneo Counter-Strike 1.6</p>
    </footer>

  </main>
</template>
