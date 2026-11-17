<script setup>
import { computed, ref } from 'vue'

const categories = ['All pieces', 'Furniture', 'Lighting', 'Ceramics', 'Textiles']
const activeCategory = ref('All pieces')
const sortBy = ref('featured')
const searchOpen = ref(false)
const searchQuery = ref('')
const bagCount = ref(0)
const favorites = ref([])

const products = [
  {
    id: 1,
    name: 'Sculpted lounge chair',
    category: 'Furniture',
    price: 890,
    note: 'Oak & natural linen',
    image:
      'https://images.unsplash.com/photo-1598300056393-4aac492f4344?auto=format&fit=crop&w=900&q=85',
    tone: 'sand',
    badge: 'Bestseller',
  },
  {
    id: 2,
    name: 'Forma table lamp',
    category: 'Lighting',
    price: 245,
    note: 'Hand-finished ceramic',
    image:
      'https://images.unsplash.com/photo-1507473885765-e6ed057f782c?auto=format&fit=crop&w=900&q=85',
    tone: 'rose',
  },
  {
    id: 3,
    name: 'Everyday stoneware set',
    category: 'Ceramics',
    price: 68,
    note: 'Set of four · Chalk',
    image:
      'https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?auto=format&fit=crop&w=900&q=85',
    tone: 'clay',
    badge: 'New',
  },
  {
    id: 4,
    name: 'Cloud-knit throw',
    category: 'Textiles',
    price: 155,
    note: 'Recycled cotton · Oat',
    image:
      'https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=900&q=85',
    tone: 'sage',
  },
  {
    id: 5,
    name: 'Lowline side table',
    category: 'Furniture',
    price: 420,
    note: 'Solid ash · Natural',
    image:
      'https://images.unsplash.com/photo-1499933374294-4584851497cc?auto=format&fit=crop&w=900&q=85',
    tone: 'clay',
  },
  {
    id: 6,
    name: 'Pebble bud vase',
    category: 'Ceramics',
    price: 42,
    note: 'Hand-thrown stoneware',
    image:
      'https://images.unsplash.com/photo-1610701596007-11502861dcfa?auto=format&fit=crop&w=900&q=85',
    tone: 'rose',
  },
  {
    id: 7,
    name: 'Stillwater pendant',
    category: 'Lighting',
    price: 360,
    note: 'Brushed brass & linen',
    image:
      'https://images.unsplash.com/photo-1507473885765-e6ed057f782c?auto=format&fit=crop&w=900&q=85',
    tone: 'sage',
  },
  {
    id: 8,
    name: 'Loom cushion cover',
    category: 'Textiles',
    price: 78,
    note: 'Linen blend · Moss',
    image:
      'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?auto=format&fit=crop&w=900&q=85',
    tone: 'sand',
  },
]

const visibleProducts = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()
  const filtered = products.filter((product) => {
    const matchesCategory =
      activeCategory.value === 'All pieces' ||
      product.category === activeCategory.value
    const matchesSearch =
      !query ||
      `${product.name} ${product.category} ${product.note}`
        .toLowerCase()
        .includes(query)
    return matchesCategory && matchesSearch
  })

  if (sortBy.value === 'price-low') return [...filtered].sort((a, b) => a.price - b.price)
  if (sortBy.value === 'price-high') return [...filtered].sort((a, b) => b.price - a.price)
  return filtered
})

function toggleFavorite(id) {
  favorites.value = favorites.value.includes(id)
    ? favorites.value.filter((favorite) => favorite !== id)
    : [...favorites.value, id]
}
</script>

