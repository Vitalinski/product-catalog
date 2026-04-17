<script setup lang="ts">
import { ref, computed, watch } from "vue";
import products from "~/data/products.json";

import ProductCard from "~/components/ProductCard.vue";
import ProductsPagination from "~/components/ProductsPagination.vue";
import FiltersPanel from "~/components/filters/FiltersPanel.vue";

const ITEMS_PER_PAGE = 9;

const currentPage = ref(1);

const filters = ref({
  search: "",
  categories: [] as string[],
  manufacturers: [] as string[],
  minPrice: 0,
  maxPrice: 9999999,
});

const categories = computed(() => [
  ...new Set(products.map((p) => p.category)),
]);
const manufacturers = computed(() => [
  ...new Set(products.map((p) => p.manufacturer)),
]);

const minPriceGlobal = computed(() =>
  Math.min(...products.map((p) => Number(p.price))),
);
const maxPriceGlobal = computed(() =>
  Math.max(...products.map((p) => Number(p.price))),
);

const filteredProducts = computed(() => {
  return products.filter((p) => {
    const searchTerm = filters.value.search.toLowerCase().trim();

    const matchesSearch =
      !searchTerm ||
      p.name.toLowerCase().includes(searchTerm) ||
      p.manufacturer.toLowerCase().includes(searchTerm) ||
      p.description.toLowerCase().includes(searchTerm);

    const matchesCategory =
      filters.value.categories.length === 0 ||
      filters.value.categories.includes(p.category);

    const matchesManufacturer =
      filters.value.manufacturers.length === 0 ||
      filters.value.manufacturers.includes(p.manufacturer);

    const price = Number(p.price);

    const matchesPrice =
      price >= filters.value.minPrice && price <= filters.value.maxPrice;

    return (
      matchesSearch && matchesCategory && matchesManufacturer && matchesPrice
    );
  });
});

const totalPages = computed(() =>
  Math.ceil(filteredProducts.value.length / ITEMS_PER_PAGE),
);

const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * ITEMS_PER_PAGE;
  return filteredProducts.value.slice(start, start + ITEMS_PER_PAGE);
});

function handlePageChange(page: number) {
  currentPage.value = page;
}

watch(
  filters,
  () => {
    currentPage.value = 1;
  },
  { deep: true },
);
</script>

<template>
  <div class="container">
    <h1 class="title">Product Catalog</h1>
    <div class="page-grid">
      <FiltersPanel
        v-model="filters"
        :categories="categories"
        :manufacturers="manufacturers"
        :min-price="minPriceGlobal"
        :max-price="maxPriceGlobal"
      />
      <div v-if="paginatedProducts.length" class="products-grid">
        <ProductCard
          v-for="product in paginatedProducts"
          :key="product.name"
          :product="product"
        />
      </div>

      <div v-else class="empty">
        <h2 class="empty-title">No products found</h2>
        <p>Try changing the filters</p>
      </div>
    </div>
    <ProductsPagination
      v-if="totalPages > 1"
      :currentPage="currentPage"
      :totalPages="totalPages"
      @change="handlePageChange"
    />
  </div>
</template>
<style>
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 40px 20px;
}

.title {
  font-size: 32px;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 40px;
  text-align: center;
}

.page-grid {
  display: grid;
  gap: 16px;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
  height: fit-content;
}

.empty {
  text-align: center;
  margin-top: 40px;
  color: #6b7280;
}
.empty-title {
  margin-bottom: 4px;
}

@media (min-width: 992px) {
  .page-grid {
    grid-template-columns: 360px 1fr;
  }
}
</style>
