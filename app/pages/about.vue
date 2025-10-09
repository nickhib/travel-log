<script setup lang="ts">
definePageMeta({
  pageTransition: {
    name: "rotate",
  },
});
</script>

<template>
  <div>
    <h1>About page</h1>
    <button class="btn btn-secondary">
      <Icon name="tabler:map" size="32" />
      <NuxtLink to="/">
        Home Page
      </NuxtLink>
    </button>
  </div>
</template>
