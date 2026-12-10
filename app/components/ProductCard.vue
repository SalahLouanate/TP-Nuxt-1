<script setup>
defineProps({
  product: { type: Object, required: true },
})
</script>

<template>
  <div class="bg-white rounded-lg shadow p-4 flex flex-col items-center">
    <img :src="product.image" :alt="product.title" class="h-32 object-contain mb-3" />
    <h3 class="text-xs font-semibold text-gray-600 text-center truncate w-full mb-3">
      {{ product.title }}
    </h3>
    <NuxtLink
      :to="`/products/${product.id}`"
      class="mt-auto w-full text-center bg-emerald-500 text-white text-xs py-1 rounded"
    >
      View details
    </NuxtLink>
  </div>
</template>