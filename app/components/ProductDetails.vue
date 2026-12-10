<script setup>
defineProps({
  product: { type: Object, required: true },
})
</script>

<template>
  <div class="max-w-4xl mx-auto flex flex-col md:flex-row gap-10 items-center">
    <img :src="product.image" :alt="product.title" class="w-64 object-contain" />
    <div>
      <h1 class="text-2xl mb-4">{{ product.title }}</h1>
      <p class="mb-2">Price - ${{ product.price }}</p>
      <p class="mb-4">Product category : {{ product.category }}</p>
      <h2 class="font-bold text-sm border-b pb-1 mb-2">Product description :</h2>
      <p class="text-sm">{{ product.description }}</p>
    </div>
  </div>
</template>