<template>
  <div class="todo-item" :class="{ done: item.done }">
    <!-- 勾选圆圈，点击切换完成状态 -->
    <div class="check" @click="onToggle">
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
      <!-- 双击文字进入编辑模式 -->
      <p
        v-if="!isEditing"
        class="todo-text"
        @dblclick="startEdit"
        :title="'双击编辑：' + item.text"
      >
        {{ item.text }}
      </p>

      <!-- 编辑态：输入框，回车保存，Esc 取消 -->
      <input
        v-else
        ref="editInputRef"
        v-model="editText"
        class="edit-input"
        @keyup.enter="saveEdit"
        @keyup.escape="cancelEdit"
        @blur="saveEdit"
      />

      <span class="todo-meta">
        <span class="tag" :class="item.tagClass">{{ item.tag }}</span>
        <span class="time">{{ item.time }}</span>
      </span>
    </div>

    <!-- 删除按钮 -->
    <button class="delete-btn" title="删除任务" @click="onDelete">
      <svg
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <polyline points="3 6 5 6 21 6" />
        <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6" />
        <path d="M10 11v6" />
        <path d="M14 11v6" />
        <path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2" />
      </svg>
    </button>
  </div>
</template>

<script setup>
import { ref, nextTick } from "vue";

const props = defineProps({
  item: {
    type: Object,
    required: true,
  },
});

// 通知父组件：切换完成状态
const emit = defineEmits(["toggle", "delete", "update-text"]);

// ========== 编辑相关 ==========

// 是否处于编辑模式
const isEditing = ref(false);

// 编辑输入框里临时的文字
const editText = ref("");

// 输入框 DOM 引用，用于自动聚焦
const editInputRef = ref(null);

/**
 * 进入编辑模式：把当前文字拷到 editText，然后聚焦输入框
 */
function startEdit() {
  editText.value = props.item.text;
  isEditing.value = true;
  // 等 DOM 更新后自动聚焦并全选
  nextTick(() => {
    editInputRef.value?.focus();
    editInputRef.value?.select();
  });
}

/**
 * 保存编辑：去除空格后通知父组件更新
 * 如果编辑后为空，就当没改，保持原样
 */
function saveEdit() {
  if (!isEditing.value) return;
  const trimmed = editText.value.trim();
  if (trimmed && trimmed !== props.item.text) {
    emit("update-text", props.item.id, trimmed);
  }
  isEditing.value = false;
}

/**
 * 取消编辑：直接退出编辑模式，不保存
 */
function cancelEdit() {
  isEditing.value = false;
}

// ========== 其他事件 ==========

// 勾选圆圈点击 → 切换完成状态
function onToggle() {
  emit("toggle", props.item.id);
}

// 删除按钮点击
function onDelete() {
  emit("delete", props.item.id);
}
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
  cursor: pointer;
  transition: all 0.2s;
}

.check:hover {
  border-color: #667eea;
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
  cursor: pointer;
}

.todo-text:hover {
  color: #667eea;
}

.todo-item.done .todo-text {
  text-decoration: line-through;
  color: #9ca3af;
}

.edit-input {
  width: 100%;
  padding: 4px 8px;
  font-size: 15px;
  font-weight: 500;
  border: 1.5px solid #667eea;
  border-radius: 8px;
  outline: none;
  margin-bottom: 6px;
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

/* 删除按钮 */
.delete-btn {
  flex-shrink: 0;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 8px;
  background: transparent;
  cursor: pointer;
  color: #9ca3af;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.delete-btn:hover {
  background: #fee2e2;
  color: #ef4444;
}

.delete-btn svg {
  width: 16px;
  height: 16px;
}
</style>
