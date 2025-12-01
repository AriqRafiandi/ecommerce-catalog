<template>
  <div id="app">
    <div class="main-container" :class="pageClass">
      
      <div class="bg-pattern" :class="pageClass"></div>

      <div class="card">
        
        <div v-if="loading" class="loader-container">
          <div class="loader"></div>
        </div>

        <div v-else-if="isProductAvailable" class="product-container">
          
          <div class="left-column">
            <img :src="product.image" :alt="product.title" class="product-image">
          </div>

          <div class="right-column">
            <h1 class="product-title" :class="textClass">{{ product.title }}</h1>
            
            <div class="sub-header">
              <span class="category">{{ product.category }}</span>
              <div class="rating">
                <span class="rating-score">{{ product.rating.rate }}/5</span>
                <div class="rating-circles">
                  <span 
                    v-for="n in 5" 
                    :key="n" 
                    class="circle" 
                    :class="[n <= Math.round(product.rating.rate) ? 'filled' : 'empty', textClass + '-bg']">
                  </span>
                </div>
              </div>
            </div>

            <hr />

            <p class="description">{{ product.description }}</p>
            
            <hr />

            <h2 class="price" :class="textClass">${{ product.price }}</h2>

            <div class="cta-buttons">
              <button class="btn-buy" :class="buttonClass">Buy now</button>
              <button class="btn-next" :class="borderClass" @click="nextProduct">Next product</button>
            </div>
          </div>
        </div>

        <div v-else class="unavailable-container">
          <div class="sad-face-overlay">
            <svg width="100" height="100" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"></circle>
              <path d="M16 16s-1.5-2-4-2-4 2-4 2"></path>
              <line x1="9" y1="9" x2="9.01" y2="9"></line>
              <line x1="15" y1="9" x2="15.01" y2="9"></line>
            </svg>
          </div>
          <div class="unavailable-text">
            <p>This product is unavailable to show</p>
          </div>
          <div class="cta-buttons centered">
            <button class="btn-next next-unavailable" @click="nextProduct">Next product</button>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      index: 15,           // Index awal produk (1-20)
      loading: false,     // Status loading
      product: null,      // Menyimpan data produk valid
      categoryType: ''    // 'men', 'women', atau 'unavailable'
    }
  },
  computed: {
    // Menentukan class untuk container utama (background)
    pageClass() {
      if (this.loading) return 'page-loader';
      return `page-${this.categoryType}`;
    },
    // Mengecek apakah produk valid untuk ditampilkan
    isProductAvailable() {
      return this.categoryType === 'men' || this.categoryType === 'women';
    },
    // Class dinamis untuk warna teks (judul, harga)
    textClass() {
      return this.categoryType === 'men' ? 'text-blue' : 'text-pink';
    },
    // Class dinamis untuk warna background tombol Buy Now
    buttonClass() {
      return this.categoryType === 'men' ? 'btn-blue' : 'btn-pink';
    },
    // Class dinamis untuk border tombol Next Product
    borderClass() {
      return this.categoryType === 'men' ? 'border-blue' : 'border-pink';
    }
  },
  methods: {
    // Fungsi untuk memanggil API
    async fetchProduct() {
      this.loading = true;
      try {
        const response = await fetch(`https://fakestoreapi.com/products/${this.index}`);
        const data = await response.json();

        // Logika sesuai instruksi:
        // Cek kategori, hanya simpan jika men/women.
        if (data.category === "men's clothing") {
          this.product = data;
          this.categoryType = 'men';
        } else if (data.category === "women's clothing") {
          this.product = data;
          this.categoryType = 'women';
        } else {
          // Jika kategori lain, jangan simpan data produk, set tipe ke unavailable
          this.product = null;
          this.categoryType = 'unavailable';
        }
      } catch (error) {
        console.error("Error fetching product:", error);
        this.categoryType = 'unavailable';
      } finally {
        this.loading = false;
      }
    },
    // Fungsi tombol Next
    nextProduct() {
      this.index++;
      // Reset index jika melebihi 20
      if (this.index > 20) {
        this.index = 1;
      }
      this.fetchProduct();
    }
  },
  mounted() {
    // Panggil produk pertama saat aplikasi dimuat
    this.fetchProduct();
  }
}
</script>

<style>
/* ========================================
  GLOBAL & VARIABLES (Color Palette)
  ========================================
*/
:root {
  /* Men's Palette (Biru) */
  --blue-primary: #002772;
  --blue-bg: #D6E6FF; /* Background Biru Muda */
  
  /* Women's Palette (Pink/Ungu) */
  --pink-primary: #720060;
  --pink-bg: #FDE2FF; /* Background Pink Muda */
  
  /* Unavailable Palette (Abu-abu) */
  --grey-bg: #DCDCDC;
  --grey-text: #3F3F3F;
  
  /* Neutrals */
  --white: #FFFFFF;
  --dark-text: #1E1E1E;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Inter', 'Helvetica Neue', Arial, sans-serif;
}

body {
  margin: 0;
}

/* ========================================
  LAYOUT UTAMA
  ========================================
*/
.main-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  width: 100%;
  position: relative;
  /* transition: background-color 0.5s ease; */
  background-color: var(--white);
}

/* Background Color Variants */
/* .page-men { background-color: var(--blue-bg); }
.page-women { background-color: var(--pink-bg); } */
/* .page-unavailable { background-color: var(--grey-bg); }
.page-loader { background-color: #f0f0f0; } */

