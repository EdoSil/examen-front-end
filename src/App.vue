<script>

export default {

  // Nombre componente
  name: 'App',

  // Estado reactivo
  data() {

    return {

      // Pestaña activa por defecto
      activeTab: 'grades',
            // =========================
      // CALIFICACIONES
      // =========================
      note1: '',

      note2: '',

      note3: '',

      attendance: '',
            // =========================
      // RESULTADOS
      // =========================
      average: 0,

      status: '',
      
            // =========================
      // REGISTRO
      // =========================
      name: '',

      email: '',

      password: '',

      repeatPassword: '',
      

    }

  },
  
    methods: {

    // =========================
    // VALIDAR RANGO
    // =========================
    validateRange(value, min, max, fieldName){

      if(value < min || value > max){

        alert(`${fieldName} debe estar entre ${min} y ${max}`)

        return false

      }

      return true

    },


    calculateGrades() {

      console.log(this.note1)

      console.log(this.note2)

      console.log(this.note3)

      console.log(this.attendance)
      
      // Validar Nota 1
      if(!this.validateRange(this.note1, 10, 70, 'La Nota 1')){

        return

      }

      // Validar Nota 2
      if(!this.validateRange(this.note2, 10, 70, 'La Nota 2')){

        return

      }

      // Validar Nota 3
      if(!this.validateRange(this.note3, 10, 70, 'La Nota 3')){

        return

      }

      // Validar asistencia
      if(!this.validateRange(this.attendance, 0, 100, 'La asistencia')){

        return

      }
      
      
      // Calcular promedio ponderado
      this.average =

        (this.note1 * 0.35) +

        (this.note2 * 0.35) +

        (this.note3 * 0.30)

      // Validar aprobación
      if(this.average >= 40 && this.attendance >= 80){

        this.status = 'Aprobado'

      }else{

        this.status = 'Reprobado'

      }
      
      
    },
    
    // =========================
    // REGISTRAR USUARIO
    // =========================
    registerUser(){

      // Validar nombre
      if(this.name === ''){

        alert('Debe ingresar un nombre')

        return

      }

      // Validar correo
      if(this.email === ''){

        alert('Debe ingresar un correo')

        return

      }

      // Validar contraseña
      if(this.password === ''){

        alert('Debe ingresar una contraseña')

        return

      }

      // Validar repetir contraseña
      if(this.repeatPassword === ''){

        alert('Debe repetir la contraseña')

        return

      }

      // Validar contraseñas iguales
      if(this.password !== this.repeatPassword){

        alert('Las contraseñas no coinciden')

        return

      }

      // Registro exitoso
      alert('El registro se ha realizado correctamente')

    }
    

  }

}

</script>

