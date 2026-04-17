<script setup lang="ts">
defineProps<{
  title: string;
  items: string[];
  open: boolean;
}>();

defineEmits(["toggle"]);

const model = defineModel<string[]>({ required: true });
</script>

<template>
  <div class="accordion-item">
    <button class="accordion-header" @click="$emit('toggle')">
      <span>{{ title }}</span>
      <span class="arrow" :class="{ open }">▼</span>
    </button>

    <div class="accordion-content" v-if="open">
      <div class="checkbox-group">
        <label
          v-for="item in items"
          :key="item"
          class="checkbox-label"
        >
          <input type="checkbox" :value="item" v-model="model" />
          <span>{{ item }}</span>
        </label>
      </div>
    </div>
  </div>
</template>

<style scoped>
.checkbox-group {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 10px;
  margin-top: 8px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #374151;
  cursor: pointer;
}

.checkbox-label input {
  accent-color: #2563eb;
}
</style>