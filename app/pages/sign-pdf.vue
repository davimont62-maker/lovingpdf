<script setup lang="ts">
const features = [
  { title: 'Self-sign and request mode', text: 'Switch easily between signing a document yourself and collecting signatures from others.' },
  { title: 'Reusable signature area', text: 'A consistent placement UI can later connect to real signing data and audit records.' },
  { title: 'Completion states', text: 'Show pending, completed, and declined statuses in a way that fits the same visual system.' }
]

const steps = ['Upload agreement', 'Place signature fields', 'Invite recipients or sign now', 'Track completion']
const stats = [
  { label: 'Signature modes', value: '2' },
  { label: 'Field types', value: '5' },
  { label: 'Audit trail', value: 'Ready' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Signature workflow"
      title="Sign PDFs and collect approvals with a calm, guided flow"
      description="A signing page that feels trustworthy, lightweight, and easy for teams to integrate into broader document workflows."
      primary-cta="Sign a PDF"
      secondary-cta="Request Signature"
      badge="Trusted by teams"
    >
      <ToolWorkspacePreview title="Signature request flow" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Ready for internal and external approvals"
      description="The design leaves space for signer identity, signing status, and backend webhook events later on."
      :features="features"
    />
  </div>
</template>
