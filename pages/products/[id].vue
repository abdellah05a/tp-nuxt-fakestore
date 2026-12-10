<script setup>
definePageMeta({ layout: 'Product' })
const route = useRoute()
const { data: product, pending, error } = await useFetch(() => `https://fakestoreapi.com/products/${route.params.id}`, { key: `product-${route.params.id}` })
</script>
<template><section class="mx-auto max-w-6xl px-5 py-10"><NuxtLink to="/products" class="text-sm font-semibold text-teal-700 hover:underline">← Retour aux produits</NuxtLink><div v-if="pending" class="py-16 text-center text-slate-500">Chargement du produit…</div><div v-else-if="error" class="mt-8 rounded-lg border border-red-200 bg-red-50 p-4 text-red-700">Produit introuvable.</div><ProductDetails v-else-if="product" :product="product" /></section></template>
