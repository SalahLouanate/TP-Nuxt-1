<template>
  <div class="min-h-screen flex flex-col">
    <header class="bg-green-800 text-white p-4 flex gap-6">
      <NuxtLink to="/" class="font-bold">Accueil</NuxtLink>
      <NuxtLink to="/about">À propos</NuxtLink>
      <NuxtLink to="/products">Produits</NuxtLink>
    </header>
    <main class="flex-1 p-6"><slot /></main>
    <footer class="bg-gray-100 text-center p-4 text-sm">© ENSAS - GIIA</footer>
  </div>
</template>