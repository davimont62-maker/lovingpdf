<script setup lang="ts">
const stats = [
  { label: 'Files processed this month', value: '184' },
  { label: 'Storage in use', value: '8.2 GB' },
  { label: 'Team workspaces', value: '3' },
  { label: 'Active automations', value: '12' }
]

const files = [
  { name: 'Q2-investor-deck.pdf', status: 'Edited', updated: '2 mins ago' },
  { name: 'contracts-batch-17.pdf', status: 'Signed', updated: '18 mins ago' },
  { name: 'product-brochure-final.pdf', status: 'Compressed', updated: '1 hour ago' },
  { name: 'tax-pack-2026.pdf', status: 'Protected', updated: 'Yesterday' }
]
</script>

<template>
  <section class="dashboard-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">User dashboard</p>
        <h1>Your PDF control center</h1>
        <p>Recent activity, team usage, and file workflows gathered into one calm workspace.</p>
      </div>

      <div class="dashboard-grid">
        <div class="dashboard-main">
          <div class="stats-grid">
            <article v-for="stat in stats" :key="stat.label" class="metric-card glass-panel">
              <strong>{{ stat.value }}</strong>
              <span>{{ stat.label }}</span>
            </article>
          </div>

          <div class="dashboard-table glass-panel">
            <div class="dashboard-table-header">
              <h2>Recent files</h2>
              <NuxtLink to="/files" class="nav-link">View all</NuxtLink>
            </div>

            <div v-for="file in files" :key="file.name" class="file-row">
              <div>
                <strong>{{ file.name }}</strong>
                <p>{{ file.updated }}</p>
              </div>
              <span class="status-pill">{{ file.status }}</span>
            </div>
          </div>
        </div>

        <aside class="dashboard-side glass-panel">
          <h2>Quick actions</h2>
          <NuxtLink to="/editor" class="quick-link">Open editor</NuxtLink>
          <NuxtLink to="/merge-pdf" class="quick-link">Merge documents</NuxtLink>
          <NuxtLink to="/sign-pdf" class="quick-link">Request signatures</NuxtLink>
          <NuxtLink to="/pricing" class="quick-link">Manage plan</NuxtLink>
        </aside>
      </div>
    </div>
  </section>
</template>
