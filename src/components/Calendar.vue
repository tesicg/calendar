<template>
    <div class="calendar-container">
        <CalendarHeader
            :currentDate="currentDate"
            :locale="locale"
            :translations="translations"
            @navigate="handleNavigation"
        />
        <CalendarGrid
            :currentDate="currentDate"
            :selectedDate="selectedDate"
            :translations="translations"
            @date-selected="handleDateSelected"
        />
        <div v-if="selectedDate" class="selected-date">
            {{ translations.selectedDate }}: {{ formattedSelectedDate }}
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import CalendarHeader from './CalendarHeader.vue'
import CalendarGrid from './CalendarGrid.vue'
import en from '../locales/en.json'
import ru from '../locales/ru.json'

const props = defineProps({
    locale: {
        type: String,
        default: 'en',
    },
})

const translations = computed(() => {
    switch (props.locale) {
        case 'ru':
            return ru
        default:
            return en
    }
})

const currentDate = ref(new Date())
const selectedDate = ref(null)

const handleNavigation = (direction) => {
    const newDate = new Date(currentDate.value)
    if (direction === 'prev') {
        newDate.setMonth(newDate.getMonth() - 1)
    } else if (direction === 'next') {
        newDate.setMonth(newDate.getMonth() + 1)
    }
    currentDate.value = newDate
}

const handleDateSelected = (date) => {
    selectedDate.value = date
}

const formattedSelectedDate = computed(() => {
    if (!selectedDate.value) return ''
    return selectedDate.value.toLocaleDateString(props.locale, {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric',
    })
})
</script>

<style scoped>
.selected-date {
    margin-top: 10px;
    text-align: center;
    font-weight: bold;
}
</style>
