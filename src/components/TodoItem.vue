<template>
  <div class="todo-item" :class="{ done: item.done }">
    <div class="check">
      <svg
        v-if="item.done"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="3"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <polyline points="20 6 9 17 4 12" />
      </svg>
    </div>
    <div class="todo-content">
      <p class="todo-text">{{ item.text }}</p>
      <span class="todo-meta">
        <span class="tag" :class="item.tagClass">{{ item.tag }}</span>
        <span class="time">{{ item.time }}</span>
      </span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  item: {
    type: Object,
    required: true,
  },
});
</script>

<style scoped>
.todo-item {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 14px 12px;
  border-radius: 14px;
  margin-bottom: 8px;
  background: #fafafa;
  transition: background 0.2s;
}

.todo-item:last-child {
  margin-bottom: 0;
}

.todo-item.done {
  background: #f3fbf5;
}

.check {
  flex-shrink: 0;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2px solid #d1d5db;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 2px;
  color: #fff;
  transition: all 0.2s;
}

.todo-item.done .check {
  border-color: #10b981;
  background: #10b981;
}

.check svg {
  width: 14px;
  height: 14px;
}

.todo-content {
  flex: 1;
  min-width: 0;
}

.todo-text {
  margin: 0 0 6px;
  font-size: 15px;
  color: #1f2937;
  font-weight: 500;
}

.todo-item.done .todo-text {
  text-decoration: line-through;
  color: #9ca3af;
}

.todo-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
}

.tag {
  padding: 2px 10px;
  border-radius: 999px;
  font-weight: 500;
  font-size: 11px;
}

.tag-work {
  background: #eef2ff;
  color: #4f46e5;
}
.tag-health {
  background: #ecfdf5;
  color: #059669;
}
.tag-personal {
  background: #fef3c7;
  color: #d97706;
}
.tag-study {
  background: #fce7f3;
  color: #db2777;
}

.time {
  color: #9ca3af;
}
</style>
