<script setup lang="ts">
const features = [
  { title: 'Consistent formatting flow', text: 'Explain how Word files are normalized before final PDF export.' },
  { title: 'Document source controls', text: 'Leave room for drag-drop, import from cloud, and reusable source presets.' },
  { title: 'Export confidence', text: 'Emphasize print-ready output and shareable results.' }
]

const steps = ['Upload DOCX or DOC', 'Choose output quality', 'Generate PDF', 'Download share-ready file']
const stats = [
  { label: 'Inputs', value: 'DOC / DOCX' },
  { label: 'Output', value: 'Print-ready PDF' },
  { label: 'Best for', value: 'Reports & forms' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Convert Word to PDF"
      title="Make office documents easier to share as PDF files"
      description="A polished single-purpose page for office-to-PDF conversion that fits naturally into the broader product suite."
      primary-cta="Convert to PDF"
      secondary-cta="Compare Quality"
      badge="Office workflow"
    >
      <ToolWorkspacePreview title="Word to PDF" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Focused on reliable office export"
      description="The layout supports future LibreOffice or backend conversion services without changing the user-facing flow."
      :features="features"
    />
  </div>
</template>
