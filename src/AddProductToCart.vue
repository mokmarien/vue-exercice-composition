<script setup>
import { ref } from 'vue';
import ModalAddProductsToCart from "@/ModalAddProductsToCart.vue";

const openModalToAddProducts = ref(false);
</script>

<template>
  <div>
    <button  @click="openModalToAddProducts = !openModalToAddProducts" class="mt-3 rounded bg-sky-600 px-2 py-1 text-sm font-semibold text-white shadow-sm">
      Ajouter un produit
    </button>
    <KeepAlive>
      <ModalAddProductsToCart @close="console.log('test'); openModalToAddProducts = false" v-if="openModalToAddProducts"/>
    </KeepAlive>
  </div>
</template>

<style scoped>

</style>
