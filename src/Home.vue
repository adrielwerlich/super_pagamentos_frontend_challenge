<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import Mobile from "./components/Mobile.vue";
import Desktop from "./components/Desktop.vue";

const isMobile = ref(false);

const checkMobile = () => {
  isMobile.value = window.innerWidth < 768; // Tailwind's md breakpoint
};

onMounted(() => {
  checkMobile();
  window.addEventListener("resize", checkMobile);
});

onUnmounted(() => {
  window.removeEventListener("resize", checkMobile);
});
</script>

<template>
  <div v-if="isMobile" class="mobile-view">
    <Mobile />
  </div>
  <div v-else class="desktop-view">
    <Desktop />
  </div>
</template>

<style>

</style>
