<script setup lang="ts">
const invoices = [
  { id: 'INV-2048', amount: '£60.00', status: 'Paid', date: 'Apr 1, 2026' },
  { id: 'INV-1982', amount: '£60.00', status: 'Paid', date: 'Mar 1, 2026' },
  { id: 'INV-1931', amount: '£5.00', status: 'Paid', date: 'Feb 1, 2026' }
]
</script>

<template>
  <section class="dashboard-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">Billing & subscription</p>
        <h1>Manage your plan and invoices</h1>
        <p>Frontend-ready billing controls for Stripe-backed plans, team seats, invoices, and usage-limited products.</p>
      </div>

      <div class="dashboard-grid">
        <div class="dashboard-main">
          <div class="pricing-card featured">
            <div class="popular-pill">Active plan</div>
            <div class="plan-icon gold">♛</div>
            <h2>Premium Yearly</h2>
            <p class="plan-kicker">For professionals &amp; teams</p>
            <div class="price-block">
              <strong>£60</strong>
              <span>billed annually</span>
              <small>5 seats included with upgrade options</small>
            </div>
            <div class="hero-actions">
              <button type="button" class="button button-gold">Update subscription</button>
              <button type="button" class="button button-light">Manage payment method</button>
            </div>
          </div>

          <div class="dashboard-table glass-panel top-gap">
            <div class="dashboard-table-header">
              <h2>Invoice history</h2>
              <button type="button" class="button button-light button-small">Download all</button>
            </div>

            <div v-for="invoice in invoices" :key="invoice.id" class="file-row">
              <div>
                <strong>{{ invoice.id }}</strong>
                <p>{{ invoice.date }}</p>
              </div>
              <span>{{ invoice.amount }}</span>
              <span class="status-pill">{{ invoice.status }}</span>
            </div>
          </div>
        </div>

        <aside class="dashboard-side glass-panel">
          <h2>Plan controls</h2>
          <NuxtLink to="/pricing" class="quick-link">Compare pricing</NuxtLink>
          <NuxtLink to="/billing/usage" class="quick-link">View usage limits</NuxtLink>
          <NuxtLink to="/dashboard" class="quick-link">Back to dashboard</NuxtLink>
        </aside>
      </div>
    </div>
  </section>
</template>
