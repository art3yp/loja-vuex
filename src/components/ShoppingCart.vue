<template>
  <div>
    <button @click="addProduct">Adicionar ao carrinho</button>
    <p>Total de itens: {{ totalItems }}</p>
  </div>
</template>

<script>
export default {
  computed: {
    totalItems() {
      return this.$store.getters.cartItemCount;
    }
  },
  methods: {
    addProduct() {
      this.$store.dispatch('addToCart', {
        name: "Produto X",
        price: 100
      });
    }
  }
};
</script>