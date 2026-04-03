<script setup lang="ts">
const route = useRoute()
const isLanguageOpen = ref(false)

const primaryLinks = [
  { label: 'Merge PDF', to: '/merge-pdf' },
  { label: 'Split PDF', to: '/split-pdf' },
  { label: 'Compress PDF', to: '/compress-pdf' },
  { label: 'Edit PDF', to: '/edit-pdf' },
  { label: 'Sign PDF', to: '/sign-pdf' },
  { label: 'Convert', to: '/convert' }
]

const languageOptions = ['EN English', 'IT Italiano', 'FR Francais', 'DE Deutsch']

const isActiveRoute = (to: string) => {
  if (to === '/') {
    return route.path === '/'
  }

  return route.path === to || route.path.startsWith(`${to}/`)
}
</script>

<template>
  <header class="site-header">
    <div class="container header-inner">
      <NuxtLink to="/" class="brand-mark" aria-label="LovingPDF home">
        <span class="brand-icon">PDF</span>
        <span class="brand-text">Loving<span>PDF</span></span>
      </NuxtLink>

      <nav class="main-nav" aria-label="Primary">
        <NuxtLink
          v-for="link in primaryLinks"
          :key="link.label"
          :to="link.to"
          class="nav-link"
          :class="{ 'nav-link-active': isActiveRoute(link.to) }"
        >
          {{ link.label }}
        </NuxtLink>
      </nav>

      <div class="header-actions">
        <NuxtLink to="/dashboard" class="nav-link secondary-link" :class="{ 'nav-link-active': isActiveRoute('/dashboard') }">Dashboard</NuxtLink>
        <NuxtLink to="/pricing" class="nav-link secondary-link" :class="{ 'nav-link-active': isActiveRoute('/pricing') }">Pricing</NuxtLink>
        <NuxtLink to="/login" class="nav-link secondary-link" :class="{ 'nav-link-active': isActiveRoute('/login') }">Sign In</NuxtLink>
        <NuxtLink to="/register" class="button button-primary button-small">Get Started</NuxtLink>

        <div class="language-picker">
          <button
            class="language-button"
            type="button"
            @click="isLanguageOpen = !isLanguageOpen"
          >
            <span class="language-dot" />
            EN
          </button>

          <div v-if="isLanguageOpen" class="language-menu">
            <a
              v-for="option in languageOptions"
              :key="option"
              href="#"
              class="language-option"
            >
              {{ option }}
            </a>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>
