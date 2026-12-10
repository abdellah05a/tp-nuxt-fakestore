<script setup>
definePageMeta({ layout: 'Product' })
const { data: products, pending, error } = await useFetch('https://fakestoreapi.com/products', { key: 'products' })
</script>
<template><section class="mx-auto max-w-6xl px-5 py-12"><p class="font-semibold uppercase tracking-[0.2em] text-teal-600">Catalogue</p><h1 class="mt-2 text-4xl font-black tracking-tight">Nos produits</h1><p class="mt-3 text-slate-600">Sélectionnez un produit pour afficher sa fiche complète.</p><div v-if="pending" class="py-16 text-center text-slate-500">Chargement des produits…</div><div v-else-if="error" class="mt-8 rounded-lg border border-red-200 bg-red-50 p-4 text-red-700">Impossible de charger les produits. Réessayez plus tard.</div><div v-else class="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-4"><ProductCard v-for="product in products" :key="product.id" :product="product" /></div></section></template>
