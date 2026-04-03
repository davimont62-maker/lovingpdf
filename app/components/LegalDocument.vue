<script setup lang="ts">
defineProps<{
  eyebrow: string
  title: string
  intro: string
  sections: Array<{ title: string; body: string }>
}>()
</script>

<template>
  <section class="legal-section">
    <div class="container legal-shell glass-panel">
      <p class="eyebrow">{{ eyebrow }}</p>
      <h1>{{ title }}</h1>
      <p class="inner-description">{{ intro }}</p>

      <div class="legal-stack">
        <article v-for="section in sections" :key="section.title" class="legal-block">
          <h2>{{ section.title }}</h2>
          <p>{{ section.body }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
