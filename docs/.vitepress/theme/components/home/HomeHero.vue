<script setup lang="ts">
import { withBase } from 'vitepress'
</script>

<template>
  <section class="vl-hero">
    <div class="vl-hero-text">
      <h1>
        <span class="vl-hero-name"><span class="vl-v">v</span>latte</span>
        <span class="vl-hero-title">Fast and Lightweight API Mocking Framework</span>
      </h1>
      <p class="vl-hero-tagline">
        Mock HTTP and gRPC APIs in Go tests, or run a standalone server from YAML or JSON for clients in any language.
      </p>
      <div class="vl-hero-actions">
        <a class="vl-button brand" :href="withBase('/getting-started/installation')">Install VLatte</a>
        <a class="vl-button alt" :href="withBase('/getting-started/quick-start')">Quick start</a>
        <a class="vl-button alt" href="https://github.com/caffeine-projects/vlatte">GitHub</a>
      </div>
      <p class="vl-hero-note">The binary and Docker image need no Go installation.</p>
    </div>
    <div class="vl-window">
      <div class="vl-window-bar" aria-hidden="true"><i></i><i></i><i></i></div>
      <div class="vp-doc"><slot /></div>
    </div>
  </section>
</template>

<style scoped>
.vl-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 48px;
  align-items: center;
  padding: 48px 0 32px;
}

@media (min-width: 960px) {
  .vl-hero {
    grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
    padding: 72px 0 48px;
  }
}

h1 {
  margin: 0;
  letter-spacing: -0.03em;
}

.vl-hero-name {
  display: block;
  font-size: 56px;
  line-height: 1.05;
  font-weight: 700;
}

.vl-v {
  color: var(--vl-brand-v);
}

.vl-hero-title {
  display: block;
  margin-top: 8px;
  font-size: 32px;
  line-height: 1.2;
  font-weight: 600;
}

@media (min-width: 640px) {
  .vl-hero-name {
    font-size: 72px;
  }

  .vl-hero-title {
    font-size: 40px;
  }
}

.vl-hero-tagline {
  margin: 20px 0 0;
  max-width: 520px;
  font-size: 17px;
  line-height: 1.65;
  color: var(--vl-muted);
}

.vl-hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}

.vl-hero-note {
  margin: 16px 0 0;
  font-size: 13px;
  line-height: 1.6;
  color: var(--vl-muted);
}
</style>
