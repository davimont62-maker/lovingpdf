<script setup lang="ts">
const topStats = [
  { label: 'Total users', value: '12,480' },
  { label: 'Active subscriptions', value: '3,182' },
  { label: 'Jobs processed today', value: '48,920' },
  { label: 'Storage footprint', value: '7.8 TB' }
]

const alerts = [
  { title: 'Queue latency spike', text: 'Conversion jobs in EU-West are 18% slower than baseline.' },
  { title: 'Webhook retries', text: '17 Stripe webhook deliveries retried in the last hour.' },
  { title: 'Storage cleanup', text: 'Temporary file deletion job completed with 99.8% success.' }
]
</script>

<template>
  <section class="dashboard-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">Admin panel</p>
        <h1>Platform operations at a glance</h1>
        <p>Monitor subscriptions, usage, queue health, and security-sensitive workflow activity from a single operational dashboard.</p>
      </div>

      <div class="stats-grid admin-stats-grid top-gap">
        <article v-for="stat in topStats" :key="stat.label" class="metric-card glass-panel">
          <strong>{{ stat.value }}</strong>
          <span>{{ stat.label }}</span>
        </article>
      </div>

      <div class="dashboard-grid">
        <div class="dashboard-main">
          <div class="dashboard-table glass-panel">
            <div class="dashboard-table-header">
              <h2>System alerts</h2>
              <NuxtLink to="/admin/usage" class="nav-link">View usage</NuxtLink>
            </div>

            <div v-for="alert in alerts" :key="alert.title" class="file-row">
              <div>
                <strong>{{ alert.title }}</strong>
                <p>{{ alert.text }}</p>
              </div>
              <span class="status-pill">Open</span>
            </div>
          </div>
        </div>

        <aside class="dashboard-side glass-panel">
          <h2>Admin shortcuts</h2>
          <NuxtLink to="/admin/users" class="quick-link">Manage users</NuxtLink>
          <NuxtLink to="/admin/subscriptions" class="quick-link">Review subscriptions</NuxtLink>
          <NuxtLink to="/admin/usage" class="quick-link">Inspect usage</NuxtLink>
          <NuxtLink to="/privacy" class="quick-link">Compliance pages</NuxtLink>
        </aside>
      </div>
    </div>
  </section>
</template>
