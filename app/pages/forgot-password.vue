<template>
  <section class="auth-section">
    <div class="container auth-grid">
      <div class="auth-copy">
        <p class="eyebrow">Password recovery</p>
        <h1>Reset your password securely</h1>
        <p class="inner-description">A clean recovery flow for email-based password reset links, rate limits, and secure account access.</p>
        <div class="auth-benefits">
          <div class="auth-benefit">Email reset link delivery</div>
          <div class="auth-benefit">Rate-limit friendly flow</div>
          <div class="auth-benefit">Fits backend auth providers</div>
        </div>
      </div>

      <div class="auth-card glass-panel">
        <label class="input-group">
          <span>Email address</span>
          <input type="email" placeholder="you@example.com">
        </label>

        <button type="button" class="button button-primary auth-button">Send reset link</button>
        <NuxtLink to="/login" class="auth-link">Back to sign in</NuxtLink>
      </div>
    </div>
  </section>
</template>