<template>

  <!-- ========================= -->
  <!-- BARRA DE NAVEGACIÓN -->
  <!-- ========================= -->
  <nav class="navbar navbar-dark bg-dark">

    <div class="container-fluid">

      <!-- Título navbar -->
      <span class="navbar-brand mb-0 h1">

        Examen Front End

      </span>

    </div>

  </nav>

  <!-- ========================= -->
  <!-- CONTENEDOR PRINCIPAL -->
  <!-- ========================= -->
  <div class="container mt-4">

    <!-- ========================= -->
    <!-- PESTAÑAS -->
    <!-- ========================= -->
    <ul class="nav nav-tabs">

      <!-- Pestaña cálculo -->
      <li class="nav-item">

        <button
            class="nav-link"
            :class="{ active: activeTab === 'grades' }"
            @click="activeTab = 'grades'"
        >

         Cálculo de calificaciones

        </button>

      </li>

      <!-- Pestaña formulario -->
      <li class="nav-item">

        <button
            class="nav-link"
            :class="{ active: activeTab === 'register' }"
            @click="activeTab = 'register'"
        >

        Formulario de registro

        </button>

      </li>

    </ul>
    <!-- ========================= -->
    <!-- CONTENIDO PESTAÑAS -->
    <!-- ========================= -->

    <!-- ========================= -->
    <!-- PESTAÑA CALIFICACIONES -->
    <!-- ========================= -->
    <div v-if="activeTab === 'grades'">
      <h2 class="mt-4">

        Cálculo de calificaciones

      </h2>
        
         <!-- ========================= -->
        <!-- FORMULARIO CALIFICACIONES -->
        <!-- ========================= -->
      <div class="mt-4">
          <!-- Nota 1 -->
        
        <div class="mb-3">
        <label class="form-label">
          Nota 1

        </label>

        <input
            type="number"
            class="form-control"
            v-model="note1"
            min="10"
            max="70"
            required
        >
        
        <!-- MENSAJE ERROR -->
        <p
        v-if="note1 === ''"
        class="text-danger mt-1"
        >

            Nota 1 es requerida
        </p>

        </div>

        <!-- Nota 2 -->
        <div class="mb-3">

        <label class="form-label">

        Nota 2

        </label>

        <input
        type="number"
        class="form-control"
        v-model="note2"
        min="10"
        max="70"
        required
        >

        <!-- MENSAJE ERROR -->
        <p
        v-if="note2 === ''"
        class="text-danger mt-1"
        >

            Nota 2 es requerida
        </p>
        
        </div>

        <!-- Nota 3 -->
        <div class="mb-3">

        <label class="form-label">

        Nota 3

        </label>

        <input
        type="number"
        class="form-control"
        v-model="note3"
        min="10"
        max="70"
        required
        >
        
        <!-- MENSAJE ERROR -->
        <p
        v-if="note3 === ''"
        class="text-danger mt-1"
        >

            Nota 3 es requerida
        </p>

        </div>

        <!-- Asistencia -->
        <div class="mb-3">

        <label class="form-label">

        Asistencia %

        </label>

        <input
        type="number"
        class="form-control"
        v-model="attendance"
        min="0"
        max="100"
        required
        >
        
        <!-- MENSAJE ERROR -->
        <p
        v-if="attendance === ''"
        class="text-danger mt-1"
        >

            Asistencia es requerida
        </p>

        </div>

        <!-- Botón calcular -->
        <button 
            class="btn btn-primary"
            @click="calculateGrades"
            >

        Calcular

        </button>
        
        
        <!-- ========================= -->
        <!-- RESULTADOS -->
        <!-- ========================= -->
        
        <div class="mt-4">

            <h4>

            Promedio: {{ average.toFixed(2) }} <!-- dos digitos -->

            </h4>

            <h4
            :class="{
            'text-success': status === 'Aprobado',
            'text-danger': status === 'Reprobado'
            }"
            >

                Estado: {{ status }}

            </h4>

        </div>
        
        

      </div>

    </div>

    <!-- ========================= -->
    <!-- PESTAÑA REGISTRO -->
    <!-- ========================= -->
    <div v-if="activeTab === 'register'">
        <h2 class="mt-4">

        Formulario de registro

        </h2>
        
    <!-- ========================= -->
    <!-- FORMULARIO REGISTRO -->
    <!-- ========================= -->
    <div class="mt-4">

    <!-- Nombre -->
    <div class="mb-3">

        <label class="form-label">

        Nombre

        </label>

        <input
        type="text"
        class="form-control"
        v-model="name"
        required
        >
        
         <!-- MENSAJE ERROR -->
        <p
        v-if="name === ''"
        class="text-danger mt-1"
        >

            El nombre requerido
        </p>
       

    </div>

    <!-- Correo -->
    <div class="mb-3">

        <label class="form-label">

        Correo

        </label>

        <input
        type="email"
        class="form-control"
        v-model="email"
        required
        >

         <!-- MENSAJE ERROR -->
        <p
        v-if="email === ''"
        class="text-danger mt-1"
        >

            El email es requerido
        </p>
        
        
    </div>

    <!-- Contraseña -->
    <div class="mb-3">

        <label class="form-label">

        Contraseña

        </label>

        <input
        type="password"
        class="form-control"
        v-model="password"
        required
        >
        
         <!-- MENSAJE ERROR -->
        <p
        v-if="password === ''"
        class="text-danger mt-1"
        >

            El campo contraseña es requerido
        </p>

    </div>

    <!-- Repetir contraseña -->
    <div class="mb-3">

        <label class="form-label">

        Repetir contraseña

        </label>

        <input
        type="password"
        class="form-control"
        v-model="repeatPassword"
        required
        >
        
          <!-- MENSAJE ERROR -->
        <p
        v-if="repeatPassword === ''"
        class="text-danger mt-1"
        >

            El campo repetir contraseña es requerido
        </p>

    </div>

    <!-- Botón enviar -->
    <button
        class="btn btn-success"
        @click="registerUser"
    >

        Enviar

    </button>

    </div>
        
        
        

    </div>

  </div>

</template>

