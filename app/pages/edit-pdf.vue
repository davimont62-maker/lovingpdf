<script setup lang="ts">
const features = [
  { title: 'Annotation toolbar', text: 'Support text, highlights, shapes, links, signatures, and redaction in one balanced layout.' },
  { title: 'Form field support', text: 'Leave clear zones for text inputs, checkboxes, dropdowns, date fields, and signature fields.' },
  { title: 'Page management', text: 'Combine editing with reorder, rotate, delete, and insert actions from the same page.' }
]

const steps = ['Open document', 'Select editing tools', 'Apply form or page changes', 'Save and export new version']
const stats = [
  { label: 'Editor tools', value: '9+' },
  { label: 'Form controls', value: '6' },
  { label: 'Page actions', value: '5' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Editor module"
      title="Edit PDFs with text, signatures, shapes, and page controls"
      description="This page acts as the entry point into the platform’s most complex feature, matching the full editor scope in your spec."
      primary-cta="Open Editor"
      secondary-cta="Explore Tools"
      badge="Core product experience"
    >
      <ToolWorkspacePreview title="Editor launchpad" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Designed around the main product promise"
      description="The structure mirrors your long-term goal of a full PDF editor while staying clean enough for staged backend integration."
      :features="features"
    />
  </div>
</template>
