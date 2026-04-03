<script setup lang="ts">
const sections = [
  { title: 'Data export', body: 'Explain how users can request access to account-level and document-processing data through the product interface.' },
  { title: 'Deletion requests', body: 'Describe account deletion, temporary file retention, and what happens to related records after removal.' },
  { title: 'Regional hosting and retention', body: 'Outline EU-focused hosting expectations, deletion schedules, and encryption practices relevant to compliance.' }
]
</script>

<template>
  <LegalDocument
    eyebrow="GDPR compliance"
    title="GDPR rights and compliance controls"
    intro="A dedicated compliance page that supports the data export, deletion, retention, and regional hosting expectations in your specification."
    :sections="sections"
  />
</template>
