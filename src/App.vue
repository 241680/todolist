<template>
  <div class="page">
    <div class="container">
      <header class="header">
        <p class="greeting">Hello, Morning</p>
        <h1 class="title">My To-Do List</h1>
        <p class="date">{{ today }}</p>
      </header>

      <section class="stats">
        <div class="stat-card stat-total">
          <span class="stat-num">8</span>
          <span class="stat-label">Total</span>
        </div>
        <div class="stat-card stat-done">
          <span class="stat-num">5</span>
          <span class="stat-label">Done</span>
        </div>
        <div class="stat-card stat-pending">
          <span class="stat-num">3</span>
          <span class="stat-label">Pending</span>
        </div>
      </section>

      <section class="section">
        <h2 class="section-title">Today's Tasks</h2>

        <div
          v-for="item in todos"
          :key="item.id"
          class="todo-item"
          :class="{ done: item.done }"
        >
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
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const today = computed(() => {
  const d = new Date();
  return d.toLocaleDateString("en-US", {
    weekday: "long",
    month: "long",
    day: "numeric",
    year: "numeric",
  });
});

const todos = [
  {
    id: 1,
    text: "Finish the project report",
    tag: "Work",
    tagClass: "tag-work",
    time: "09:00",
    done: true,
  },
  {
    id: 2,
    text: "Morning workout — 30 min run",
    tag: "Health",
    tagClass: "tag-health",
    time: "07:30",
    done: true,
  },
  {
    id: 3,
    text: "Reply to client emails",
    tag: "Work",
    tagClass: "tag-work",
    time: "10:30",
    done: true,
  },
  {
    id: 4,
    text: "Buy groceries for the week",
    tag: "Personal",
    tagClass: "tag-personal",
    time: "14:00",
    done: true,
  },
  {
    id: 5,
    text: "Read 20 pages of the book",
    tag: "Study",
    tagClass: "tag-study",
    time: "20:00",
    done: true,
  },
  {
    id: 6,
    text: "Team meeting at 3 PM",
    tag: "Work",
    tagClass: "tag-work",
    time: "15:00",
    done: false,
  },
  {
    id: 7,
    text: "Prepare presentation slides",
    tag: "Work",
    tagClass: "tag-work",
    time: "16:30",
    done: false,
  },
  {
    id: 8,
    text: "Call mom to check in",
    tag: "Personal",
    tagClass: "tag-personal",
    time: "19:00",
    done: false,
  },
];
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.page {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 40px 20px;
  font-family:
    -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue",
    Arial, sans-serif;
}

.container {
  max-width: 520px;
  margin: 0 auto;
}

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

.stats {
  display: flex;
  gap: 12px;
  margin-bottom: 28px;
}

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

.section {
  background: #fff;
  border-radius: 24px;
  padding: 24px 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.section-title {
  font-size: 16px;
  font-weight: 600;
  color: #333;
  margin: 0 0 16px;
}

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
