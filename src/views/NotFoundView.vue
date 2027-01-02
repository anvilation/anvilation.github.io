<script setup lang="ts">
import AngryUnicorn from '@/components/AngryUnicorn.vue'
</script>
<template>
  <main class="hero min-h-screen main-bg">
    <div class="hero-overlay"></div>
    <div class="hero-content text-neutral-content text-center">
      <div class="max-w-md">
        <AngryUnicorn />
        <h1 class="mb-5 text-5xl font-bold">404</h1>
        <p class="mb-5">
          We couldn’t find that page. Check the address for typos, or head back to the home page.
        </p>
        <RouterLink to="/" class="btn">Go to the home page</RouterLink>
      </div>
    </div>
  </main>
</template>

<style></style>
