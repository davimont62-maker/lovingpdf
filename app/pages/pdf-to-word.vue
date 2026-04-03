<script setup lang="ts">
const features = [
  { title: 'Text-first extraction', text: 'Prioritize readable output while explaining where complex layouts may need cleanup.' },
  { title: 'Editable document preview', text: 'Show what the converted DOCX is expected to retain before download.' },
  { title: 'Batch-ready workflow', text: 'Keep the layout ready for multiple files and background conversion status.' }
]

const steps = ['Upload PDF', 'Choose DOCX output', 'Run conversion', 'Open editable file in Word']
const stats = [
  { label: 'Output type', value: 'DOCX' },
  { label: 'Best for', value: 'Text-heavy PDFs' },
  { label: 'Batch ready', value: 'Yes' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Convert PDF to Word"
      title="Turn PDF documents into editable Word files"
      description="A dedicated conversion route for editable output, with room for backend file processing and result previews."
      primary-cta="Convert to Word"
      secondary-cta="See Output"
      badge="Popular conversion"
    >
      <ToolWorkspacePreview title="PDF to DOCX" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Designed for clean office handoff"
      description="This page gives your platform a more specific conversion entry point than the general convert hub."
      :features="features"
    />
  </div>
</template>
