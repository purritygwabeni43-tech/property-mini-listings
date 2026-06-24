<script setup>
import { computed, ref } from 'vue'
import PropertyCards from '../components/PropertyCards.vue'

const searchQuery = ref('')
const sortAsc = ref(true)

const properties = ref([
  {
    id: 1,
    title: 'Sea Breeze Loft',
    location: 'Clifton, Cape Town',
    price: 3450000,
    type: 'suburban home',
    image:
      'https://i.ibb.co/JwtKXbsg/1st-Property.jpg" ',
    available: true,
    favorite: false,
  },
  {
    id: 2,
    title: 'modern beachfront home',
    location: 'Camps Bay, Cape Town',
    price: 610200,
    type: 'modern beach house',
    image:
      'https://i.ibb.co/BHyBMyHd/Modern-Beach-2nd-Property.webp',
    available: false,
    favorite: false,
  },
  {
    id: 3,
    title: 'single-family detached residential home',
    location: 'Sea Point, Cape Town',
    price: 2890000,
    type: 'residential home',
    image:
      'https://i.ibb.co/ZzMqpLDp/white-fence-family-house-3rd-property.jpg',
    available: true,
    favorite: false,
  },
  {
    id: 4,
    title: 'Harbour Hideaway',
    location: 'V&A Waterfront, Cape Town',
    price: 4950000,
    type: 'villa',
    image:
      'https://i.ibb.co/5hMk9G5m/white-paint-villa-marbella-monteros-4th-Property.jpg',
    available: true,
    favorite: false,
  },
  {
    id: 5,
    title: 'Sunset Penthouse',
    location: 'Green Point, Cape Town',
    price: 720000,
    type: 'loft apartment',
    image:
      'https://i.ibb.co/cq4qs8p/loft-apartment-5th-property.jpg ',
    available: false,
    favorite: false,
  },
  {
    id: 6,
    title: 'modern contemporary commercial building',
    location: 'Clifton, Cape Town',
    price: 15340000,
    type: 'commercial property',
    image:
      'https://i.ibb.co/rKNXL6mX/pontential-bar-lounge-6th-property.jpg',
    available: true,
    favorite: false,
  },
])

const normalizedSearch = computed(() => searchQuery.value.trim().toLowerCase())

const filteredProperties = computed(() => {
  const query = normalizedSearch.value
  return [...properties.value]
    .filter((property) => {
      if (!query) return true
      return (
        property.title.toLowerCase().includes(query) ||
        property.location.toLowerCase().includes(query)
      )
    })
    .sort((a, b) => (sortAsc.value ? a.price - b.price : b.price - a.price))
})

const propertyCount = computed(() => filteredProperties.value.length)
const totalCount = computed(() => properties.value.length)
const sortLabel = computed(() => (sortAsc.value ? 'Price: Low → High' : 'Price: High → Low'))

const toggleSort = () => {
  sortAsc.value = !sortAsc.value
}

const toggleFavorite = (id) => {
  const property = properties.value.find((item) => item.id === id)
  if (property) {
    property.favorite = !property.favorite
  }
}
</script>

<template>
  <main class="listing-page">
    <section class="hero-panel">
      <div>
        <img src="https://i.ibb.co/Xm3yxY6/HOMES-BEYOND.png" width="150px">
        <p class="eyebrow">Homes & Beyond</p>
        <h1>Curated Cape Town rentals for short stays</h1>
        <p class="subtitle">
          Browse premium coastal properties with fast filtering, sorting, and availability status.
        </p>
      </div>

      <div class="hero-meta">
        <p><strong>{{ totalCount }}</strong> curated properties</p>
        <p><strong>{{ propertyCount }}</strong> matching results</p>
      </div>
    </section>

    <section class="controls-panel">
      <label class="search-field">
        <span class="label-text">Search by title or location</span>
        <input
          v-model="searchQuery"
          type="search"
          placeholder="Search properties..."
          aria-label="Search properties"
        />
      </label>

      <div class="sort-group">
        <button type="button" class="sort-button" @click="toggleSort">
          {{ sortLabel }}
        </button>
        <div class="status-chip">
          {{ searchQuery ? 'Filtering active' : 'Browse all curated stays' }}
        </div>
      </div>
    </section>

    <PropertyCards :properties="filteredProperties" @toggle-favorite="toggleFavorite" />

    <section v-if="propertyCount === 0" class="empty-state">
      <strong>No properties match your search.</strong>
      <p>Try a different neighborhood or price range to see available listings.</p>
    </section>
  </main>
</template>

<style scoped>
main {
margin: 0;
}
.listing-page {
  display: grid;
  gap: 2rem;
  padding: 0.5rem 0;
}

.hero-panel {
  display: grid;
  gap: 1.75rem;
  padding: 1.5rem 1.25rem;
  border-radius: 24px;  
  background-color: #111827;
}

.eyebrow {
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #1d4ed8;
}

.hero-panel h1 {
  font-size: clamp(2rem, 2.2vw, 3rem);
  line-height: 1.05;
  max-width: 10ch;
}

.subtitle {
  max-width: 46rem;
  color: white
}

.hero-meta {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.hero-meta p {
  padding: 1rem 1.25rem;
  background: white;
  border-radius: 18px;
  box-shadow: 0 12px 32px rgba(15, 23, 42, 0.06);
  color: #111827;
  font-weight: 600;
}

.controls-panel {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1fr auto;
  align-items: end;
}

.search-field {
  display: grid;
  gap: 0.5rem;
}

.label-text {
  font-size: 0.9rem;
  color: #4b5563;
}

.search-field input {
  width: 100%;
  border: 1px solid rgba(148, 163, 184, 0.4);
  border-radius: 16px;
  background: var(--color-background-soft);
  padding: 1rem 1.25rem;
  font-size: 1rem;
  transition: border-color 0.25s ease;
}

.search-field input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.12);
}

.sort-group {
  display: grid;
  gap: 0.75rem;
  justify-items: end;
}

.sort-button {
  border: none;
  border-radius: 16px;
  padding: 1rem 1.25rem;
  color: white;
  background: #2563eb;
  cursor: pointer;
  font-weight: 600;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.sort-button:hover {
  transform: translateY(-1px);
  background: #1d4ed8;
}

.status-chip {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 1rem;
  border-radius: 999px;
  background: #eff6ff;
  color: #1d4ed8;
  font-size: 0.95rem;
}

.empty-state {
  padding: 1.5rem;
  border-radius: 24px;
  background: #f8fafc;
  text-align: center;
  color: #334155;
}

.empty-state strong {
  display: block;
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

@media (max-width: 720px) {
  .hero-meta {
    grid-template-columns: 1fr;
  }

  .controls-panel {
    grid-template-columns: 1fr;
    align-items: stretch;
  }

  .sort-group {
    justify-items: start;
  }
}
</style>
