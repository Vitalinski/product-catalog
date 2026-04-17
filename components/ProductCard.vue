<script setup lang="ts">
defineProps<{
  product: {
    name: string;
    manufacturer: string;
    price: number;
    description: string;
    category: string;
  };
}>();
</script>

<template>
  <div class="card">
    <span class="category-badge">{{ product.category }}</span>
    <div class="card-content">
      <p class="manufacturer">{{ product.manufacturer }}</p>
      <h3 class="card-title">{{ product.name }}</h3>
      <p class="description">{{ product.description }}</p>
    </div>
    <div class="card-footer">
      <span class="price">{{ product.price }} €</span>
      <button class="add-btn">Add to cart</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.06);
  border: 1px solid #f0f0f0;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
  border-color: #dbeafe;
}

.category-badge {
  position: absolute;
  top: 16px;
  right: 16px;
  background: #1e40af;
  color: white;
  font-size: 12px;
  font-weight: 600;
  padding: 5px 11px;
  border-radius: 9999px;
  text-transform: capitalize;
  z-index: 2;
}

.card-content {
  padding: 24px 20px 16px;
  flex: 1;
}

.manufacturer {
  font-size: 14px;
  color: #64748b;
  margin-bottom: 6px;
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  line-height: 1.35;
  color: #1f2937;
  margin-bottom: 12px;
}

.description {
  font-size: 16px;
  line-height: 1.5;
  color: #475569;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-footer {
  padding: 18px 20px;
  border-top: 1px solid #f1f5f9;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
}

.price {
  font-size: 20px;
  font-weight: 700;
  color: #1f2937;
}

.add-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.25s;
}

.add-btn:hover {
  background: #1d4ed8;
  transform: translateY(-1px);
}
</style>
