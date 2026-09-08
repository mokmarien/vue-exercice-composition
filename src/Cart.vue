<script setup>
import { ref, computed, provide, onBeforeMount, nextTick } from 'vue';
import AddProductToCart from "@/AddProductToCart.vue";
import CartProduct from "@/CartProduct.vue";

const cartProducts = ref([
  {"id": 1, "name": "Produit A", "description": "Super <b>produit</b>", "unit_price": 20, "quantity": 1},
  {"id": 2, "name": "Produit B", "description": "Genial <b>produit</b>", "unit_price": 45, "quantity": 2},
]);

const cartProductsRefs = ref([]);

const parsePrice = (price_to_parse) => {
  return parseFloat(price_to_parse).toFixed(2);
};

const addProduct = (productToAdd) => {
  const productIndex = cartProducts.value.findIndex(product => product.id === productToAdd.id)

  if (productIndex === -1) { // ajouter le produit
    productToAdd.quantity = 1
    cartProducts.value.push(productToAdd);
  } else {
    cartProducts.value[productIndex].quantity += 1
  }
};

const orderMax = () => {
  nextTick(() => {
    cartProductsRefs.value.forEach((refCartProduct) => {
      refCartProduct.setMaxQuantityInStock()
    });
  });
};

const removeProduct = (product_id_to_remove) => {
  cartProducts.value = cartProducts.value.filter((p) => p.id !== product_id_to_remove);
};

const productsTotal = computed(() => {
  let data = {};
  cartProducts.value.forEach((product) => {
    data[product.id] = product.unit_price * product.quantity;
  })
  return data;
});

const totalExclTaxes = computed(() => {
  let total = 0;
  Object.values(productsTotal.value).forEach((product_total) => {
    total += parseFloat(product_total);
  })
  return parsePrice(total);
});

const totalTaxes = computed(() => {
  return parsePrice(totalExclTaxes.value*20/100);
});

const totalInclTaxes = computed(() => {
  return parsePrice(totalExclTaxes.value + totalTaxes.value);
});

const isCartSup100 = computed(() => {
  return totalInclTaxes.value >= 100;
});

const lackForShippingCosts = computed(() => {
  return !isCartSup100.value ? 100 - totalInclTaxes.value : 0;
});

provide('addProductToCart', addProduct);

onBeforeMount(() => {
  cartProducts.value.forEach((cartProduct) => {
    fetch(`/data/product${cartProduct.id}.json`)
        .then((response) => response.json())
        .then((product) => cartProduct.unit_price = product.unit_price);
  })
});
</script>

<template>
  <div>
    <h1 class="text-xl p-4 text-center uppercase mb-4 bg-sky-300 text-sky-800">Panier</h1>
    <div v-if="!isCartSup100">
      <p class="text-lg uppercase text-sky-400 text-center my-3 container mx-auto">
        Plus que {{ lackForShippingCosts }} € pour avoir les frais de port offert
      </p>
    </div>
    <table class="table-auto mx-auto">
      <thead>
        <tr class="bg-sky-300 text-sky-700">
          <th class="p-2">Nom</th>
          <th class="p-2">Description</th>
          <th class="p-2">Prix U.</th>
          <th class="p-2">Quantité</th>
          <th class="p-2">Prix total</th>
          <th class="p-2">#</th>
        </tr>
      </thead>
      <tbody>
      <TransitionGroup name="cart-products">
          <CartProduct v-for="product in cartProducts"
                       :key="product.id"
                       :product="product"
                       :product-total="productsTotal[product.id]"
                       v-model:product-quantity="product.quantity"
                       @remove="removeProduct"
                       bg-color="bg-blue-400"
                       :ref="(el) => { if (el) cartProductsRefs.push(el) }"
          >
            <template #name>
              <td class="p-3 m-3"><b><u>{{ product.name }}</u></b></td>
            </template>
          </CartProduct>
      </TransitionGroup>
        <tr>
          <td colspan="6" class="text-right">
            <AddProductToCart></AddProductToCart>
          </td>
        </tr>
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
      <tr>
        <td colspan="3"></td>
        <td colspan="2" class="pt-3">
          <button @click="orderMax" class="rounded bg-sky-600 px-2 py-1 text-sm font-semibold text-white shadow-sm">Commander le maximum</button>
        </td>
      </tr>
      </tfoot>
    </table>
  </div>
</template>

<style scoped>
 .cart-products-enter-active, .cart-products-leave-active {
  transition: all 0.5s;
}
.cart-products-enter-from, .cart-products-leave-to {
  opacity: 0;
  transform: translateY(30px);
}
.cart-products-leave-active {
  position: absolute;
}
</style>
