<template>
  <section>
    <section class="base-background">
      <div
          :class="{
        'gender-background':true,
        'background-men': isMenCategory,
        'background-women': isWomenCategory,
        'background-unavailable': !isProductAvailable}">
        <div class="bg-pattern"></div>
      </div>
    </section>

    <section class="product-base-background">
      <div class="product-container">
        <div class="loader" v-if="!loaded"></div>
        <template v-else>
          <template v-if="!isProductAvailable">
            <div class="product-unavailable-wrapper">
              <img src="../assets/sad-face.png" alt="sad-face" class="product-unavailable-image">
              <div class="product-unavailable-content">
                <p class="product-unavailable-message">This product is unavailable to show</p>
                <button @click="nextProduct" class="product-unavailable-next">Next Product</button>
              </div>
            </div>
          </template>
          <template v-else>
            <img :src="product.image" class="product-image" :alt="product.title"/>
            <div class="product-information">
              <div class="product-information-top">
                <h1 :class="{'product-title': true, 'men-primary-text': isMenCategory, 'women-primary-text': isWomenCategory}">
                  {{ product.title }}</h1>
                <div class="product-category-rating-container">
                  <p class="product-category">{{ product.category }}</p>
                  <div class="product-rating-container">
                    <p class="product-rating-number">{{ product.rating?.rate }}/5</p>
                    <div class="product-rating-icon-container">
                      <template v-for="n in 5" :key="n">
                        <div :class="getRatingIconClass(n, product.rating?.rate, isMenCategory, isWomenCategory)"></div>
                      </template>
                    </div>
                  </div>
                </div>
                <p class="product-description">
                  {{ product.description }}
                </p>
              </div>
              <div class="product-information-bottom">
                <p :class="{'product-price-men': isMenCategory, 'product-price-women': isWomenCategory}">$29.95</p>
                <div class="product-button-container">
                  <button :class="{'product-buy-men': isMenCategory, 'product-buy-women': isWomenCategory}">Buy now
                  </button>
                  <button @click="nextProduct"
                          :class="{'product-next-men': isMenCategory, 'product-next-women': isWomenCategory}">Next
                    product
                  </button>
                </div>
              </div>
            </div>
          </template>
        </template>
      </div>
    </section>

  </section>
</template>

<script>
export default {
  name: "ProductDisplay",
  data() {
    return {
      counter: 1,
      product: null,
      loaded: false,
    };
  },
  computed: {
    isMenCategory() {
      return this.product?.category === `men's clothing`;
    },
    isWomenCategory() {
      return this.product?.category === `women's clothing`;
    },
    isProductAvailable() {
      return this.isMenCategory || this.isWomenCategory;
    },
  },
  watch: {
    counter: {
      immediate: true,
      async handler(newVal) {
        this.loaded = false;
        this.product = null;
        try {
          const response = await fetch(`https://fakestoreapi.com/products/${newVal}`);
          if (!response.ok) {
            console.error("Failed to fetch product");
            this.product = {};
          } else {
            this.product = await response.json();
          }
        } catch (error) {
          console.error("Error fetching product:", error);
          this.product = {};
        } finally {
          this.loaded = true;
        }
      }
    }
  },
  methods: {
    nextProduct() {
      if (this.counter !== 20) {
        this.counter++;
      } else {
        this.counter = 1;
      }
    },
    getRatingIconClass(n, rate, isMen, isWomen) {
      const isActive = n <= Math.floor(rate || 0);
      return {
        'product-rating-icon': true,
        'product-rating-icon-men-active': isActive && isMen,
        'product-rating-icon-men-inactive': !isActive && isMen,
        'product-rating-icon-women-active': isActive && isWomen,
        'product-rating-icon-women-inactive': !isActive && isWomen,
      };
    },
  },
};
</script>

<style scoped>

</style>