<template>
  <div class="storefront">
    <div class="announcement">
      <span>Thoughtful things, made to last.</span>
      <a href="#collection">Complimentary shipping over $150 <span aria-hidden="true">↗</span></a>
    </div>

    <header class="site-header">
      <a class="wordmark" href="#" aria-label="Sunday Supply home">sunday<span>®</span></a>

      <nav class="main-nav" aria-label="Main navigation">
        <a class="nav-link active" href="#collection">Shop</a>
        <a class="nav-link" href="#story">Our approach</a>
        <a class="nav-link" href="#newsletter">Journal</a>
      </nav>

      <div class="header-actions">
        <label v-if="searchOpen" class="search-field">
          <span class="sr-only">Search products</span>
          <input v-model="searchQuery" autofocus placeholder="Search the collection" />
        </label>
        <button
          class="icon-button search-toggle"
          type="button"
          :aria-label="searchOpen ? 'Close search' : 'Open search'"
          @click="searchOpen = !searchOpen; searchQuery = ''"
        >
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <circle cx="10.8" cy="10.8" r="6.8" />
            <path d="m16 16 4.5 4.5" />
          </svg>
        </button>
        <button class="bag-button" type="button" aria-label="Shopping bag">
          Bag <span>{{ bagCount }}</span>
        </button>
      </div>
    </header>

    <main>
      <section class="category-hero" aria-labelledby="page-title">
        <div class="hero-copy">
          <div class="breadcrumbs"><a href="#">Home</a><span>/</span><span>Living</span></div>
          <p class="eyebrow"><span class="eyebrow-line"></span> The Sunday edit · No. 04</p>
          <h1 id="page-title">A softer place<br /><em>to land.</em></h1>
          <p class="hero-description">
            Considered pieces for the rooms we return to. Made for slow mornings, open windows,
            and staying in a little longer.
          </p>
          <a class="text-link" href="#collection">Explore the collection <span aria-hidden="true">↓</span></a>
        </div>
        <div class="hero-image-wrap">
          <img
            class="hero-image"
            src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=1800&q=90"
            alt="Sunlit living room with a relaxed linen sofa and natural wood furniture"
          />
          <div class="image-caption"><span>01 / 04</span><span>Slow living, naturally</span></div>
          <div class="hero-stamp" aria-hidden="true"><span>MADE FOR</span><span>THE EVERYDAY</span><span class="stamp-sun">✳</span></div>
        </div>
      </section>

      <section id="collection" class="collection-section" aria-labelledby="collection-title">
        <div class="section-topline">
          <div>
            <p class="eyebrow">Good things for home</p>
            <h2 id="collection-title">The living edit <span>({{ visibleProducts.length }})</span></h2>
          </div>
          <p class="collection-note">Objects with a little more thought<br />and a lot more feeling.</p>
        </div>

        <div class="collection-toolbar">
          <div class="category-tabs" aria-label="Filter by category">
            <button
              v-for="category in categories"
              :key="category"
              type="button"
              :class="{ selected: activeCategory === category }"
              :aria-pressed="activeCategory === category"
              @click="activeCategory = category"
            >
              {{ category }}
            </button>
          </div>
          <label class="sort-control">
            <span>Sort by</span>
            <select v-model="sortBy" aria-label="Sort products">
              <option value="featured">Featured</option>
              <option value="price-low">Price: low to high</option>
              <option value="price-high">Price: high to low</option>
            </select>
            <svg viewBox="0 0 16 16" fill="none" aria-hidden="true">
              <path d="m4 6 4 4 4-4" />
            </svg>
          </label>
        </div>

        <div v-if="visibleProducts.length" class="product-grid">
          <article v-for="(product, index) in visibleProducts" :key="product.id" class="product-card">
            <div class="product-image" :class="`tone-${product.tone}`">
              <img :src="product.image" :alt="product.name" loading="lazy" />
              <span v-if="product.badge" class="product-badge">{{ product.badge }}</span>
              <button
                class="favorite-button"
                type="button"
                :aria-label="favorites.includes(product.id) ? `Remove ${product.name} from favorites` : `Add ${product.name} to favorites`"
                :aria-pressed="favorites.includes(product.id)"
                @click="toggleFavorite(product.id)"
              >
                <svg viewBox="0 0 24 24" :class="{ favorited: favorites.includes(product.id) }" aria-hidden="true">
                  <path d="M20.8 8.7c0 4.2-8.8 10-8.8 10s-8.8-5.8-8.8-10a4.7 4.7 0 0 1 8.8-2.2 4.7 4.7 0 0 1 8.8 2.2Z" />
                </svg>
              </button>
              <button class="quick-add" type="button" @click="bagCount++">
                Add to bag <span aria-hidden="true">+</span>
              </button>
              <span class="product-index">0{{ index + 1 }}</span>
            </div>
            <div class="product-info">
              <div>
                <p class="product-category">{{ product.category }}</p>
                <h3>{{ product.name }}</h3>
                <p class="product-note">{{ product.note }}</p>
              </div>
              <span class="product-price">${{ product.price }}</span>
            </div>
          </article>
        </div>
        <div v-else class="empty-state">
          <p class="eyebrow">Nothing here just yet</p>
          <h3>No pieces found.</h3>
          <p>Try another search or browse all of our considered homewares.</p>
          <button type="button" @click="activeCategory = 'All pieces'; searchQuery = ''">View all pieces</button>
        </div>

        <div class="collection-footer">
          <span>01 — 0{{ Math.ceil(visibleProducts.length / 4) || 1 }}</span>
          <span>Made slowly. Kept forever.</span>
          <a href="#collection">Back to top <span aria-hidden="true">↑</span></a>
        </div>
      </section>

      <section id="story" class="story-strip">
        <span class="story-star" aria-hidden="true">✳</span>
        <p>Better things, <em>fewer of them.</em></p>
        <a href="#newsletter">A little about us <span aria-hidden="true">↗</span></a>
      </section>
    </main>

    <footer id="newsletter" class="site-footer">
      <a class="wordmark footer-wordmark" href="#">sunday<span>®</span></a>
      <p>For home, and the good things in it.</p>
      <span class="copyright">© Sunday Supply 2025</span>
    </footer>
  </div>
</template>
