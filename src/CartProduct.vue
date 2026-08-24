<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
 product: {
      type: Object,
      required: true
    },
    productTotal: {
      type: Number,
      required: true
    },
    bgColor: {
      type: String,
      default: 'bg-yellow-200'
    },
    currencySymbol: {
      type: String,
      default: '€'
    }
}
)
</script>
<template>
  <tr class="text-center" :class="[bgColor]">
    <slot name="name">
        <td class="p-2">{{ product.name }}</td>
    </slot>
   
    <slot name="description">
        <td class="p-2" v-html="product.description"></td>
    </slot>
   
    <slot name="price">    
         <td class="p-2">{{ product.unit_price }} {{ currencySymbol }}</td>
    </slot>

    <slot name="quantity">
        <td class="p-2">{{ product.quantity }}</td>
    </slot>
    <slot name="total"> 
         <td class="p-2">{{ productTotal }} {{ currencySymbol }}</td>
    </slot>
  </tr>   
</template>

<style scoped>

</style>
