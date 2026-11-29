<template>
  <footer>
    <p>{{ data.text }}</p>
    <p v-if="visitCount !== null" class="footer-counter">
      <span>{{ label }}{{ formattedCount }}</span>
    </p>
  </footer>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const props = defineProps({
  data: {
    type: Object,
    required: true
  }
})

const visitCount = ref(null)

const label = computed(() => {
  return props.data.visitsLabel || '總訪問人次：'
})

const formattedCount = computed(() => {
  if (visitCount.value === null) return ''
  return Number(visitCount.value).toLocaleString()
})

onMounted(() => {
  const cbName = 'BusuanziCallback_' + Math.floor(1099511627776 * Math.random())
  window[cbName] = (res) => {
    try {
      if (res && res.site_pv !== undefined) {
        visitCount.value = res.site_pv
      }
    } finally {
      delete window[cbName]
    }
  }

  const script = document.createElement('script')
  script.src = `https://busuanzi.ibruce.info/busuanzi?jsonpCallback=${cbName}`
  script.referrerPolicy = 'no-referrer-when-downgrade'
  script.async = true
  document.head.appendChild(script)
})
</script>

<style scoped>
.footer-counter {
  margin-top: 0.5rem;
  font-size: 0.82rem;
  color: var(--footer-text, #64748b);
  letter-spacing: 0.03em;
}
</style>
