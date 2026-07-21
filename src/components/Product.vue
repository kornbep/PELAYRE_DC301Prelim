<script setup>
const props = defineProps({
  product: {
    ProductName: String,
    Category: String,
    Price: Number,
    ProductCode: String
  }
})
</script>

<template></template>
  <div class="product">
    <h2>{{ props.product.ProductName }}</h2>
    <p>Category: {{ props.product.Category }}</p>
    <p>Price: ${{ props.product.Price.toFixed(2) }}</p>
    <p>Product Code: {{ props.product.ProductCode }}</p>
  </div>