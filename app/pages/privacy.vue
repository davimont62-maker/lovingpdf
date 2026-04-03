<script setup lang="ts">
const sections = [
  { title: 'What data we collect', body: 'Account data, billing metadata, file processing events, and support interactions are surfaced here in a user-readable legal format.' },
  { title: 'How files are handled', body: 'Temporary file storage, deletion windows, secure transfer language, and isolation per user can be communicated clearly on this page.' },
  { title: 'Your rights', body: 'This section can cover access, correction, deletion, and export rights to support GDPR-aligned data handling.' }
]
</script>

<template>
  <LegalDocument
    eyebrow="Privacy policy"
    title="Privacy and data handling"
    intro="A frontend-ready legal page for explaining how LovingPDF stores, processes, and deletes user and document data."
    :sections="sections"
  />
</template>
