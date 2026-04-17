<script setup lang="ts">
import { computed, ref, onMounted, onBeforeUnmount } from "vue";
import type { Item } from "~/types";

const props = defineProps<{
  currentPage: number;
  totalPages: number;
}>();

const emit = defineEmits<{
  (e: "change", page: number): void;
}>();


const MAX_VISIBLE_PAGES = 7;

const isMobile = ref(false);

const mobilePages = computed(() => {
  return [props.currentPage];
});

const desktopPages = computed<Item[]>(() => {
  const total = props.totalPages;
  const current = props.currentPage;

  if (total <= MAX_VISIBLE_PAGES) {
    return Array.from({ length: total }, (_, i) => i + 1);
  }

  const result: Item[] = [];

  result.push(1);

  const showLeftDots = current > 3;
  const showRightDots = current < total - 2;

  if (showLeftDots) result.push("...");

  const start = Math.max(2, current - 1);
  const end = Math.min(total - 1, current + 1);

  for (let i = start; i <= end; i++) {
    result.push(i);
  }

  if (showRightDots) result.push("...");

  result.push(total);

  return result;
});

function updateScreen() {
  isMobile.value = window.innerWidth < 640;
}

function goToPage(page: number) {
  if (page < 1 || page > props.totalPages) return;
  emit("change", page);
}

onMounted(() => {
  updateScreen();
  window.addEventListener("resize", updateScreen);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", updateScreen);
});
</script>

<template>
  <div class="pagination">
    <button
      class="page-btn"
      @click="goToPage(currentPage - 1)"
      :disabled="currentPage === 1"
    >
      ←
    </button>

    <template v-if="isMobile">
      <div class="mobile-info">{{ currentPage }} / {{ totalPages }}</div>
    </template>

    <template v-else>
      <button
        v-for="(page, idx) in desktopPages"
        :key="idx"
        class="page-btn"
        :class="{
          active: page === currentPage,
          dots: page === '...',
        }"
        @click="page !== '...' && goToPage(page as number)"
        :disabled="page === '...'"
      >
        {{ page }}
      </button>
    </template>

    <button
      class="page-btn"
      @click="goToPage(currentPage + 1)"
      :disabled="currentPage === totalPages"
    >
      →
    </button>
  </div>
</template>

<style scoped>
.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  margin-top: 40px;
  flex-wrap: nowrap;
}

.page-btn {
  border: 1px solid #e5e7eb;
  background: white;
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s;
  flex-shrink: 0;
}

.page-btn:hover {
  background: #f3f4f6;
}

.page-btn.active {
  background: #2563eb;
  color: white;
  border-color: #2563eb;
}

.page-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.page-btn.dots {
  cursor: default;
  background: transparent;
  border: none;
}

.mobile-info {
  padding: 8px 12px;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  background: white;
}
</style>
