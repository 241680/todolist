<template>
  <div class="page">
    <div class="container">
      <AppHeader :today="today" />

      <!-- 统计卡片区域，数字从 todos 动态计算 -->
      <section class="stats">
        <StatCard :num="totalCount" label="Total" />
        <StatCard :num="doneCount" label="Done" />
        <StatCard :num="pendingCount" label="Pending" />
      </section>

      <section class="section">
        <h2 class="section-title">Today's Tasks</h2>

        <!-- 新增任务表单 -->
        <form class="add-form" @submit.prevent="addTodo">
          <input
            v-model="newTodoText"
            class="add-input"
            type="text"
            placeholder="添加一个新任务..."
          />
          <select v-model="newTodoTag" class="add-select">
            <option value="work">Work</option>
            <option value="health">Health</option>
            <option value="personal">Personal</option>
            <option value="study">Study</option>
          </select>
          <button class="add-btn" type="submit">添加</button>
        </form>

        <!-- 任务列表 -->
        <TodoItem v-for="item in todos" :key="item.id" :item="item" />
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import AppHeader from "./components/AppHeader.vue";
import StatCard from "./components/StatCard.vue";
import TodoItem from "./components/TodoItem.vue";

// 获取今天的日期字符串，显示在顶部
const today = computed(() => {
  const d = new Date();
  return d.toLocaleDateString("en-US", {
    weekday: "long",
    month: "long",
    day: "numeric",
    year: "numeric",
  });
});

// ========== 数据 ==========

// 响应式的任务列表，初始有 8 条示例数据
const todos = ref([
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
]);

// 表单输入：新任务的文字内容
const newTodoText = ref("");

// 表单输入：新任务的标签类型，默认 work
const newTodoTag = ref("work");

// 自增 id，确保每条任务有唯一标识（从当前最大 id + 1 开始）
let nextId = todos.value.reduce((max, t) => Math.max(max, t.id), 0) + 1;

// 标签配置：把 select 的 value 映射到显示文字和 CSS 类名
const TAG_CONFIG = {
  work: { label: "Work", tagClass: "tag-work" },
  health: { label: "Health", tagClass: "tag-health" },
  personal: { label: "Personal", tagClass: "tag-personal" },
  study: { label: "Study", tagClass: "tag-study" },
};

// ========== 统计数字 ==========

// 总任务数
const totalCount = computed(() => todos.value.length);

// 已完成数量
const doneCount = computed(() => todos.value.filter((t) => t.done).length);

// 待完成数量 = 总数 - 已完成
const pendingCount = computed(() => totalCount.value - doneCount.value);

// ========== 方法 ==========

/**
 * 新增一条任务
 * - 如果输入框为空则不添加
 * - 新增任务默认为未完成状态
 * - 时间取当前时刻的 HH:mm
 * - 添加完成后清空输入框
 */
function addTodo() {
  // 去除首尾空格后判断是否为空
  const text = newTodoText.value.trim();
  if (!text) return;

  // 获取当前时间的 HH:mm 格式
  const now = new Date();
  const hh = String(now.getHours()).padStart(2, "0");
  const mm = String(now.getMinutes()).padStart(2, "0");

  // 根据用户选择的标签，拿到显示名和 CSS 类
  const tagConf = TAG_CONFIG[newTodoTag.value];

  // 构造新任务对象
  const newItem = {
    id: nextId++,
    text,
    tag: tagConf.label,
    tagClass: tagConf.tagClass,
    time: `${hh}:${mm}`,
    done: false,
  };

  // 追加到列表最前面，让新任务显示在顶部
  todos.value.unshift(newItem);

  // 清空输入框，方便继续添加
  newTodoText.value = "";
}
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

/* 新增任务表单 */
.add-form {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.add-input {
  flex: 1;
  padding: 10px 14px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

.add-input:focus {
  border-color: #667eea;
}

.add-select {
  padding: 10px 12px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  font-size: 14px;
  background: #fff;
  cursor: pointer;
  outline: none;
}

.add-select:focus {
  border-color: #667eea;
}

.add-btn {
  padding: 10px 18px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s;
}

.add-btn:hover {
  opacity: 0.9;
}
</style>
