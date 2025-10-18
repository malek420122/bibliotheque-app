<!-- src/components/Compteur.vue -->
<template>
  <div class="compteur-container">
    <h2>Compteur : {{ compteur }}</h2>
    <div class="boutons-container">
      <button
          @click="decrementer"
          class="bouton bouton-moins"
      >
        -1
      </button>

      <button
          @click="reinitialiser"
          class="bouton bouton-reset"
      >
        Reset
      </button>

      <button
          @click="incrementer"
          class="bouton bouton-plus"
      >
        +1
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Compteur',
  data() {
    return {
      compteur: 0
    }
  },
  methods: {
    incrementer() {
      this.compteur++
    },
    decrementer() {
      this.compteur--
    },
    reinitialiser() {
      this.compteur = 0
    }
  }
}
</script>

<style scoped>
.compteur-container {
  text-align: center;
  margin: 30px;
  padding: 20px;
  border: 2px solid #4CAF50;
  border-radius: 10px;
  background-color: #f0f8f0;
  max-width: 400px;
  margin-left: auto;
  margin-right: auto;
}

.compteur-container h2 {
  color: #2c3e50;
  margin-bottom: 20px;
}

.boutons-container {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.bouton {
  margin: 5px;
  padding: 10px 20px;
  font-size: 16px;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.bouton-moins {
  background-color: #f44336;
}

.bouton-moins:hover {
  background-color: #d32f2f;
}

.bouton-reset {
  background-color: #ff9800;
}

.bouton-reset:hover {
  background-color: #f57c00;
}

.bouton-plus {
  background-color: #4CAF50;
}

.bouton-plus:hover {
  background-color: #388e3c;
}
</style>