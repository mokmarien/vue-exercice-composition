<script setup>
import { ref, inject, onBeforeMount, onActivated, onDeactivated } from 'vue';

const addProductToCart = inject('addProductToCart');
const emit = defineEmits(['close']);

const products = ref([]);
const productSelected = ref(null);
const disabledTeleport = ref(false);

onBeforeMount(() => {
  fetch('/data/products.json')
      .then((response) => response.json())
      .then((data) => products.value = data)
});

onActivated(() => {
  disabledTeleport.value = false
});

onDeactivated(() => {
  productSelected.value = null;
  disabledTeleport.value = true
});

const addProduct = () => {
  addProductToCart(productSelected.value);
};

const closeModal = () => {
  emit('close')
};
</script>

<template>
  <div>

    <Teleport :disabled="disabledTeleport" to="#app">
      <div v-if="!disabledTeleport" class="fixed inset-0 flex items-center justify-center bg-gray-800 bg-opacity-75">
        <div class="bg-white rounded-lg shadow-lg p-6 max-w-lg w-full">
          <div class="flex justify-between items-center border-b pb-3 mb-3">
            <h2 class="text-xl font-semibold">Ajouter des produits</h2>
            <button class="text-gray-600 hover:text-gray-900" @click="closeModal">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
          <div v-if="products">
            <select v-model="productSelected" class="mt-4 block w-full rounded-md border-0 py-1.5 pl-3 pr-10 text-gray-900 ring-1 ring-inset ring-gray-300 focus:ring-2 focus:ring-indigo-600 sm:text-sm sm:leading-6">
              <option v-for="product in products" :key="product" :value="product">{{ product.name }}</option>
            </select>
          </div>
          <div class="flex justify-end mt-4">
            <Transition name="fade">
              <button class="bg-blue-500 hover:bg-green-700 text-white font-bold py-2 px-4 rounded" @click="addProduct" v-show="productSelected !== null">Ajouter</button>
            </Transition>
          </div>
        </div>
      </div>
    </Teleport>

  </div>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
