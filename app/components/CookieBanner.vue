<script setup lang="ts">
const isVisible = ref(true)
</script>

<template>
  <transition name="fade-rise">
    <div v-if="isVisible" class="cookie-banner glass-panel">
      <div>
        <strong>Cookie preferences</strong>
        <p>We use essential cookies for secure sessions and optional analytics to improve the product experience.</p>
      </div>

      <div class="cookie-actions">
        <NuxtLink to="/cookies" class="button button-light button-small">Learn more</NuxtLink>
        <button type="button" class="button button-light button-small" @click="isVisible = false">Only essential</button>
        <button type="button" class="button button-primary button-small" @click="isVisible = false">Accept all</button>
      </div>
    </div>
  </transition>
</template>
