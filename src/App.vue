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
            placeholder="添加乘除一个新任务..."
          />
          <select v-model="newTodoTag" class="add-select">
            <option value="work">Work</option>
            <option value="health">Health</option>
            <option value="personal">Personal</option>
            <option value="study">Study汉语</option>
          </select>
          <button class="add-btn" type="submit">添加</button>
        </form>

        <!-- 筛选 tab：全部 / 进行中 / 已完成 -->
        <div class="filter-tabs">
          <button
            v-for="tab in filterTabs"
            :key="tab.value"
            class="filter-tab"
            :class="{ active: currentFilter === tab.value }"
            @click="currentFilter = tab.value"
          >
            {{ tab.label }}
            <span class="filter-count">{{ getFilterCount(tab.value) }}</span>
          </button>
        </div>

        <!-- 空状态：当前筛选下没有任何任务 -->
        <div v-if="filteredTodos.length === 0" class="empty-state">
          <div class="empty-icon">🎉</div>
          <p class="empty-text">
            {{
              currentFilter === "all"
                ? "还没有任务，加一个吧！"
                : "这里空空如也～"
            }}
          </p>
        </div>

        <!-- 任务列表 -->
        <TransitionGroup v-else tag="div" name="list">
          <TodoItem
            v-for="item in filteredTodos"
            :key="item.id"
            :item="item"
            @toggle="toggleTodo"
            @delete="deleteTodo"
            @update-text="updateTodoText"
          />
        </TransitionGroup>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";
import AppHeader from "./components/AppHeader.vue";
import StatCard from "./components/StatCard.vue";
import TodoItem from "./components/TodoItem.vue";

// localStorage 的 key，用来持久化任务数据
const STORAGE_KEY = "todolist-data";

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

// ========== 标签配置 ==========
// 把 select 的 value 映射到显示文字和 CSS 类名
const TAG_CONFIG = {
  work: { label: "Work", tagClass: "tag-work" },
  health: { label: "Health", tagClass: "tag-health" },
  personal: { label: "Personal", tagClass: "tag-personal" },
  study: { label: "Study", tagClass: "tag-study" },
};

// ========== 默认数据 ==========
// 当 localStorage 里没有数据时，使用这 8 条示例任务作为初始值
const DEFAULT_TODOS = [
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

// ========== 数据 ==========

// 响应式的任务列表
const todos = ref([]);

// 表单输入：新任务的文字内容
const newTodoText = ref("");

// 表单输入：新任务的标签类型，默认 work
const newTodoTag = ref("work");

// 自增 id，确保每条任务有唯一标识（初始化时从当前最大 id + 1 开始）
let nextId = 1;

// ========== 筛选相关 ==========

// 筛选器可选值
const filterTabs = [
  { label: "全部", value: "all" },
  { label: "进行中", value: "active" },
  { label: "已完成", value: "done" },
];

// 当前选中的筛选器
const currentFilter = ref("all");

// 筛选后的任务列表，给模板用
const filteredTodos = computed(() => {
  if (currentFilter.value === "active") {
    return todos.value.filter((t) => !t.done);
  }
  if (currentFilter.value === "done") {
    return todos.value.filter((t) => t.done);
  }
  return todos.value;
});

// 每个筛选 tab 对应的数量，显示在 tab 右边
function getFilterCount(value) {
  if (value === "active") return todos.value.filter((t) => !t.done).length;
  if (value === "done") return todos.value.filter((t) => t.done).length;
  return todos.value.length;
}

// ========== 统计数字 ==========

// 总任务数
const totalCount = computed(() => todos.value.length);

// 已完成数量
const doneCount = computed(() => todos.value.filter((t) => t.done).length);

// 待完成数量 = 总数 - 已完成
const pendingCount = computed(() => totalCount.value - doneCount.value);

// ========== 持久化 ==========

/**
 * 初始化：页面加载时从 localStorage 读取数据
 * - 如果读到了，就用保存的数据
 * - 如果没读到（第一次访问），就用默认示例数据
 */
onMounted(() => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      todos.value = JSON.parse(saved);
    } else {
      todos.value = [...DEFAULT_TODOS];
    }
    // 根据当前列表的最大 id，推算出 nextId
    nextId = todos.value.reduce((max, t) => Math.max(max, t.id), 0) + 1;
  } catch {
    // 如果 localStorage 里的数据损坏，兜底用默认数据
    todos.value = [...DEFAULT_TODOS];
    nextId = todos.value.reduce((max, t) => Math.max(max, t.id), 0) + 1;
  }
});

/**
 * 监听 todos 的变化，任何增删改都会自动写入 localStorage
 * deep: true 表示深度监听，数组里对象的属性变化也要触发
 */
watch(
  todos,
  (val) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(val));
  },
  { deep: true },
);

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

/**
 * 切换某条任务的完成状态（勾选/取消勾选）
 * @param {number} id 任务的唯一 id
 */
function toggleTodo(id) {
  const item = todos.value.find((t) => t.id === id);
  if (item) item.done = !item.done;
}

/**
 * 删除一条任务
 * @param {number} id 任务的唯一 id
 */
function deleteTodo(id) {
  const index = todos.value.findIndex((t) => t.id === id);
  if (index !== -1) {
    todos.value.splice(index, 1);
  }
}

/**
 * 更新某条任务的文字内容（编辑后保存）
 * @param {number} id 任务的唯一 id
 * @param {string} newText 编辑后的新文字
 */
function updateTodoText(id, newText) {
  const item = todos.value.find((t) => t.id === id);
  if (item) item.text = newText;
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

/* 筛选 tab */
.filter-tabs {
  display: flex;
  gap: 6px;
  margin-bottom: 16px;
  background: #f3f4f6;
  padding: 4px;
  border-radius: 12px;
}

.filter-tab {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 8px 0;
  border: none;
  border-radius: 8px;
  background: transparent;
  font-size: 13px;
  font-weight: 500;
  color: #6b7280;
  cursor: pointer;
  transition: all 0.2s;
}

.filter-tab:hover {
  color: #1f2937;
}

.filter-tab.active {
  background: #fff;
  color: #667eea;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}

.filter-count {
  font-size: 11px;
  padding: 1px 7px;
  border-radius: 999px;
  background: #e5e7eb;
  color: #6b7280;
}

.filter-tab.active .filter-count {
  background: #eef2ff;
  color: #667eea;
}

/* 空状态 */
.empty-state {
  text-align: center;
  padding: 40px 20px;
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.empty-text {
  margin: 0;
  font-size: 14px;
  color: #9ca3af;
}

/* 列表过渡动画 */
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateY(-12px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(20px);
}
</style>
