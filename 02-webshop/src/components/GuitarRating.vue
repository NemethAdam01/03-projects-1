<script setup>
defineProps({
    rating: {
        type: Number,
        required: true
    }
})
const star = '★';
const emptyStar = '☆';
const max = 5;

</script>

<template>
    <div>
        <p>Rating: {{ star.repeat(rating) }}{{ emptyStar.repeat(max - rating) }}({{ rating }})</p>
    </div>
</template>
