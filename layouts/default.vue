<template>
  <div class="min-h-screen">
    <header class="border-b border-slate-200 bg-white"><nav class="mx-auto flex max-w-6xl items-center justify-between px-5 py-4"><NuxtLink to="/" class="text-xl font-black tracking-tight text-teal-700">FakeStore</NuxtLink><div class="flex gap-5 text-sm font-semibold text-slate-600"><NuxtLink to="/" class="hover:text-teal-700">Accueil</NuxtLink><NuxtLink to="/products" class="hover:text-teal-700">Produits</NuxtLink><NuxtLink to="/about" class="hover:text-teal-700">À propos</NuxtLink></div></nav></header>
    <main><slot /></main><footer class="mt-16 border-t border-slate-200 bg-white py-6 text-center text-sm text-slate-500">TP Nuxt 3 - Fake Store API</footer>
  </div>
</template>
