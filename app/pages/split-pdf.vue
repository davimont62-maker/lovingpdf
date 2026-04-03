<script setup lang="ts">
const features = [
  { title: 'Page range presets', text: 'Create simple presets for extracting specific pages, chapters, or custom intervals.' },
  { title: 'Visual document slicing', text: 'Preview thumbnails before confirming how each output file should be generated.' },
  { title: 'Flexible output naming', text: 'Reserve room for naming rules and backend-generated archives later on.' }
]

const steps = ['Upload a PDF', 'Pick pages or ranges', 'Create separate outputs', 'Download each split result']
const stats = [
  { label: 'Split modes', value: '4' },
  { label: 'Range presets', value: 'Custom' },
  { label: 'Output types', value: 'ZIP or PDF' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Split workflow"
      title="Extract pages or break large PDFs into smaller files"
      description="A structured splitting interface with page-range logic, thumbnail review, and reusable output settings."
      primary-cta="Split a PDF"
      secondary-cta="Preview Ranges"
      badge="Built for long documents"
    >
      <ToolWorkspacePreview title="Split planner" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Clear controls for complex documents"
      description="The page layout supports precise splitting operations without overwhelming the user."
      :features="features"
    />
  </div>
</template>
