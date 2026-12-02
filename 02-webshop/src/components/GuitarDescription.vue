<script setup>
defineProps({
    guitar: {
        type: Object,
        required: true
    }
})
</script>

<template>
    <div>
        <h2>{{ guitar.title }}</h2>
        <p>{{ guitar.description }}</p>
        <p>{{ guitar.price }}$</p>
    </div>
</template>