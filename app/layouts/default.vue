<template>
  <div>
    <main>
      <header>
        this is header
      </header>
      <!-- when having transitions for pages and using layouts sometimes
        the content or the slot spawns below the footer to prevent one can add a layout transition
        or perhaps add a wrapper like i did below this solved the issue

        solution - wrapper or layout transition
      -->
      <div>
        <slot />
      </div>
      <footer>
        this is footer
      </footer>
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
