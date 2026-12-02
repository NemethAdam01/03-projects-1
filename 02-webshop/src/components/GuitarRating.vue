<script setup>
defineProps({
    rating: {
        type: Number,
        required: true
    }
})
</script>

<template>
    <div>
        <p>Rating: {{ rating }} ⭐</p>
    </div>
</template>
