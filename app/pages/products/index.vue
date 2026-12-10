<script setup>
definePageMeta({ layout: 'product' })

const { data: products, pending, error } = await useFetch('https://fakestoreapi.com/products')
</script>

<template>
  <div>
    <p v-if="pending">Chargement...</p>
    <p v-else-if="error">Erreur de chargement.</p>
    <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <ProductCard v-for="p in products" :key="p.id" :product="p" />
    </div>
  </div>
</template>