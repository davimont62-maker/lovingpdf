<script setup lang="ts">
const footerGroups = [
  {
    title: 'PDF Tools',
    links: [
      { label: 'Merge PDF', to: '/merge-pdf' },
      { label: 'Split PDF', to: '/split-pdf' },
      { label: 'Compress PDF', to: '/compress-pdf' },
      { label: 'Edit PDF', to: '/edit-pdf' }
    ]
  },
  {
    title: 'Convert',
    links: [
      { label: 'PDF to Word', to: '/pdf-to-word' },
      { label: 'Word to PDF', to: '/word-to-pdf' },
      { label: 'PDF to JPG', to: '/pdf-to-jpg' },
      { label: 'JPG to PDF', to: '/jpg-to-pdf' }
    ]
  },
  {
    title: 'Company',
    links: [
      { label: 'Pricing', to: '/pricing' },
      { label: 'Privacy Policy', to: '/privacy' },
      { label: 'GDPR', to: '/gdpr' },
      { label: 'Terms of Use', to: '/terms' }
    ]
  },
  {
    title: 'Account',
    links: [
      { label: 'Dashboard', to: '/dashboard' },
      { label: 'Files', to: '/files' },
      { label: 'Settings', to: '/settings' },
      { label: 'Upload History', to: '/upload-history' }
    ]
  }
]
</script>

<template>
  <footer class="site-footer">
    <div class="container footer-grid">
      <div class="footer-brand">
        <NuxtLink to="/" class="brand-mark footer-brand-mark">
          <span class="brand-icon">PDF</span>
          <span class="brand-text">Loving<span>PDF</span></span>
        </NuxtLink>
        <p>Free online PDF tools to make your documents work harder for you.</p>
      </div>

      <div v-for="group in footerGroups" :key="group.title" class="footer-column">
        <h3>{{ group.title }}</h3>
        <NuxtLink v-for="link in group.links" :key="link.label" :to="link.to">{{ link.label }}</NuxtLink>
      </div>
    </div>

    <div class="container footer-bottom">
      <p>&copy; 2026 LovingPDF. All rights reserved.</p>
    </div>
  </footer>
</template>
