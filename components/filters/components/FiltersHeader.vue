<script setup lang="ts">
defineProps<{
  isMainOpen: boolean;
}>();

defineEmits(["toggleMain", "clear"]);
</script>

<template>
  <div class="filters-header desktop">
    <h2>Filters</h2>
    <button @click="$emit('clear')" class="clear-btn">Clear all</button>
  </div>

  <div class="main-filter-header mobile" @click="$emit('toggleMain')">
    <h2>Filters</h2>
    <span class="main-arrow" :class="{ open: isMainOpen }">▼</span>
  </div>
</template>

<style scoped>
.filters-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
}

.filters-header h2 {
  font-size: 20px;
  font-weight: 600;
  color: #1f2937;
  margin: 0;
}

.clear-btn {
  color: #ef4444;
  font-size: 14px;
  font-weight: 500;
  background: none;
  border: none;
  cursor: pointer;
}

.clear-btn:hover {
  text-decoration: underline;
}

.desktop {
  display: flex;
}
.mobile {
  display: none;
}

@media (max-width: 992px) {
  .desktop {
    display: none;
  }
  .mobile {
    display: flex;
  }

  .main-filter-header {
    padding: 16px 20px;
    background: #f8fafc;
    border-radius: 12px;
    font-size: 18px;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .main-arrow {
    transition: transform 0.3s ease;
  }

  .main-arrow.open {
    transform: rotate(180deg);
  }
}
</style>
