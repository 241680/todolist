<template>
  <div class="page">
    <div class="container">
      <AppHeader :today="today" />

      <section class="stats">
        <StatCard :num="8" label="Total" />
        <StatCard :num="5" label="Done" />
        <StatCard :num="3" label="Pending" />
      </section>

      <section class="section">
        <h2 class="section-title">Today's Tasks</h2>

        <TodoItem v-for="item in todos" :key="item.id" :item="item" />
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";
import AppHeader from "./components/AppHeader.vue";
import StatCard from "./components/StatCard.vue";
import TodoItem from "./components/TodoItem.vue";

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

.stats {
  display: flex;
  gap: 12px;
  margin-bottom: 28px;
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
</style>
