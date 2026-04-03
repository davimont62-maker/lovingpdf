<script setup lang="ts">
const features = [
  { title: 'Conversion families', text: 'Group Word, JPG, Excel, and future format conversions in one consistent page.' },
  { title: 'Format-specific notes', text: 'Explain limitations and quality expectations depending on the source and destination file type.' },
  { title: 'Queue-friendly design', text: 'A card-based layout fits well with background processing and async status updates.' }
]

const steps = ['Choose source format', 'Upload file', 'Select output target', 'Convert and download']
const stats = [
  { label: 'Supported pairs', value: '8+' },
  { label: 'Output quality', value: 'High' },
  { label: 'Queue ready', value: 'Yes' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Conversion hub"
      title="Convert PDFs to office formats and back again"
      description="A unified conversion page for office files and image formats, designed to scale as more tools are added."
      primary-cta="Start Converting"
      secondary-cta="See Formats"
      badge="Conversion center"
    >
      <ToolWorkspacePreview title="Format converter" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="One framework for every conversion route"
      description="This page can support PDF to Word, Word to PDF, PDF to JPG, JPG to PDF, and the rest of your future conversion catalog."
      :features="features"
    />
  </div>
</template>
