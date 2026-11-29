<template>
  <section class="main-section" id="awards">
    <h2 class="section-title">{{ data.title }}</h2>
    <div class="content-box">
      <ul class="awards-list">
        <li v-for="(award, index) in data.list" :key="index" class="award-item">
          <div>
            <a 
              v-if="award.link || award.url" 
              :href="award.link || award.url" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="award-title-link"
            >
              <b>{{ award.title }}</b>
              <BaseIcon name="external-link" :size="13" class="award-link-icon" />
            </a>
            <b v-else>{{ award.title }}</b>
            <span v-if="award.detail" class="award-detail">{{ award.detail }}</span>
          </div>
          <span class="meta-info inline-meta" v-if="award.date">{{ award.date }}</span>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup>
import BaseIcon from './BaseIcon.vue'

defineProps({
  data: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.award-title-link {
  color: inherit;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  transition: color 0.2s ease;
}
.award-title-link:hover {
  color: var(--accent-primary, #4a90e2);
  text-decoration: underline;
}
.award-link-icon {
  opacity: 0.7;
}
</style>
