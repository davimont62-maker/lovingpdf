<script setup lang="ts">
defineProps<{
  title: string
  description: string
  features: Array<{ title: string; text: string }>
}>()
</script>

<template>
  <section class="feature-band">
    <div class="container">
      <div class="section-heading left-aligned">
        <h2>{{ title }}</h2>
        <p>{{ description }}</p>
      </div>

      <div class="feature-band-grid">
        <article v-for="feature in features" :key="feature.title" class="feature-panel glass-panel">
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.text }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