/* Hiasan Background (Pattern di atas) */
.bg-pattern {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 60vh; /* Setengah atas berwarna lebih gelap/pattern */
  /* background-image: url('data:image/svg+xml;utf8,<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><rect width="100%" height="100%" fill="white" fill-opacity="0.05"/></svg>'); Simple texture placeholder */
  z-index: 0;
  transition: background-color 0.5s ease;
}
/* Terapkan Warna Dinamis HANYA ke Top Half */
.bg-pattern.page-men { 
    background-color: var(--blue-bg);
    /* box-shadow: 0 5px 15px rgba(0, 39, 114, 0.1);  */
}

.bg-pattern.page-women { 
    background-color: var(--pink-bg);
    /* box-shadow: 0 5px 15px rgba(114, 0, 96, 0.1);  */
}

/* Untuk unavailable, background atasnya bisa netral/sama dengan yang di bawah */
.bg-pattern.page-unavailable { 
    background-color: var(--grey-bg); 
}
.bg-pattern.page-loader { 
    background-color: #f0f0f0; 
}

/* ========================================
  CARD STYLING
  ========================================
*/
.card {
  background-color: var(--white);
  width: 90%;
  max-width: 1000px; /* Lebar kartu */
  height: 460px; /* Tinggi kartu fixed agar rapi saat ganti konten */
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  z-index: 1; /* Di atas background pattern */
  padding: 50px;
  display: flex;
  overflow: hidden;
  position: relative;
}

/* ========================================
  PRODUCT AVAILABLE LAYOUT (FLEX)
  ========================================
*/
.product-container {
  display: flex;
  width: 100%;
  height: 100%;
  gap: 40px;
}

.left-column {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}

.product-image {
  max-width: 80%;
  max-height: 400px;
  object-fit: contain;
}

.right-column {
  flex: 1.5; /* Sisi kanan lebih lebar sedikit */
  display: flex;
  flex-direction: column;
  justify-content: space-between; /* Agar tombol selalu di bawah */
}

/* Typography & Details */
.product-title {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 20px;
  line-height: 1.2;
}

.sub-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  color: #3F3F3F;
}

.category {
  text-transform: capitalize;
  font-size: 14px;
  color: #888;
}

.rating {
  display: flex;
  align-items: center;
  gap: 10px;
}

.rating-circles {
  display: flex;
  gap: 4px;
}

.circle {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  border: 1px solid;
}

.circle.empty {
  background-color: transparent;
  border-color: #ccc;
}
/* Warna lingkaran rating dinamis */
.circle.filled.text-blue-bg { background-color: var(--blue-primary); border-color: var(--blue-primary); }
.circle.filled.text-pink-bg { background-color: var(--pink-primary); border-color: var(--pink-primary); }


.description {
  font-size: 16px;
  color: #1E1E1E;
  line-height: 1.5;
  margin: 20px 0;
  flex-grow: 1; /* Isi ruang kosong */
  overflow-y: auto; /* Scroll jika deskripsi terlalu panjang */
  max-height: 150px;
}

.price {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 20px;
}

hr {
  border: none;
  border-top: 1px solid #E0E0E0;
  margin: 10px 0;
}

/* ========================================
  BUTTONS
  ========================================
*/
.cta-buttons {
  display: flex;
  gap: 20px;
}

button {
  flex: 1;
  padding: 12px 0;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.2s;
}

/* Base Styles for Buttons */
.btn-buy {
  color: white;
  border: none;
}

.btn-next {
  background-color: white;
  border: 2px solid;
}

/* Dynamic Button Colors */
.btn-blue { background-color: var(--blue-primary); }
.border-blue { border-color: var(--blue-primary); color: var(--blue-primary); }
.border-blue:hover { background-color: var(--blue-bg); }

.btn-pink { background-color: var(--pink-primary); }
.border-pink { border-color: var(--pink-primary); color: var(--pink-primary); }
.border-pink:hover { background-color: var(--pink-bg); }

/* Text Color Classes */
.text-blue { color: var(--blue-primary); }
.text-pink { color: var(--pink-primary); }

/* ========================================
  UNAVAILABLE STATE
  ========================================
*/
.unavailable-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg width='100%25' height='100%25' xmlns='http://www.w3.org/2000/svg'%3E%3Cdefs%3E%3Cpattern id='p' width='100' height='100' patternUnits='userSpaceOnUse'%3E%3C/pattern%3E%3C/defs%3E%3Crect width='100%25' height='100%25' fill='white'/%3E%3C/svg%3E");
}

.sad-face-overlay {
  font-size: 100px;
  color: #dcdcdc; /* Warna abu-abu pudar */
  margin-bottom: 20px;
}

.unavailable-text {
  font-size: 20px;
  color: #000;
  margin-bottom: 40px;
  text-align: center;
}

.next-unavailable {
  border: 2px solid #000;
  color: #000;
  background: white;
  width: 200px; /* Lebar tombol fixed */
}
.next-unavailable:hover {
  background-color: #eee;
}
.centered {
  justify-content: center;
}

/* ========================================
  LOADER
  ========================================
*/
.loader-container {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
}
.loader {
  border: 8px solid #f3f3f3;
  border-top: 8px solid #333;
  border-radius: 50%;
  width: 60px;
  height: 60px;
  animation: spin 1s linear infinite;
}
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

</style>