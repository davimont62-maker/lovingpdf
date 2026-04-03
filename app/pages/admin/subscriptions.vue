<template>
  <section class="files-section">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">Admin subscriptions</p>
        <h1>Subscription monitoring</h1>
        <p>See plan type, renewal status, payment health, and webhook-driven billing updates in one place.</p>
      </div>

      <div class="files-list glass-panel top-gap">
        <div class="library-row">
          <div class="library-file">
            <div class="tool-icon tool-orange">P</div>
            <div><strong>Premium Yearly</strong><p>Acme Design Team</p></div>
          </div>
          <span>Renews May 2</span>
          <span>25 seats</span>
          <div class="library-actions"><button type="button" class="button button-light button-small">Open Stripe log</button></div>
        </div>
        <div class="library-row">
          <div class="library-file">
            <div class="tool-icon tool-violet">W</div>
            <div><strong>Week Pass</strong><p>Independent user</p></div>
          </div>
          <span>Expires today</span>
          <span>1 seat</span>
          <div class="library-actions"><button type="button" class="button button-light button-small">Review events</button></div>
        </div>
      </div>
    </div>
  </section>
</template>
