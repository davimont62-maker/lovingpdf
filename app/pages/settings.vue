<template>
  <section class="dashboard-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">Account settings</p>
        <h1>Profile, security, and workspace settings</h1>
        <p>Manage account identity, default export preferences, notification choices, and deletion controls.</p>
      </div>

      <div class="dashboard-grid">
        <div class="dashboard-main">
          <div class="auth-card glass-panel">
            <label class="input-group">
              <span>Full name</span>
              <input type="text" placeholder="Damon Walker">
            </label>
            <label class="input-group">
              <span>Email address</span>
              <input type="email" placeholder="you@example.com">
            </label>
            <label class="input-group">
              <span>Default export format</span>
              <input type="text" placeholder="PDF">
            </label>
            <button type="button" class="button button-primary">Save changes</button>
          </div>

          <div class="dashboard-table glass-panel top-gap">
            <div class="dashboard-table-header">
              <h2>Security actions</h2>
            </div>
            <div class="file-row">
              <div>
                <strong>Password</strong>
                <p>Update your password and session security settings.</p>
              </div>
              <button type="button" class="button button-light button-small">Change</button>
            </div>
            <div class="file-row">
              <div>
                <strong>Delete account</strong>
                <p>Request permanent deletion and data removal workflows.</p>
              </div>
              <button type="button" class="button button-light button-small">Request</button>
            </div>
          </div>
        </div>

        <aside class="dashboard-side glass-panel">
          <h2>Quick links</h2>
          <NuxtLink to="/upload-history" class="quick-link">Upload history</NuxtLink>
          <NuxtLink to="/billing" class="quick-link">Billing settings</NuxtLink>
          <NuxtLink to="/gdpr" class="quick-link">Data rights</NuxtLink>
        </aside>
      </div>
    </div>
  </section>
</template>
