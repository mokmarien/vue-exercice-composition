<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  product: {
    type: Object,
    required: true
  },
  productQuantity: {
    type: Number,
    required: true,
  },
  productTotal: {
    type: Number,
    required: true
  },
  bgColor: {
    type: String,
    default:'bg-sky-200'
  },
  currencySymbol: {
    type: String,
    default: '$'
  }
});

const emit = defineEmits(['update:productQuantity', 'remove']);

const quantity = ref(null);

const remove = () => {
  emit('remove', props.product.id);
};

const setMaxQuantityInStock = () => {
  quantity.value = Math.floor(Math.random() * 100);
};

defineExpose({
  setMaxQuantityInStock
});

watch(() => props.productQuantity, (newQuantity) => {
  quantity.value = newQuantity;
}, { immediate: true });

watch(quantity, (newQuantity) => {
  if (newQuantity <= 0) {
    remove();
  } else {
    emit('update:productQuantity', newQuantity);
  }
});
</script>

<template>
  <tr class="text-center" :class="[bgColor]">
    <slot name="name">
      <td class="p-3 m-3">{{ product.name }}</td>
    </slot>
    <slot name="description">
      <td class="p-3 m-3" v-html="product.description"></td>
    </slot>
    <slot name="description">
      <td class="p-3 m-3">{{ product.unit_price}} {{ currencySymbol }}</td>
    </slot>
    <slot name="quantity">
      <td class="p-3 m-3">
        <input type="number" v-model="quantity" min="0"/>
      </td>
    </slot>
    <slot name="total">
      <td class="p-3 m-3">{{ productTotal }} {{ currencySymbol }}</td>
    </slot>
    <slot name="delete">
      <td class="p-3 m-3 uppercase"><button @click="remove">x</button></td>
    </slot>
  </tr>
</template>

<style scoped>

</style>
