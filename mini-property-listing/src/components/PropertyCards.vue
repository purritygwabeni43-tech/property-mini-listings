<script setup>
const props = defineProps({
  properties: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits(['toggle-favorite'])

const handleFavorite = (id) => {
  emit('toggle-favorite', id)
}
</script>

<template>
  <section class="cards-grid">
    <article
      v-for="property in props.properties"
      :key="property.id"
      class="property-card"
    >
      <div class="card-image">
        <img :src="property.image" :alt="property.title" />
        <button
          type="button"
          class="bookmark-btn"
          :aria-pressed="property.favorite"
          @click="handleFavorite(property.id)"
        >
          <span v-if="property.favorite">♥</span>
          <span v-else>♡</span>
        </button>
        <span v-if="!property.available" class="availability-badge">Not Available</span>
      </div>

      <div class="card-content">
        <div class="card-meta">
          <span class="type-pill">{{ property.type }}</span>
          <span class="location">{{ property.location }}</span>
        </div>

        <h2>{{ property.title }}</h2>

        <div class="card-row">
          <strong>R {{ property.price.toLocaleString() }}</strong>
          <span :class="['status-label', property.available ? 'available' : 'unavailable']">
            {{ property.available ? 'Ready to Purchase' : 'Purchased' }}
          </span>
        </div>
      </div>
    </article>
  </section>
</template>

<style scoped>
.cards-grid {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  grid-template-columns: repeat(3,1fr);
}

.property-card {
  display: grid;
  gap: 1rem;
  border: 1px solid rgba(148, 163, 184, 0.22);
  border-radius: 28px;
  background: white;
  overflow: hidden;
  box-shadow: 0 18px 45px rgba(15, 23, 42, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.property-card:hover{
    transform: scale(1.05);
box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
}
.property-card{
     background: linear-gradient(
    -45deg,
    orange,
    grey,
    white,
    white,
    grey,
    orange
  );
  background-size: 400% 400%;
  animation: gradientFade 15s ease infinite;
}

@keyframes gradientFade {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.card-image {
  position: relative;
  min-height: 220px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}

.property-card:hover img {
  transform: scale(1.03);
}

.bookmark-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 44px;
  height: 44px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.92);
  color: #ef4444;
  font-size: 1.2rem;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 28px rgba(15, 23, 42, 0.12);
}

.availability-badge {
  position: absolute;
  left: 1rem;
  top: 1rem;
  padding: 0.65rem 0.9rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.92);
  color: #111827;
  font-size: 0.85rem;
  font-weight: 700;
}

.card-content {
  padding: 1.4rem 1.5rem 1.6rem;
  display: grid;
  gap: 1rem;
}

.card-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  color: #475569;
  font-size: 0.95rem;
}

.type-pill {
  padding: 0.55rem 0.9rem;
  border-radius: 999px;
  background: #eff6ff;
  color: #1d4ed8;
  font-weight: 700;
}

.location {
  color: #64748b;
}

.card-content h2 {
  font-size: 1.2rem;
  line-height: 1.25;
  color: #111827;
}

.card-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  color: #334155;
}

.status-label {
  padding: 0.55rem 0.9rem;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 700;
}

.status-label.available {
  background: #ecfdf5;
  color: #166534;
}

.status-label.unavailable {
  background: #fef2f2;
  color: #b91c1c;
}
</style>
