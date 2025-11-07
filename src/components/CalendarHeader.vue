<template>
    <div class="calendar-header">
        <button @click="$emit('navigate', 'prev')">{{ translations.prev }}</button>
        <div class="header-center">
            <h2>{{ formattedMonthYear }}</h2>
        </div>
        <button @click="$emit('navigate', 'next')">{{ translations.next }}</button>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    currentDate: Date,
    locale: String,
    translations: Object,
})

const formattedMonthYear = computed(() => {
    return props.currentDate.toLocaleDateString(props.locale, {
        month: 'long',
        year: 'numeric',
    })
})
</script>

<style scoped>
.calendar-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
</style>
