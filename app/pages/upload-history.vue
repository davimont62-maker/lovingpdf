<script setup lang="ts">
const uploads = [
  { name: 'pitch-deck.pdf', type: 'Upload complete', method: 'Browser upload', time: '2 mins ago' },
  { name: 'receipts-archive.zip', type: 'Converted to PDF', method: 'Google Drive', time: '34 mins ago' },
  { name: 'employment-contract.pdf', type: 'Signed document', method: 'Direct link', time: 'Today, 09:40' },
  { name: 'design-portfolio.pdf', type: 'Compressed export', method: 'Dropbox', time: 'Yesterday' }
]
</script>

<template>
  <section class="files-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">Upload history</p>
        <h1>Recent uploads and processing events</h1>
        <p>Track how files entered the platform, what action they triggered, and when they were last touched.</p>
      </div>

      <div class="files-list glass-panel top-gap">
        <div v-for="upload in uploads" :key="upload.name" class="library-row">
          <div class="library-file">
            <div class="tool-icon tool-indigo">UP</div>
            <div>
              <strong>{{ upload.name }}</strong>
              <p>{{ upload.type }}</p>
            </div>
          </div>
          <span>{{ upload.method }}</span>
          <span>{{ upload.time }}</span>
          <div class="library-actions">
            <button type="button" class="button button-light button-small">Open</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
