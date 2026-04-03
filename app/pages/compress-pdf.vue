<script setup lang="ts">
const features = [
  { title: 'Compression profiles', text: 'Offer balanced, strong, and custom quality settings with a clean visual selector.' },
  { title: 'Before and after stats', text: 'Show estimated file savings and quality expectations before the user commits.' },
  { title: 'Safe processing language', text: 'Keep privacy and secure handling visible throughout the workflow.' }
]

const steps = ['Add a large PDF', 'Choose compression level', 'Review estimated savings', 'Export smaller file']
const stats = [
  { label: 'Typical reduction', value: '62%' },
  { label: 'Profiles', value: '3 presets' },
  { label: 'Best for', value: 'Email & web' }
]
</script>

<template>
  <div>
    <InnerPageHero
      eyebrow="Compression workflow"
      title="Reduce PDF size without losing the clean look of your files"
      description="A modern compression page that explains quality choices clearly and leaves room for backend optimization logic."
      primary-cta="Compress PDF"
      secondary-cta="Compare Profiles"
      badge="Fast export"
    >
      <ToolWorkspacePreview title="Compression setup" :steps="steps" :stats="stats" />
    </InnerPageHero>

    <FeatureBand
      title="Less friction around file size"
      description="Users can choose a profile quickly while still understanding what they trade between quality and weight."
      :features="features"
    />
  </div>
</template>
