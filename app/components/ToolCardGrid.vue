<script setup lang="ts">
const tools = [
  {
    title: 'Merge PDF',
    description: 'Combine PDFs in the order you want with the easiest PDF merger available.',
    accent: 'tool-coral',
    to: '/merge-pdf'
  },
  {
    title: 'Split PDF',
    description: 'Separate one page or a whole set for easy conversion into independent PDF files.',
    accent: 'tool-green',
    to: '/split-pdf'
  },
  {
    title: 'Compress PDF',
    description: 'Reduce file size while optimizing for maximal PDF quality.',
    accent: 'tool-blue',
    to: '/compress-pdf'
  },
  {
    title: 'PDF to Word',
    description: 'Turn your PDF files into easy-to-edit DOC and DOCX documents.',
    accent: 'tool-violet',
    to: '/pdf-to-word'
  },
  {
    title: 'Word to PDF',
    description: 'Make DOC and DOCX files easy to share by converting them to PDF.',
    accent: 'tool-pink',
    to: '/word-to-pdf'
  },
  {
    title: 'Sign PDF',
    description: 'Sign yourself or request electronic signatures from others.',
    accent: 'tool-indigo',
    to: '/sign-pdf'
  },
  {
    title: 'Edit PDF',
    description: 'Add text, images, shapes or freehand annotations to a PDF document.',
    accent: 'tool-orange',
    to: '/edit-pdf'
  },
  {
    title: 'Rotate PDF',
    description: 'Rotate your PDFs the way you need them, including batch adjustments.',
    accent: 'tool-mint',
    to: '/edit-pdf'
  }
]
</script>

<template>
  <section class="tools-section">
    <div class="container">
      <div class="section-heading">
        <p class="eyebrow">Popular workflow tools</p>
        <h2>All PDF Tools</h2>
        <p>Everything you need to be more productive and work smarter with documents.</p>
      </div>

      <div class="tools-grid">
        <NuxtLink v-for="tool in tools" :key="tool.title" :to="tool.to" class="tool-card tool-card-link">
          <div class="tool-icon" :class="tool.accent">{{ tool.title.slice(0, 2) }}</div>
          <h3>{{ tool.title }}</h3>
          <p>{{ tool.description }}</p>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
