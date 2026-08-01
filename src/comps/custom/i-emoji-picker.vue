<template>
  <div v-if="showPicker" class="emoji-picker-panel" :class="{ 'bg-dark border-secondary': isDarkMode }">
    <!-- 表情分类导航 -->
    <ul class="nav nav-pills px-2 pt-2 pb-1" role="tablist">
      <li class="nav-item" v-for="(emojis, category) in owoEmojis" :key="category">
        <button
          class="nav-link rounded-3 px-3 py-1 mb-1"
          :class="activeCategory === category ? 'active bg-primary text-white' : 'text-secondary'"
          @click="activeCategory = category"
          type="button"
          role="tab"
        >
          {{ category }}
        </button>
      </li>
    </ul>
    <!-- 表情网格 -->
    <div class="emoji-grid wx-scrollable px-2 pb-2">
      <button
        v-for="(emoji, index) in owoEmojis[activeCategory].container"
        :key="index"
        @click="selectEmoji(emoji.icon)"
        class="emoji-btn"
        :title="emoji.text"
        type="button"
      >
        {{ emoji.icon }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import owoJson from '@/assets/json/OwO.json'

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  },
  isDarkMode: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue', 'select'])

const showPicker = ref(props.modelValue)
const activeCategory = ref(Object.keys(owoJson)[0])
const owoEmojis = ref(owoJson)

const selectEmoji = (emoji) => {
  emit('select', emoji)
  showPicker.value = false
  emit('update:modelValue', false)
}

const handleClickOutside = (event) => {
  const emojiPickers = event.target.closest('.emoji-picker-panel')
  const emojiButtons = event.target.closest('[title="表情"], .emoji-button')
  if (!emojiPickers && !emojiButtons) {
    showPicker.value = false
    emit('update:modelValue', false)
  }
}

watch(() => props.modelValue, (newVal) => {
  showPicker.value = newVal
})

watch(showPicker, (newVal) => {
  if (newVal !== props.modelValue) {
    emit('update:modelValue', newVal)
  }
})

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.emoji-picker-panel {
  background: var(--bs-body-bg);
  border: 1px solid var(--bs-border-color);
  border-radius: var(--wx-radius-md);
  box-shadow: var(--wx-shadow-md);
  animation: emojiFadeIn var(--wx-transition);
  max-height: 200px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

@keyframes emojiFadeIn {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.emoji-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  overflow-y: auto;
  padding: 6px;
  max-height: 150px;
}

.emoji-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  min-height: 32px;
  padding: 4px 8px;
  font-size: 14px;
  font-family: 'Segoe UI Emoji', 'Noto Color Emoji', sans-serif;
  border: none;
  background: var(--bs-tertiary-bg);
  cursor: pointer;
  transition: var(--wx-transition);
  border-radius: var(--wx-radius-sm);
  line-height: 1.2;
  color: inherit;
  flex-shrink: 0;
}

.emoji-btn:hover {
  background: rgba(var(--bs-primary-rgb), 0.15);
  transform: scale(1.08);
  box-shadow: var(--wx-shadow-sm);
}

.emoji-btn:active {
  transform: scale(0.95);
}

:deep(.nav-pills .nav-link) {
  transition: var(--wx-transition);
  font-size: 0.85rem;
  font-weight: 500;
  border-radius: var(--wx-radius-sm);
}

:deep(.nav-pills .nav-link:hover:not(.active)) {
  background: rgba(var(--bs-primary-rgb), 0.1);
  color: var(--bs-primary);
}

:deep(.nav-pills .nav-link.active) {
  box-shadow: 0 2px 6px rgba(var(--bs-primary-rgb), 0.3);
}

/* 深色模式（通过 isDarkMode 的 bg-dark 类兜底） */
:deep(.bg-dark .emoji-btn) {
  background: rgba(255, 255, 255, 0.08);
}

:deep(.bg-dark .emoji-btn:hover) {
  background: rgba(var(--bs-primary-rgb), 0.25);
}

:deep(.bg-dark .nav-pills .nav-link:hover:not(.active)) {
  background: rgba(255, 255, 255, 0.1);
}

/* 移动端适配 */
@media (max-width: 768px) {
  .emoji-grid {
    gap: 4px;
    padding: 4px;
  }

  .emoji-btn {
    min-width: 28px;
    min-height: 28px;
    padding: 3px 6px;
    font-size: 12px;
  }
}
</style>
