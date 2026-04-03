<script setup lang="ts">
defineProps<{
  title: string
  steps: string[]
  stats: Array<{ label: string; value: string }>
}>()
</script>

<template>
  <div class="workspace-preview">
    <div class="workspace-header">
      <div>
        <p class="workspace-label">Workspace flow</p>
        <h2>{{ title }}</h2>
      </div>
      <button type="button" class="button button-light">Upload PDF</button>
    </div>

    <div class="workspace-body">
      <div class="workspace-dropzone">
        <div class="upload-icon">↑</div>
        <h3>Drop files to begin</h3>
        <p>Optimized for drag, reorder, edit, export and handoff to backend services.</p>
      </div>

      <div class="workspace-steps">
        <div v-for="step in steps" :key="step" class="workspace-step">
          <span class="step-dot" />
          <span>{{ step }}</span>
        </div>
      </div>
    </div>

    <div class="workspace-stats">
      <div v-for="stat in stats" :key="stat.label" class="stat-chip">
        <strong>{{ stat.value }}</strong>
        <span>{{ stat.label }}</span>
      </div>
    </div>
  </div>
</template>
