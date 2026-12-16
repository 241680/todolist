<template>
  <header class="header">
    <p class="greeting">Hello, Morning</p>
    <h1 class="title">My To-Do List</h1>
    <p class="date">{{ today }}</p>
  </header>
</template>

<script setup>
defineProps({
  today: {
    type: String,
    required: true,
  },
});
</script>

<style scoped>
.header {
  text-align: center;
  color: #fff;
  margin-bottom: 32px;
}

.greeting {
  font-size: 14px;
  letter-spacing: 2px;
  opacity: 0.85;
  margin: 0 0 6px;
  text-transform: uppercase;
}

.title {
  font-size: 32px;
  font-weight: 700;
  margin: 0 0 6px;
  letter-spacing: -0.5px;
}

.date {
  font-size: 14px;
  opacity: 0.8;
  margin: 0;
}
</style>
