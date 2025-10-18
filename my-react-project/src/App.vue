<!-- src/App.vue -->
<template>
  <div class="app">
    <header class="header">
      <h1>TP3 Vue - Exercices 1, 2, 3 & 4</h1>
      <p>Composants, Props, États, Événements et Listes Dynamiques</p>
    </header>

    <main class="main">
      <!-- Exercice 1 : Composant Bienvenue -->
      <Bienvenue nom="Malek" />
      <Bienvenue nom="Zaineb" />
      <Bienvenue nom="Oumaima" />
      <Bienvenue nom="Salma" />

      <!-- Exercice 2 : Composant Compteur -->
      <Compteur />

      <!-- Exercice 3 : Composant Formulaire -->
      <Formulaire />

      <!-- Exercice 4 : Composant ListeCourses -->
      <ListeCourses />
    </main>
  </div>
</template>

<script>
import Bienvenue from './components/Bienvenue.vue'
import Compteur from './components/Compteur.vue'
import Formulaire from './components/Formulaire.vue'
import ListeCourses from './components/ListeCourses.vue'

export default {
  name: 'App',
  components: {
    Bienvenue,
    Compteur,
    Formulaire,
    ListeCourses
  }
}
</script>

<style scoped>
.app {
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
}

.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 25px;
  color: white;
  margin-bottom: 30px;
}

.main {
  padding: 20px;
  max-width: 900px;
  margin: 0 auto;
}
</style>