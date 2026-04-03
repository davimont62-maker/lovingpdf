<script setup lang="ts">
defineProps<{
  eyebrow: string
  title: string
  description: string
  primaryCta?: string
  secondaryCta?: string
  badge?: string
}>()
</script>

<template>
  <section class="inner-hero">
    <div class="container inner-hero-grid">
      <div class="inner-copy">
        <p class="eyebrow">{{ eyebrow }}</p>
        <h1>{{ title }}</h1>
        <p class="inner-description">{{ description }}</p>

        <div class="hero-actions">
          <button v-if="primaryCta" type="button" class="button button-primary">{{ primaryCta }}</button>
          <button v-if="secondaryCta" type="button" class="button button-light">{{ secondaryCta }}</button>
        </div>
      </div>

      <div class="hero-panel glass-panel">
        <div v-if="badge" class="soft-badge">{{ badge }}</div>
        <slot />
      </div>
    </div>
  </section>
</template>
