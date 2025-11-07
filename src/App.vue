<template>
    <div id="app">
        <div class="language-switcher">
            <button @click="setLocale('en')">English</button>
            <button @click="setLocale('ru')">Russian</button>
        </div>
        <Calendar :locale="locale" />
    </div>
</template>

<script setup>
import { ref } from 'vue'
import Calendar from './components/Calendar.vue'

const locale = ref('en')

const setLocale = (lang) => {
    locale.value = lang
}
</script>

<style>
#app {
    font-family: Avenir, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-align: center;
    color: #2c3e50;
    margin-top: 60px;
}

.language-switcher {
    margin-bottom: 20px;
}
</style>
