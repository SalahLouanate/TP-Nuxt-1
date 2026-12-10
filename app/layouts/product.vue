<template>
  <div class="min-h-screen bg-gray-50">
    <header class="bg-white shadow p-4 flex gap-4 items-center">
      <NuxtLink to="/products" class="bg-emerald-500 text-white px-4 py-1 rounded">
        ← Produits
      </NuxtLink>
      <NuxtLink to="/" class="text-gray-600">Accueil</NuxtLink>
    </header>
    <main class="p-6"><slot /></main>
  </div>
</template>