<template>
  <TopNav :cartItemCount="cartItemCount" :products="products"/>
  
  <div class="main-container">
    
    <aside class="sidebar" v-if="$route.path === '/'">
      <FilterMenu 
        :categories="uniqueCategories" 
        :selectedCategory="currentCategory"
        :maxPriceLimit="highestProductPrice"  @filterUpdate="updateCategory"
        @priceUpdate="updatePrice" 
      />
    </aside>

    <main class="content" :class="{ 'full-width': $route.path !== '/' }">
      <router-view
        :products="productsForView" 
        :cartItems="cartItems"
        @addToCart="addToCart"
        @removeFromCart="removeFromCart"
        @submitOrder="submitOrder"
      ></router-view>
    </main>
  </div>
</template>

<script>
import TopNav from './components/TopNav.vue'
import FilterMenu from './components/FilterMenu.vue'

export default {
  name: 'App',
  components: {
    TopNav,
    FilterMenu
  },
  data() {
    return {
      cartItems: [],
      products: [],
      currentCategory: '',
      filterMinPrice: 0,
      filterMaxPrice: 10000
    }
  },
  computed: {
    cartItemCount() {
      return this.cartItems.reduce((total, item) => total + item.quantity, 0)
    },
    uniqueCategories() {
      const categories = this.products.map(p => p.category).filter(c => c);
      return [...new Set(categories)].sort();
    },
    highestProductPrice() {
      if (this.products.length === 0) return 9999;
      return Math.ceil(Math.max(...this.products.map(p => this.parsePrice(p.price))));
    },
    filteredProducts() {
      return this.products.filter(p => {
        const matchesCategory = this.currentCategory === '' || p.category === this.currentCategory;
        const price = this.parsePrice(p.price);
        const matchesPrice = price >= this.filterMinPrice && price <= this.filterMaxPrice;

        return matchesCategory && matchesPrice;
      });
    },
    productsForView() {
      if (this.$route.path === '/') {
        return this.filteredProducts;
      }
      return this.products;
    }
  },
  mounted() {
    this.getProducts();
    document.title = "Best Buy: Shop Online For Deals & Save | Best Buy Canada";
  },
  methods: {
    parsePrice(value) {
      const parsed = Number.parseFloat(value)
      return Number.isFinite(parsed) ? parsed : 0
    },
    // Update current category filter
    updateCategory(category) {
      this.currentCategory = category;
      if (this.$route.path !== '/') this.$router.push('/');
    },
    // Update price range filter
    updatePrice({ min, max }) {
      this.filterMinPrice = min;
      this.filterMaxPrice = max;
    },
    // Fetch products from backend
    getProducts() {
      fetch('/products')
        .then(response => response.json())
        .then(products => {
          this.products = products.map(p => ({
            ...p,
            image: `/products/${p.id}/image`
          }));
          const maxPrice = Math.ceil(Math.max(...this.products.map(p => this.parsePrice(p.price))));
          this.filterMaxPrice = maxPrice > 10000 ? maxPrice : 10000;
        })
        .catch(error => console.log(error))
    },
    // Add product to cart
    addToCart({ productId, quantity }) {
      const existingCartItem = this.cartItems.find(item => item.product.id == productId)
      if (existingCartItem) {
        existingCartItem.quantity += quantity
      } else {
        const product = this.products.find(product => product.id == productId)
        this.cartItems.push({ product, quantity })
      }
    },
    // Remove product from cart
    removeFromCart(index) {
      this.cartItems.splice(index, 1)
    },
    // Submit the full order after validation
    async submitOrder(checkoutData) {
      if (!checkoutData) return;

      const order = {
        customerId: Math.floor(Math.random() * 10000000000).toString(),
        items: this.cartItems.map(item => ({
            productId: item.product.id,
            quantity: item.quantity,
            price: item.product.price
        })),
        shipping: checkoutData.shipping,
        payment: checkoutData.payment,
        addressConfirmed: checkoutData.addressConfirmed 
      }

      try {
        const response = await fetch(`/order`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(order)
        })

        const rawBody = await response.text()
        const data = rawBody ? JSON.parse(rawBody) : {}

        if (response.ok) {
          this.cartItems = []
          alert('Order submitted successfully!')
          if (this.$route.path !== '/') this.$router.push('/')
          return
        }

        if (response.status === 409 && data.suggestion) {
          const useSuggestion = confirm(
            `We found a better match for your address:\n\n` +
            `Input: ${order.shipping.address1}, ${order.shipping.city}\n` +
            `Suggestion: ${data.suggestion.address1}, ${data.suggestion.city}, ${data.suggestion.postalCode}\n\n` +
            `Do you want to use the suggestion?`
          )

          if (useSuggestion) {
            checkoutData.shipping = { ...checkoutData.shipping, ...data.suggestion }
            checkoutData.addressConfirmed = true
            await this.submitOrder(checkoutData)
          } else {
            const forceOriginal = confirm('Do you want to use your original address anyway?')
            if (forceOriginal) {
              checkoutData.addressConfirmed = true
              await this.submitOrder(checkoutData)
            }
          }
          return
        }

        alert(`Error: ${data.error || 'Unknown error'}`)
      } catch (error) {
        console.log(error)
        alert('Network error occurred')
      }
    }
  },
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

body {
  background-color: #f9f9f9;
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  margin: 0;
  padding: 0;
}

#app {
  font-family: 'Roboto', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 120px;
}

.main-container {
  display: flex;
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px;
  gap: 20px;
  align-items: flex-start;
}

.sidebar {
  flex: 0 0 25%;
  max-width: 300px;
  position: sticky;
  top: 140px;
}

.content {
  flex: 1;
  min-width: 0;
}

.content.full-width {
  flex: 0 0 100%; 
  max-width: 100%;
}

.sidebar ul {
  flex-direction: column; 
}

@media (max-width: 768px) {
  .main-container {
    flex-direction: column;
  }
  .sidebar {
    flex: 0 0 100%;
    width: 100%;
    max-width: none;
    position: static;
    margin-bottom: 20px;
  }
}

footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background-color: #0a5620;
  color: #fff;
  padding: 1rem;
  margin: 0;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

ul {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
}

li {
  margin: 0 1rem;
}

button {
  padding: 10px;
  background-color: #0046BE;
  color: #fff;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  height: 42px;
}

button:hover {
 color: #ffe007;
}

button:active {
  background-color: #003691; 
  transform: translateY(1px);
}

.quantity-input {
  width: 50px;
  height: 30px;
  border: 1px solid #ccc;
  border-radius: 5px;
  padding: 5px;
  margin-right: 10px;
}
</style>