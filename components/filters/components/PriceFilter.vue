<script setup lang="ts">
defineProps<{
  open: boolean;
}>();

defineEmits(["toggle"]);

const min = defineModel<number | "">("min");
const max = defineModel<number | "">("max");
</script>

<template>
  <div class="accordion-item">
    <button class="accordion-header" @click="$emit('toggle')">
      <span>Price Range (€)</span>
      <span class="arrow" :class="{ open }">▼</span>
    </button>

    <div class="accordion-content" v-if="open">
      <div class="price-range">
        <input type="number" v-model="min" placeholder="Min" />
        <span class="dash">–</span>
        <input type="number" v-model="max" placeholder="Max" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.price-range {
  display: flex;
  align-items: center;
  gap: 12px;
}

.price-range input {
  flex: 1;
  min-width: 0;
  height: 42px;
  padding: 0 12px;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-align: center;
  font-size: 16px;
}

.price-range input:focus {
  border-color: #2563eb;
  outline: none;
}

.dash {
  color: #9ca3af;
  font-weight: 500;
  padding: 0 4px;
}
</style>
