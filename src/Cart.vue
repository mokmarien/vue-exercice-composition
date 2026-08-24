<script setup>
import { ref, computed } from 'vue'
import CartProduct from './CartProduct.vue'


const cart_products = ref([
  {"id": 1, "name": "Produit A", "description": "Super <b>produit</b>", "unit_price": 0, "quantity": 10},
  {"id": 2, "name": "Produit B", "description": "Genial <b>produit</b>", "unit_price": 0, "quantity": 14},
  {"id": 3, "name": "Produit C", "description": "<u>incroyable</u>", "unit_price": 5000.5, "quantity": 1}
])

const parsePrice = (price_to_parse) => {
  return parseFloat(price_to_parse).toFixed(2);
}

const productsTotal = computed(() => {
  let data = {};
  cart_products.value.forEach((product) => {
    data[product.id] = product.unit_price * product.quantity;
  })
  return data;
})

const totalExclTaxes = computed(() => {
  let total = 0;
  Object.values(productsTotal.value).forEach((product_total) => {
    total += parseFloat(product_total);
  })
  return parsePrice(total);
})

const totalTaxes = computed(() => {
  return parsePrice(parseInt(totalExclTaxes.value)*20/100);
})

const totalInclTaxes = computed(() => {
  return parsePrice(parseInt(totalExclTaxes.value) + parseInt(totalTaxes.value));
})

const isCartSup100 = computed(() => {
  return totalInclTaxes.value >= 100;
})

const lackForShippingCosts = computed(() => {
  return !isCartSup100.value ? 100 - totalInclTaxes.value : 0;
})
</script>

<template>
<div>
    <h1 class="text-xl p-4 text-center uppercase mb-4 bg-indigo-300 text-indigo-800">Panier</h1>
    <div v-if="!isCartSup100">
      <p class="text-sm bg-indigo-400">Plus que {{ lackForShippingCosts }} € pour avoir les frais de port offert</p>
    </div>
    <table class="table-auto mx-auto">
      <thead>
        <tr class="bg-indigo-300 text-indigo-700">
          <th class="p-2">Nom</th>
          <th class="p-2">Description</th>
          <th class="p-2">Prix U.</th>
          <th class="p-2">Quantité</th>
           <th class="p-2">Prix total</th>
         </tr>
      </thead>
      <tbody>

        <CartProduct v-for="product in cart_products" 
        :key="product.id" :product="product" 
        :product-total="productsTotal[product.id]" 
        bg-color="bg-blue-400" 
        currency-symbol="€"
        >
          <template #name>
            <td class="p-2 font-bold">{{ product.name }}</td>
          </template>
          <template #description>
            <td class="p-2" v-html="product.description"></td>
          </template>
          <template #price>
            <td class="p-2">{{ product.unit_price }} €</td>
          </template>
          <template #quantity>
            <td class="p-2">{{ product.quantity }}</td>
          </template>
          <template #total>
            <td class="p-2 font-bold">{{ productsTotal[product.id] }} €</td>
          </template>
        </CartProduct>

      </tbody>
      <tfoot>
        <tr>
          <td colspan="3"></td>
          <td>Total HT</td>
          <td>{{ totalExclTaxes }} €</td>
        </tr>
        <tr>
          <td colspan="3"></td>
          <td>Total TVA</td>
          <td>{{ totalTaxes }} €</td>
        </tr>
     <tr :class="{'bg-green-500': isCartSup100}">
          <td colspan="3"></td>
          <td>Total TTC</td>
          <td>{{ totalInclTaxes }} €</td>
        </tr>
      </tfoot>
    </table>
  </div>
</template>

<style scoped>

</style>
