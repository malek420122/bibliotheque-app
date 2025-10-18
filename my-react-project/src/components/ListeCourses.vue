<!-- src/components/ListeCourses.vue -->
<template>
  <div class="liste-courses-container">
    <h2>Exercice 4 : Liste de Courses 🛒</h2>

    <!-- Formulaire d'ajout -->
    <div class="formulaire-ajout">
      <div class="input-group">
        <input
            type="text"
            v-model="nouvelArticle"
            @keyup.enter="ajouterArticle"
            placeholder="Qu'avez-vous besoin d'acheter ?"
            class="input-article"
        />
        <button
            @click="ajouterArticle"
            :disabled="!articleValide"
            class="bouton-ajouter"
        >
          ➕ Ajouter
        </button>
      </div>
      <p v-if="!articleValide && nouvelArticle" class="message-erreur">
        ⚠️ L'article ne peut pas être vide
      </p>
    </div>

    <!-- Statistiques -->
    <div class="statistiques" v-if="articles.length > 0">
      <p>
        📊 Total : <strong>{{ articles.length }}</strong> article(s) |
        ✅ Fait(s) : <strong>{{ articlesFaits }}</strong> |
        ⏳ Restant(s) : <strong>{{ articlesRestants }}</strong>
      </p>
    </div>

    <!-- Liste des articles -->
    <div class="liste-articles" v-if="articles.length > 0">
      <h3>Ma liste de courses :</h3>
      <ul>
        <li
            v-for="(article, index) in articles"
            :key="index"
            :class="{ 'article-fait': article.fait }"
            class="article-item"
        >
          <span
              @click="toggleFait(index)"
              class="texte-article"
              :class="{ 'texte-barre': article.fait }"
          >
            {{ article.text }}
          </span>

          <div class="actions-article">
            <button
                @click="toggleFait(index)"
                :class="article.fait ? 'bouton-annuler' : 'bouton-fait'"
                class="bouton-action"
            >
              {{ article.fait ? '❌' : '✅' }}
            </button>

            <button
                @click="supprimerArticle(index)"
                class="bouton-action bouton-supprimer"
            >
              🗑️
            </button>
          </div>
        </li>
      </ul>

      <!-- Bouton de suppression multiple -->
      <div class="actions-globales" v-if="articles.length > 0">
        <button
            @click="supprimerTous"
            class="bouton-supprimer-tous"
        >
          🗑️ Supprimer tous les articles
        </button>

        <button
            @click="supprimerArticlesFaits"
            :disabled="articlesFaits === 0"
            class="bouton-supprimer-faits"
        >
          🗑️ Supprimer les articles cochés
        </button>
      </div>
    </div>

    <!-- Message si liste vide -->
    <div v-else class="liste-vide">
      <p>🎉 Votre liste de courses est vide !</p>
      <p>Ajoutez votre premier article ci-dessus 👆</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ListeCourses',
  data() {
    return {
      nouvelArticle: '',
      articles: []
    }
  },
  computed: {
    articleValide() {
      return this.nouvelArticle.trim().length > 0
    },
    articlesFaits() {
      return this.articles.filter(article => article.fait).length
    },
    articlesRestants() {
      return this.articles.length - this.articlesFaits
    }
  },
  methods: {
    ajouterArticle() {
      if (this.articleValide) {
        this.articles.push({
          text: this.nouvelArticle.trim(),
          fait: false
        })
        this.nouvelArticle = ''
      }
    },
    toggleFait(index) {
      this.articles[index].fait = !this.articles[index].fait
    },
    supprimerArticle(index) {
      this.articles.splice(index, 1)
    },
    supprimerTous() {
      if (confirm('Êtes-vous sûr de vouloir supprimer tous les articles ?')) {
        this.articles = []
      }
    },
    supprimerArticlesFaits() {
      this.articles = this.articles.filter(article => !article.fait)
    }
  }
}
</script>

<style scoped>
.liste-courses-container {
  text-align: center;
  margin: 30px;
  padding: 25px;
  border: 2px solid #9C27B0;
  border-radius: 10px;
  background-color: #faf4ff;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.liste-courses-container h2 {
  color: #7B1FA2;
  margin-bottom: 20px;
}

.formulaire-ajout {
  margin-bottom: 25px;
}

.input-group {
  display: flex;
  gap: 10px;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
}

.input-article {
  flex: 1;
  min-width: 200px;
  padding: 12px;
  font-size: 16px;
  border: 2px solid #E1BEE7;
  border-radius: 6px;
  transition: border-color 0.3s;
}

.input-article:focus {
  outline: none;
  border-color: #9C27B0;
  box-shadow: 0 0 5px rgba(156, 39, 176, 0.3);
}

.bouton-ajouter {
  padding: 12px 20px;
  background-color: #9C27B0;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
  white-space: nowrap;
}

.bouton-ajouter:hover:not(:disabled) {
  background-color: #7B1FA2;
  transform: translateY(-2px);
}

.bouton-ajouter:disabled {
  background-color: #ccc;
  cursor: not-allowed;
  transform: none;
}

.message-erreur {
  color: #f44336;
  margin: 8px 0 0 0;
  font-size: 14px;
}

.statistiques {
  background-color: #F3E5F5;
  padding: 10px;
  border-radius: 6px;
  margin-bottom: 20px;
  border-left: 4px solid #9C27B0;
}

.statistiques p {
  margin: 0;
  color: #7B1FA2;
  font-weight: 500;
}

.liste-articles h3 {
  color: #7B1FA2;
  margin-bottom: 15px;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0 0 20px 0;
}

.article-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  margin: 8px 0;
  background-color: white;
  border: 1px solid #E1BEE7;
  border-radius: 6px;
  transition: all 0.3s;
}

.article-item:hover {
  box-shadow: 0 2px 8px rgba(156, 39, 176, 0.1);
  transform: translateY(-1px);
}

.article-fait {
  background-color: #F3E5F5;
  opacity: 0.8;
}

.texte-article {
  flex: 1;
  text-align: left;
  cursor: pointer;
  padding: 5px;
  border-radius: 4px;
  transition: all 0.3s;
}

.texte-article:hover {
  background-color: #f8f8f8;
}

.texte-barre {
  text-decoration: line-through;
  color: #888;
}

.actions-article {
  display: flex;
  gap: 8px;
}

.bouton-action {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 14px;
}

.bouton-fait {
  background-color: #4CAF50;
  color: white;
}

.bouton-annuler {
  background-color: #ff9800;
  color: white;
}

.bouton-supprimer {
  background-color: #f44336;
  color: white;
}

.bouton-action:hover {
  transform: scale(1.1);
}

.actions-globales {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 20px;
}

.bouton-supprimer-tous, .bouton-supprimer-faits {
  padding: 10px 15px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 14px;
}

.bouton-supprimer-tous {
  background-color: #f44336;
  color: white;
}

.bouton-supprimer-faits {
  background-color: #ff9800;
  color: white;
}

.bouton-supprimer-faits:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.bouton-supprimer-tous:hover:not(:disabled),
.bouton-supprimer-faits:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.liste-vide {
  padding: 30px;
  background-color: #E8F5E8;
  border-radius: 8px;
  border: 2px dashed #4CAF50;
}

.liste-vide p {
  margin: 5px 0;
  color: #2E7D32;
}
</style>