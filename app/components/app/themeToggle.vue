<script lang="ts" setup>
const colorMode = useColorMode();
// cannot update value by it self or it is not reccomended so we update preference
const isDark = computed({
  get() {
    return colorMode.value === "dark";
  },
  set(value) {
    colorMode.preference = value ? "dark" : "light";
  },
});
</script>

<template>
  <label class="swap swap-rotate">
    <!-- this hidden checkbox controls the state -->
    <input v-model="isDark" type="checkbox">

    <!-- sun icon -->
    <Icon name="tabler:sun" class="swap-on mx-4" size="24" />
    <Icon name="tabler:moon-filled" class="swap-off mx-4" size="24" />

  </label>
</template>
