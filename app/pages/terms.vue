<script setup lang="ts">
const sections = [
  { title: 'Service scope', body: 'Describe the document tools, subscriptions, and general platform usage rules that apply to LovingPDF accounts.' },
  { title: 'Subscriptions and payments', body: 'Clarify free-plan limitations, premium billing cycles, renewals, and cancellation behavior.' },
  { title: 'Acceptable use', body: 'Set expectations around prohibited files, abuse prevention, and responsible usage of document-processing services.' }
]
</script>

<template>
  <LegalDocument
    eyebrow="Terms of use"
    title="Terms, subscriptions, and acceptable use"
    intro="A structured legal page designed to match the rest of the product instead of feeling visually disconnected."
    :sections="sections"
  />
</template>
