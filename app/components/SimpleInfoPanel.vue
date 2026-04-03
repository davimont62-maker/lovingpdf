<script setup lang="ts">
defineProps<{
  eyebrow: string
  title: string
  description: string
  primaryCta: string
  secondaryLabel?: string
  secondaryTo?: string
}>()
</script>

<template>
  <section class="auth-section">
    <div class="container auth-grid">
      <div class="auth-copy">
        <p class="eyebrow">{{ eyebrow }}</p>
        <h1>{{ title }}</h1>
        <p class="inner-description">{{ description }}</p>
        <div class="auth-benefits">
          <div class="auth-benefit">Clean status messaging</div>
          <div class="auth-benefit">Simple next actions</div>
          <div class="auth-benefit">Room for backend state later</div>
        </div>
      </div>

      <div class="auth-card glass-panel">
        <div class="info-icon">✓</div>
        <p class="info-panel-text">{{ description }}</p>
        <button type="button" class="button button-primary auth-button">{{ primaryCta }}</button>
        <NuxtLink v-if="secondaryLabel && secondaryTo" :to="secondaryTo" class="auth-link">{{ secondaryLabel }}</NuxtLink>
      </div>
    </div>
  </section>
</template>
