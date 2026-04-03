<script setup lang="ts">
const files = [
  { name: 'Board Pack April.pdf', type: 'Edited PDF', size: '4.2 MB', updated: '5 mins ago' },
  { name: 'Legal Bundle.zip', type: 'Merged export', size: '18.7 MB', updated: '27 mins ago' },
  { name: 'Signed NDA.pdf', type: 'Signature file', size: '1.3 MB', updated: '2 hours ago' },
  { name: 'Portfolio Compressed.pdf', type: 'Compressed PDF', size: '6.1 MB', updated: 'Yesterday' }
]
</script>

<template>
  <section class="files-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">File management</p>
        <h1>Your document library</h1>
        <p>Preview, rename, export, and organize every file processed through the LovingPDF workspace.</p>
      </div>

      <div class="files-toolbar glass-panel">
        <button type="button" class="button button-primary">Upload new file</button>
        <button type="button" class="button button-light">Connect Drive</button>
        <button type="button" class="button button-light">Export selected</button>
      </div>

      <div class="files-list glass-panel">
        <div v-for="file in files" :key="file.name" class="library-row">
          <div class="library-file">
            <div class="tool-icon tool-coral">PDF</div>
            <div>
              <strong>{{ file.name }}</strong>
              <p>{{ file.type }}</p>
            </div>
          </div>
          <span>{{ file.size }}</span>
          <span>{{ file.updated }}</span>
          <div class="library-actions">
            <button type="button" class="button button-light button-small">Preview</button>
            <button type="button" class="button button-light button-small">Rename</button>
            <button type="button" class="button button-light button-small">Delete</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
