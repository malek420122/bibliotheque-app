<!-- src/components/Formulaire.vue -->
<template>
  <div class="formulaire-container">
    <h2>Exercice 3 : Gestion des Événements</h2>

    <div class="form-group">
      <label for="nomInput" class="label">Entrez votre nom :</label>
      <input
          type="text"
          id="nomInput"
          v-model="nom"
          @keyup.enter="direBonjour"
          placeholder="Votre nom ici..."
          class="input"
      />
    </div>

    <div class="boutons-container">
      <button
          @click="direBonjour"
          :disabled="!nomValide"
          class="bouton bouton-principal"
      >
        Dire Bonjour 👋
      </button>

      <button
          @click="reinitialiser"
          class="bouton bouton-secondaire"
      >
        Effacer
      </button>
    </div>

    <!-- Affichage du nom en temps réel -->
    <div v-if="nom" class="apercu">
      <p>Aperçu : <strong>{{ nom }}</strong></p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Formulaire',
  data() {
    return {
      nom: ''
    }
  },
  computed: {
    nomValide() {
      return this.nom.trim().length > 0
    }
  },
  methods: {
    direBonjour() {
      if (this.nomValide) {
        alert(`Bonjour, ${this.nom.trim()} ! 😊`)
      }
    },
    reinitialiser() {
      this.nom = ''
    }
  }
}
</script>

<style scoped>
.formulaire-container {
  text-align: center;
  margin: 30px;
  padding: 25px;
  border: 2px solid #2196F3;
  border-radius: 10px;
  background-color: #f0f8ff;
  max-width: 500px;
  margin-left: auto;
  margin-right: auto;
}

.formulaire-container h2 {
  color: #1976D2;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #333;
}

.input {
  width: 80%;
  padding: 12px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 6px;
  transition: border-color 0.3s;
}

.input:focus {
  outline: none;
  border-color: #2196F3;
  box-shadow: 0 0 5px rgba(33, 150, 243, 0.3);
}

.boutons-container {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.bouton {
  padding: 12px 24px;
  font-size: 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
  min-width: 120px;
}

.bouton-principal {
  background-color: #2196F3;
  color: white;
}

.bouton-principal:hover:not(:disabled) {
  background-color: #1976D2;
  transform: translateY(-2px);
}

.bouton-principal:disabled {
  background-color: #ccc;
  cursor: not-allowed;
  transform: none;
}

.bouton-secondaire {
  background-color: #ff9800;
  color: white;
}

.bouton-secondaire:hover {
  background-color: #f57c00;
  transform: translateY(-2px);
}

.apercu {
  margin-top: 15px;
  padding: 10px;
  background-color: #e8f5e8;
  border-radius: 6px;
  border-left: 4px solid #4CAF50;
}

.apercu p {
  margin: 0;
  color: #2e7d32;
}
</style>