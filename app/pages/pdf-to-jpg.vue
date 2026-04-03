<script setup lang="ts">
const features = [
  { title: 'Page-by-page rendering', text: 'Support exporting each page as an image set or a selected range only.' },
  { title: 'Resolution options', text: 'Give users control over image output quality for web or print use.' },
  { title: 'Archive delivery', text: 'Keep room for ZIP downloads and background rendering states.' }
]

const steps = ['Upload PDF', 'Choose image quality', 'Select page range', 'Download JPG images']
const stats = [
  { label: 'Formats', value: 'JPG set' },
  { label: 'Quality modes', value: '3' },
  { label: 'Export type', value: 'ZIP' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Convert PDF to JPG"
      title="Export PDF pages as high-quality JPG images"
      description="A focused page for page rendering and image delivery, consistent with the broader LovingPDF visual language."
      primary-cta="Export JPGs"
      secondary-cta="Select Pages"
      badge="Image workflow"
    >
      <ToolWorkspacePreview title="PDF to JPG" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Optimized for page rendering"
      description="This route gives users a specific destination for visual export rather than burying it inside a general convert page."
      :features="features"
    />
  </div>
</template>
