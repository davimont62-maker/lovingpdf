<script setup lang="ts">
const features = [
  { title: 'Image ordering', text: 'Support drag-and-drop sequencing before building the final PDF document.' },
  { title: 'Page layout presets', text: 'Leave room for margins, fit modes, and page-size selection.' },
  { title: 'Multi-image assembly', text: 'Handle mobile scans, product shots, or signed pages in one clean flow.' }
]

const steps = ['Upload JPG images', 'Arrange order', 'Choose page settings', 'Create PDF']
const stats = [
  { label: 'Input type', value: 'JPG / JPEG' },
  { label: 'Layout modes', value: 'Fit / Fill / Auto' },
  { label: 'Output', value: 'Single PDF' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Convert JPG to PDF"
      title="Combine images into a clean PDF document"
      description="A dedicated page for scan assembly and image-to-document workflows, ready for future backend logic."
      primary-cta="Create PDF"
      secondary-cta="Adjust Layout"
      badge="Scan workflow"
    >
      <ToolWorkspacePreview title="JPG to PDF" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Ideal for scans and visual documents"
      description="This route makes it easier to market and organize one of the platform’s most common conversion needs."
      :features="features"
    />
  </div>
</template>
