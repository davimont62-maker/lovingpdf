<script setup lang="ts">
const sections = [
  { title: 'Essential cookies', body: 'Explain login persistence, workspace sessions, and security-related browser storage in plain language.' },
  { title: 'Analytics preferences', body: 'Reserve space for optional analytics tracking and consent-based measurement categories.' },
  { title: 'Preference management', body: 'Show how users can revisit and update cookie choices later from inside the application.' }
]
</script>

<template>
  <LegalDocument
    eyebrow="Cookie policy"
    title="Cookie preferences and consent"
    intro="A visually integrated policy page that can later connect to a real cookie banner and granular consent controls."
    :sections="sections"
  />
</template>
