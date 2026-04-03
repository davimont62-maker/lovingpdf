<script setup lang="ts">
const features = [
  { title: 'Smart page ordering', text: 'Arrange uploads with drag-and-drop sorting before sending the final merge job.' },
  { title: 'Batch upload queue', text: 'Handle multiple files in one panel while preserving naming and sequence rules.' },
  { title: 'Cloud-ready output', text: 'Leave space for your backend to connect Drive, Dropbox, and export destinations.' }
]

const steps = ['Upload multiple PDFs', 'Reorder pages and files', 'Preview output structure', 'Merge and download final PDF']
const stats = [
  { label: 'Avg merge time', value: '8s' },
  { label: 'Max batch size', value: '100 files' },
  { label: 'Export quality', value: 'Lossless' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Merge workflow"
      title="Combine PDF files into one polished document"
      description="A clean merge interface designed for speed, reordering, and future backend-powered processing."
      primary-cta="Start Merging"
      secondary-cta="See Workflow"
      badge="Most used tool"
    >
      <ToolWorkspacePreview title="Merge board" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Built for bulk document cleanup"
      description="This page gives your developer a clear frontend contract for merging files, previewing order, and exporting final bundles."
      :features="features"
    />
  </div>
</template>
