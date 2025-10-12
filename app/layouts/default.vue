<template>
  <div class="flex min-h-screen flex-col">
    <main>
      <AppNavBar />
      <slot />
    </main>
  </div>
</template>

<style scoped>
header {
  background: #c4c2c2;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
footer {
  padding: 1rem 0;
  text-align: center;
  background: #999393;
}
</style>
