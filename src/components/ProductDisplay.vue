<template>
  <section>
    <section class="base-background">
      <div
          :class="{
        'gender-background':true,
        'background-men': isMen,
        'background-women': isWomen,
        'background-unavailable': isUnavailable}">
        <div class="bg-pattern"></div>
      </div>
    </section>

    <section class="product-base-background">
      <div class="product-container">
        <template v-if="isUnavailable">
          <div class="product-unavailable-wrapper">
            <img src="../assets/sad-face.png" alt="sad-face" class="product-unavailable-image">
            <div class="product-unavailable-content">
              <p class="product-unavailable-message">This product is unavailable to show</p>
              <button class="product-unavailable-next">Next Product</button>
            </div>
          </div>
        </template>
        <template v-else>
          <img src="../assets/image-men.png" class="product-image" alt="baju">
          <div class="product-information">
            <div class="product-information-top">
              <h1 :class="{'product-title': true, 'men-primary-text': isMen, 'women-primary-text': isWomen}">
                Mens Casual Slim Fit</h1>
              <div class="product-category-rating-container">
                <p class="product-category">men's clothing</p>
                <div class="product-rating-container">
                  <p class="product-rating-number">2.9/5</p>
                  <div class="product-rating-icon-container">
                    <div :class="{'product-rating-icon': true, 'product-rating-icon-men-active': isMen, 'product-rating-icon-women-active': isWomen}"></div>
                    <div :class="{'product-rating-icon': true, 'product-rating-icon-men-active': isMen, 'product-rating-icon-women-active': isWomen}"></div>
                    <div :class="{'product-rating-icon': true, 'product-rating-icon-men-active': isMen, 'product-rating-icon-women-active': isWomen}"></div>
                    <div :class="{'product-rating-icon': true, 'product-rating-icon-men-inactive': isMen, 'product-rating-icon-women-inactive': isWomen}"></div>
                    <div :class="{'product-rating-icon': true, 'product-rating-icon-men-inactive': isMen, 'product-rating-icon-women-inactive': isWomen}"></div>
                  </div>
                </div>
              </div>
              <p class="product-description">
                great outerwear jackets for Spring/Autumn/Winter, suitable for many occasions, such as working, hiking, camping, mountain/rock climbing, cycling, traveling or other outdoors. Good gift choice for you or your family member. A warm hearted love to Father, husband or son in this thanksgiving or Christmas Day.
              </p>
            </div>
            <div class="product-information-bottom">
              <p :class="{'product-price-men': isMen, 'product-price-women': isWomen}">$29.95</p>
              <div class="product-button-container">
                <button :class="{'product-buy-men': isMen, 'product-buy-women': isWomen}">Buy now</button>
                <button :class="{'product-next-men': isMen, 'product-next-women': isWomen}">Next
                  product
                </button>
              </div>
            </div>
          </div>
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
      isMen: true,
      isWomen: false,
      isUnavailable: false,
    };
  }
}
</script>

<style scoped>

</style>