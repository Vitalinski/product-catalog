<script setup lang="ts">
import { ref, watch } from "vue";

import FiltersHeader from "./components/FiltersHeader.vue";
import SearchFilter from "./components/SearchFilter.vue";
import CheckboxFilter from "./components/CheckboxFilter.vue";
import PriceFilter from "./components/PriceFilter.vue";

const filters = defineModel<{
  search: string;
  categories: string[];
  manufacturers: string[];
  minPrice: number;
  maxPrice: number;
}>({ required: true });

const props = defineProps<{
  categories: string[];
  manufacturers: string[];
  minPrice: number;
  maxPrice: number;
}>();

const isMainOpen = ref(false);
const openSections = ref<Set<string>>(new Set(["search"]));

const search = ref(filters.value.search);
const minPriceLocal = ref<number | "">("");
const maxPriceLocal = ref<number | "">("");

const toggleSection = (section: string) => {
  if (openSections.value.has(section)) {
    openSections.value.delete(section);
  } else {
    openSections.value.add(section);
  }
};

const isOpen = (section: string) => openSections.value.has(section);

// debounce
function debounce<T extends (...args: any[]) => void>(fn: T, delay = 300) {
  let timeout: ReturnType<typeof setTimeout>;
  return (...args: Parameters<T>) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn(...args), delay);
  };
}

const updateSearch = debounce((val: string) => {
  filters.value.search = val;
}, 300);

const updateMinPrice = debounce((val: number | "") => {
  filters.value.minPrice = val === "" ? 0 : Number(val);
}, 300);

const updateMaxPrice = debounce((val: number | "") => {
  filters.value.maxPrice = val === "" ? 9999999 : Number(val);
}, 300);

function clearFilters() {
  filters.value.search = "";
  filters.value.categories = [];
  filters.value.manufacturers = [];
  filters.value.minPrice = props.minPrice;
  filters.value.maxPrice = 9999999;

  search.value = "";
  minPriceLocal.value = "";
  maxPriceLocal.value = "";
}

watch(search, updateSearch);
watch(minPriceLocal, updateMinPrice);
watch(maxPriceLocal, updateMaxPrice);
</script>

<template>
  <div class="filters-panel">
    <FiltersHeader
      :isMainOpen="isMainOpen"
      @toggleMain="isMainOpen = !isMainOpen"
      @clear="clearFilters"
    />

    <div class="filters-content" :class="{ 'mobile-hidden': !isMainOpen }">
      <SearchFilter v-model="search" />

      <CheckboxFilter
        title="Categories"
        :items="props.categories"
        v-model="filters.categories"
        :open="isOpen('categories')"
        @toggle="toggleSection('categories')"
      />

      <CheckboxFilter
        title="Manufacturers"
        :items="props.manufacturers"
        v-model="filters.manufacturers"
        :open="isOpen('manufacturers')"
        @toggle="toggleSection('manufacturers')"
      />

      <PriceFilter
        v-model:min="minPriceLocal"
        v-model:max="maxPriceLocal"
        :open="isOpen('price')"
        @toggle="toggleSection('price')"
      />
    </div>
  </div>
</template>

<style>
.filters-panel {
  background: #fff;
  border-radius: 16px;
  padding: 8px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.06);
  border: 1px solid #f0f0f0;
}

.accordion-item {
  border-bottom: 1px solid #f0f0f0;
}

.accordion-header {
  width: 100%;
  padding: 16px 20px;
  background: none;
  border: none;
  text-align: left;
  font-size: 16px;
  font-weight: 600;
  color: #374151;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.accordion-header:hover {
  background: #f8fafc;
}

.arrow {
  transition: transform 0.3s ease;
  font-size: 12px;
}

.arrow.open {
  transform: rotate(180deg);
}

.accordion-content {
  padding: 0 20px 20px;
}

@media (max-width: 992px) {
  .filters-panel {
    padding: 0;
  }

  .mobile-hidden {
    display: none;
  }
}
</style>
