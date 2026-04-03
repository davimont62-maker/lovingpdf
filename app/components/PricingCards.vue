<script setup lang="ts">
const billingCycle = ref<'monthly' | 'yearly'>('yearly')
const seats = ref(1)

const premiumPrice = computed(() => {
  return billingCycle.value === 'yearly' ? '£5' : '£8'
})
</script>

<template>
  <section class="pricing-section">
    <div class="container">
      <div class="section-heading">
        <p class="eyebrow">Pricing plans</p>
        <h1>Simple, transparent pricing</h1>
        <p>Start free, upgrade when you need more power.</p>
      </div>

      <div class="billing-toggle">
        <button
          type="button"
          class="billing-option"
          :class="{ active: billingCycle === 'monthly' }"
          @click="billingCycle = 'monthly'"
        >
          Monthly
        </button>
        <button
          type="button"
          class="billing-option"
          :class="{ active: billingCycle === 'yearly' }"
          @click="billingCycle = 'yearly'"
        >
          Yearly
          <span class="discount-pill">-42%</span>
        </button>
      </div>

      <div class="pricing-grid">
        <article class="pricing-card">
          <div class="plan-icon neutral">◌</div>
          <h2>Basic</h2>
          <p class="plan-kicker">For individuals</p>
          <div class="price-block">
            <strong>Free</strong>
            <span>Forever, no card needed</span>
          </div>
          <button class="button button-light" type="button">Start for free</button>
          <ul class="feature-list">
            <li>Access to essential LovingPDF tools</li>
            <li>Limited document processing</li>
          </ul>
        </article>

        <article class="pricing-card">
          <div class="plan-icon blue">✦</div>
          <h2>Week Pass</h2>
          <p class="plan-kicker">Short-term access</p>
          <div class="price-block">
            <strong>£1.99</strong>
            <span>7 days of full access</span>
          </div>
          <button class="button button-blue" type="button">Get Week Pass</button>
          <ul class="feature-list">
            <li>Full access to all tools for 7 days</li>
            <li>Unlimited document processing</li>
            <li>Ad-free experience</li>
            <li>No auto-renewal</li>
          </ul>
        </article>

        <article class="pricing-card featured">
          <div class="popular-pill">Most popular</div>
          <div class="plan-icon gold">♛</div>
          <h2>Premium</h2>
          <p class="plan-kicker">For professionals &amp; teams</p>
          <div class="price-block">
            <strong>{{ premiumPrice }}</strong>
            <span>/ month</span>
            <small>£60 billed annually</small>
          </div>
          <button class="button button-gold" type="button">Go Premium</button>

          <div class="seat-picker">
            <div class="seat-label">How many users? (up to 25)</div>
            <div class="seat-controls">
              <button type="button" @click="seats = Math.max(1, seats - 1)">−</button>
              <span>{{ seats }}</span>
              <button type="button" @click="seats = Math.min(25, seats + 1)">+</button>
            </div>
          </div>

          <p class="premium-subtitle">Everything in Basic, plus:</p>
          <ul class="feature-list feature-list-two">
            <li>Full access to all LovingPDF tools</li>
            <li>Unlimited document processing</li>
            <li>Access across Web, Mobile, and Desktop</li>
            <li>Digital Signatures</li>
            <li>Workflows</li>
            <li>Ad-free experience</li>
            <li>Priority customer support</li>
            <li>Regional file processing</li>
            <li>2,000 AI Credits</li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>
