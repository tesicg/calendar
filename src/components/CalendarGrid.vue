<template>
    <div class="calendar-grid">
        <div class="weekday" v-for="day in weekdays" :key="day">{{ day }}</div>
        <div
            class="day"
            v-for="dayInfo in daysInMonth"
            :key="dayInfo.date.getTime()"
            :class="{
                'other-month': dayInfo.isOtherMonth,
                today: dayInfo.isToday,
                selected: isSelected(dayInfo.date),
            }"
            @click="selectDate(dayInfo.date)"
        >
            {{ dayInfo.date.getDate() }}
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    currentDate: Date,
    selectedDate: Date,
    translations: Object,
})

const emit = defineEmits(['date-selected'])

const weekdays = computed(() => props.translations.weekdays)

const daysInMonth = computed(() => {
    const year = props.currentDate.getFullYear()
    const month = props.currentDate.getMonth()
    const firstDayOfMonth = new Date(year, month, 1)
    const lastDayOfMonth = new Date(year, month + 1, 0)
    const days = []

    // Add leading days from previous month
    const startDayOfWeek = firstDayOfMonth.getDay()
    for (let i = 0; i < startDayOfWeek; i++) {
        const prevDay = new Date(year, month, 0 - i)
        days.unshift({ date: prevDay, isOtherMonth: true, isToday: false })
    }

    // Add days of current month
    for (let i = 1; i <= lastDayOfMonth.getDate(); i++) {
        const day = new Date(year, month, i)
        const isToday = day.toDateString() === new Date().toDateString()
        days.push({ date: day, isOtherMonth: false, isToday })
    }

    // Add trailing days from next month
    const totalCells = 42 // 6 weeks * 7 days
    const remainingCells = totalCells - days.length
    for (let i = 1; i <= remainingCells; i++) {
        const nextDay = new Date(year, month + 1, i)
        days.push({ date: nextDay, isOtherMonth: true, isToday: false })
    }

    return days
})

const isSelected = (date) => {
    return (
        props.selectedDate &&
        date.toDateString() === props.selectedDate.toDateString()
    )
}

const selectDate = (date) => {
    emit('date-selected', date)
}
</script>

<style scoped>
.calendar-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}
.weekday {
    text-align: center;
    font-weight: bold;
}
.day {
    text-align: center;
    padding: 10px;
    border: 1px solid #eee;
    cursor: pointer;
}
.other-month {
    color: #ccc;
}
.today {
    background-color: lightgreen;
}
.selected {
    background-color: lightsalmon;
}
</style>
