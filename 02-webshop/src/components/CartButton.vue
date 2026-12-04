<script setup>
const props =defineProps({
    guitar: {
        type: Object,
        required: true
    }
})
import { ref, watch } from 'vue';
const count = ref(0);

watch(count, () => {
    const maxCount = props.guitar.stock;
    const minCount = 0;
    if (count.value > maxCount) {
        count.value = maxCount;
    } else if (count.value < minCount) {
        count.value = minCount;
    }
})

const handleDecreaseClick = () => {
    count.value--;
}
const handleIncreaseClick = () => {
    count.value++;
}
const handleAddToCartClick = () => {
    ;
}
</script>

<template>
    <div class="cart">
        <button @click="handleDecreaseClick">-</button>
        <input v-model="count" type="text" value="1" min="1" max="{{ ref(guitar.stock) }}" />
        <button @click="handleIncreaseClick">+</button>
        <button class = "add-to-cart" @click="handleAddToCartClick">Add to Cart</button>
    </div>
</template>

<style scoped>
button {
    color: var(--light);
    background: var(--dark);
    padding: 5px 10px;
}
input {
    width: 30px;
    text-align: center;
}
</style>