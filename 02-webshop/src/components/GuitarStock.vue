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
        <p v-if="guitar.stock > 3" style="color: green;">Stock: {{ guitar.stock }}</p>
        <p v-else-if="guitar.stock < 3 && guitar.stock > 0" style="color: orange;">Stock: {{ guitar.stock }}</p>
        <p v-else style="color: red;">Out of stock</p>
    </div>
</template>
