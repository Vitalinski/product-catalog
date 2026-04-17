<script setup lang="ts">
const model = defineModel<string>({ required: true });
</script>

<template>
  <div class="accordion-item">
    <div class="accordion-header search-header">
      <span>🔍 Search</span>
    </div>

    <div class="accordion-content">
      <input
        v-model="model"
        placeholder="Search by name, manufacturer or description..."
      />
    </div>
  </div>
</template>

<style scoped>
input {
  width: 100%;
  height: 44px;
  padding: 0 16px;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  font-size: 16px;
}

input:focus {
  border-color: #2563eb;
  outline: none;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}
</style>
