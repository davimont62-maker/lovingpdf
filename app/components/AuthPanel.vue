<script setup lang="ts">
defineProps<{
  title: string
  subtitle: string
  cta: string
  alternateLabel: string
  alternateTo: string
}>()
</script>

<template>
  <section class="auth-section">
    <div class="container auth-grid">
      <div class="auth-copy">
        <p class="eyebrow">Account access</p>
        <h1>{{ title }}</h1>
        <p class="inner-description">{{ subtitle }}</p>
        <div class="auth-benefits">
          <div class="auth-benefit">Secure document history</div>
          <div class="auth-benefit">Fast access to editor sessions</div>
          <div class="auth-benefit">Billing and usage controls</div>
        </div>
      </div>

      <div class="auth-card glass-panel">
        <label class="input-group">
          <span>Email address</span>
          <input type="email" placeholder="you@example.com">
        </label>

        <label class="input-group">
          <span>Password</span>
          <input type="password" placeholder="Enter password">
        </label>

        <label class="input-group">
          <span>Workspace name</span>
          <input type="text" placeholder="LovingPDF team">
        </label>

        <button type="button" class="button button-primary auth-button">{{ cta }}</button>
        <NuxtLink to="/forgot-password" class="subtle-link">Forgot your password?</NuxtLink>
        <NuxtLink :to="alternateTo" class="auth-link">{{ alternateLabel }}</NuxtLink>
      </div>
    </div>
  </section>
</template>
