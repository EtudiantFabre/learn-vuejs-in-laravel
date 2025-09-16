<script setup>
import { ref } from 'vue';

const text = ref('Edite-moi')
const checked = ref(true)
const checkedNames = ref(['Jacques'])
const picked = ref('Un')
const selected = ref('A')
const multiSelected = ref(['A'])

</script>

<template>
    <h2>Champ Texte</h2>
    <input type="text" v-model="text">
    <p>{{ text }}</p>

    <h2>Case à cocher</h2>
    <input type="checkbox" name="checkbox" id="checkbox" v-model="checked">
    <label for="checkbox">Cochée : {{ checked }}</label>

    <h2>Case à cocher multiples</h2>
    <input type="checked" id="jacques" value="Jacques" v-model="checkedNames">

    <label for="jacques">Jacques</label>
    <input type="checkbox" name="michel" id="michel" value="Michel" v-model="checkedNames">
    <label for="michel">Michel</label>
    <p>Noms cochés : {{ checkedNames }}</p>

    <h2>Radio</h2>
    <input type="radio" name="un" id="un" value="Un" v-model="picked">
    <label for="un">Un</label>
    <br>
    <input type="radio" name="deux" id="deux" value="Deux" v-model="picked">
    <label for="deux">Deux</label>
    <br>
    <p>Choisi : {{ picked }}</p>

    <h2>Sélection</h2>
    <select name="" id="" v-model="selected">
        <option>A</option>
        <option>B</option>
        <option>C</option>
    </select>

    <p>Sélectionné : {{ selected }}</p>


    <h2>Sélection multiple</h2>
    <select v-model="multiSelected" multiple style="width: 100px;">
        <option>A</option>
        <option>B</option>
        <option>C</option>
    </select>

    <p>Sélectionné : {{ multiSelected }}</p>
</template>