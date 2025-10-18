<!-- src/components/Bienvenue.vue -->
<template>
    <div class="bienvenue-container">
        <h1 class="titre">Bienvenue, {{ nom }} !</h1>
        <p class="description">
            Ceci est votre premier composant Vue.
        </p>
    </div>
</template>

<script>
    export default {
    name: 'Bienvenue',
    props: {
    nom: {
    type: String,
    required: true
}
}
}
</script>

<style scoped>
    .bienvenue-container {
    text-align: center;
    margin: 20px;
    padding: 15px;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    background-color: #f9f9f9;
}

    .titre {
    color: #2c3e50;
    margin-bottom: 10px;
}

    .description {
    color: #7f8c8d;
    font-style: italic;
}
</style>