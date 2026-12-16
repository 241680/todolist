<template>
  <div class="stat-card">
    <span class="stat-num">{{ num }}</span>
    <span class="stat-label">{{ label }}</span>
  </div>
</template>

<script setup>
defineProps({
  num: {
    type: Number,
    required: true,
  },
  label: {
    type: String,
    required: true,
  },
});
</script>

<style scoped>
.stat-card {
  flex: 1;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
  padding: 16px 12px;
  text-align: center;
  color: #fff;
}

.stat-num {
  display: block;
  font-size: 28px;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 12px;
  opacity: 0.85;
  letter-spacing: 1px;
  text-transform: uppercase;
}
</style>
