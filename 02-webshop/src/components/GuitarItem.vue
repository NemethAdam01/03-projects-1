<script setup>
import GuitarImage from './GuitarImage.vue';
import GuitarDescription from './GuitarDescription.vue';
import GuitarStock from './GuitarStock.vue';
import GuitarRating from './GuitarRating.vue';
import CartButton from './CartButton.vue';
defineProps({
    guitar:{
        type: Object,
        required: true
    }
})
</script>

<template>
    <div class="container">
        <div class="left-column">
            <GuitarImage :title="guitar.title"/>
        </div>
        <div class="right-column">
            <GuitarDescription :guitar="guitar"/>
            <GuitarRating :rating="guitar.rating"/>
            <GuitarStock :guitar="guitar"/>
            <CartButton v-if="guitar.stock > 0" :guitar="guitar"/>
        </div>
    </div>
</template>

<style scoped>
    .container {
        display: flex;
        gap: 20px;
    }

    .left-column {
        flex: 1;
    }

    .right-column {
        flex: 2;
    }
</style>