<script setup>
definePageMeta({ layout: 'product' })

const route = useRoute()
const { data: product, pending, error } = await useFetch(
  `https://fakestoreapi.com/products/${route.params.id}`
)
</script>

<template>
  <div>
    <p v-if="pending">Chargement...</p>
    <p v-else-if="error || !product">Produit introuvable.</p>
    <ProductDetails v-else :product="product" />
  </div>
</template>