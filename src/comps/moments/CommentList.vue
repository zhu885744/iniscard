<template>
  <div class="wx-comments">
    <!-- 顶部操作栏 -->
    <div class="wx-comments-bar">
      <span v-if="totalCount > 0" class="wx-comments-count">共 {{ totalCount }} 条评论</span>
      <span v-else class="wx-comments-count wx-no-comment">暂无评论，来抢沙发吧</span>
      <button
        v-if="isLogin"
        class="wx-btn-outline wx-comment-toggle-btn"
        @click="toggleInput"
      >
        <i class="bi bi-chat-dots"></i>
        {{ showInput ? '收起评论' : '发表评论' }}
      </button>
      <button
        v-else
        class="wx-btn-outline wx-comment-toggle-btn"
        @click="handleLogin"
      >
        <i class="bi bi-chat-dots"></i>
        登录评论
      </button>
    </div>

    <!-- 登录状态：评论输入（可折叠） -->
    <div v-if="isLogin && showInput" class="wx-comment-input-wrap">
      <div
        v-if="replyTo"
        class="wx-reply-hint"
        @click="cancelReply"
      >
        回复 <span class="wx-reply-name">{{ replyTo.name }}</span>
        <i class="bi bi-x-circle-fill"></i>
      </div>
      <textarea
        v-model="commentInput"
        class="wx-comment-input"
        :placeholder="replyTo ? `回复 ${replyTo.name}...` : '评论...'"
        :maxlength="maxLength"
        rows="1"
        @input="autoResize"
        ref="textareaRef"
      ></textarea>
      <div class="wx-input-actions">
        <button class="wx-input-btn" @click="toggleEmoji" :class="{ active: showEmoji }">
          <i class="bi bi-emoji-smile"></i>
        </button>
        <button
          class="wx-btn-gradient wx-send-btn"
          :disabled="!commentInput.trim() || isSubmitting"
          @click="handleSubmit"
        >
          发送
        </button>
      </div>

      <!-- OwO 表情面板 -->
      <div v-if="showEmoji" class="wx-emoji-panel">
        <div class="wx-emoji-tabs">
          <button
            v-for="(group, name) in owoData"
            :key="name"
            class="wx-emoji-tab"
            :class="{ active: activeTab === name }"
            @click="activeTab = name"
          >{{ name }}</button>
        </div>
        <div class="wx-emoji-grid">
          <button
            v-for="(item, idx) in owoData[activeTab].container"
            :key="idx"
            class="wx-emoji-item"
            :title="item.text"
            @click="insertEmoji(item.icon)"
          >{{ item.icon }}</button>
        </div>
      </div>
    </div>

    <!-- 评论列表 -->
    <div v-if="commentList.length > 0" class="wx-comment-list">
      <div
        v-for="item in commentList"
        :key="item.id"
        class="wx-comment-item"
      >
        <!-- 一级评论内容 -->
        <div class="wx-comment-content">
          <span class="wx-comment-author">{{ item.nickname }}</span>
          <span class="wx-comment-text">{{ item.content }}</span>
        </div>

        <!-- 回复列表（二级评论） -->
        <div v-if="item.replies && item.replies.length > 0" class="wx-replies">
          <div
            v-for="reply in item.replies"
            :key="reply.id"
            class="wx-reply-item"
          >
            <div class="wx-reply-content">
              <span class="wx-comment-author">{{ reply.nickname }}</span>
              <span class="wx-comment-text">{{ reply.content }}</span>
            </div>
            <div class="wx-reply-footer">
              <button
                class="wx-like-action"
                :class="{ active: getLikeStatus(reply.id) }"
                @click="handleLike(reply.id)"
              >
                <i :class="getLikeStatus(reply.id) ? 'bi bi-heart-fill' : 'bi bi-heart'"></i>
                <span v-if="getLikeCount(reply.id) > 0">{{ getLikeCount(reply.id) }}</span>
              </button>
              <span class="wx-dot">·</span>
              <button class="wx-reply-action" @click="startReply(reply, item)">
                回复
              </button>
            </div>
          </div>
        </div>

        <!-- 一级评论底部操作栏 -->
        <div class="wx-comment-footer">
          <button
            class="wx-like-action"
            :class="{ active: getLikeStatus(item.id) }"
            @click="handleLike(item.id)"
          >
            <i :class="getLikeStatus(item.id) ? 'bi bi-heart-fill' : 'bi bi-heart'"></i>
            <span v-if="getLikeCount(item.id) > 0">{{ getLikeCount(item.id) }}</span>
          </button>
          <span class="wx-dot">·</span>
          <button class="wx-reply-action" @click="startReply(item)">
            回复
          </button>
        </div>
      </div>
    </div>

    <!-- 加载更多 -->
    <div v-if="hasMore" class="wx-load-more" @click="loadMore">
      <span>更多评论</span>
      <span class="wx-comment-more-count">共 {{ totalCount }} 条</span>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, nextTick } from 'vue'
import { useCommStore } from '@/store/comm'
import { request } from '@/utils/network'
import { toast } from '@/utils/app'
import owoData from '@/assets/json/OwO.json'

const props = defineProps({
  momentId: {
    type: [String, Number],
    required: true
  },
  isLogin: {
    type: Boolean,
    default: false
  },
  isDarkMode: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['commentAdded'])

const store = useCommStore()

const commentInput = ref('')
const showEmoji = ref(false)
const showInput = ref(false)
const activeTab = ref('颜文字')
const isSubmitting = ref(false)
const textareaRef = ref(null)

const commentList = ref([])
const currentPage = ref(1)
const pageSize = ref(5)
const totalCount = ref(0)

const commentLikes = ref(new Map())
const commentLikeCounts = ref(new Map())

const replyTo = ref(null)

const maxLength = ref(500)

const flatCount = ref(0)

const hasMore = computed(() => {
  return flatCount.value > currentPage.value * pageSize.value
})

const getLikeStatus = (id) => commentLikes.value.get(id) || false
const getLikeCount = (id) => commentLikeCounts.value.get(id) || 0

const autoResize = (e) => {
  const el = e?.target || textareaRef.value
  if (el) {
    el.style.height = 'auto'
    el.style.height = el.scrollHeight + 'px'
  }
}

const toggleInput = () => {
  showInput.value = !showInput.value
  if (!showInput.value) {
    cancelReply()
  }
}

const toggleEmoji = () => {
  showEmoji.value = !showEmoji.value
}

const insertEmoji = (emoji) => {
  commentInput.value += emoji
}

const handleLogin = () => {
  store.switchAuth('login', true)
}

const loadComments = async (reset = false) => {
  if (reset) {
    currentPage.value = 1
    commentList.value = []
  }

  try {
    const [flatRes, countRes] = await Promise.all([
      request.get('/api/comment/flat', {
        bind_id: props.momentId,
        bind_type: 'moments',
        page: currentPage.value,
        limit: pageSize.value
      }),
      request.get('/api/moments/comment_count', {
        bind_id: props.momentId
      }).catch(() => ({ code: 500, data: 0 }))
    ])

    if (flatRes.code === 200) {
      const rawData = flatRes.data?.data || []
      const newList = rawData.map(processComment)
      if (reset) {
        commentList.value = newList
      } else {
        commentList.value = [...commentList.value, ...newList]
      }
      totalCount.value = countRes.code === 200 ? countRes.data : 0
      flatCount.value = flatRes.data?.count || 0
      await initLikeData()
    }
  } catch (err) {
    console.error('加载评论失败:', err)
  }
}

const processComment = (item) => {
  return {
    id: item.id,
    authorId: item.result?.author?.id || item.uid,
    nickname: item.result?.author?.nickname || '匿名用户',
    avatar: item.result?.author?.avatar || '',
    content: item.content || '',
    replies: Array.isArray(item.replies) ? item.replies.map(processReply) : []
  }
}

const processReply = (reply) => {
  return {
    id: reply.id,
    authorId: reply.result?.author?.id || reply.uid,
    nickname: reply.result?.author?.nickname || '匿名用户',
    avatar: reply.result?.author?.avatar || '',
    content: reply.content || ''
  }
}

const handleSubmit = async () => {
  const content = commentInput.value.trim()
  if (!content) return

  isSubmitting.value = true
  try {
    const data = {
      content,
      bind_id: props.momentId,
      bind_type: 'moments'
    }
    if (replyTo.value) {
      data.pid = replyTo.value.pid || replyTo.value.id
    }

    const res = await request.post('/api/comment/create', data)

    if (res.code === 200) {
      toast.success(replyTo.value ? '回复成功' : '评论成功')
      commentInput.value = ''
      replyTo.value = null
      showEmoji.value = false
      await loadComments(true)
      emit('commentAdded')
    } else {
      toast.error(res.msg || '操作失败')
    }
  } catch (err) {
    console.error('提交评论失败:', err)
    toast.error('操作失败')
  } finally {
    isSubmitting.value = false
  }
}

const startReply = (target, parentItem = null) => {
  if (!props.isLogin) {
    handleLogin()
    return
  }

  showInput.value = true
  showEmoji.value = false

  if (parentItem) {
    replyTo.value = { id: target.id, name: target.nickname, pid: parentItem.id }
  } else {
    replyTo.value = { id: target.id, name: target.nickname, pid: target.id }
  }

  commentInput.value = ''
  nextTick(() => {
    const inputs = document.querySelectorAll('.wx-comment-input')
    if (inputs[0]) inputs[0].focus()
  })
}

const cancelReply = () => {
  replyTo.value = null
  commentInput.value = ''
}

const handleLike = async (commentId) => {
  if (!props.isLogin) {
    handleLogin()
    return
  }

  const oldState = getLikeStatus(commentId)
  const oldCount = getLikeCount(commentId)

  commentLikes.value.set(commentId, !oldState)
  commentLikeCounts.value.set(commentId, oldState ? Math.max(0, oldCount - 1) : oldCount + 1)

  try {
    const apiPath = oldState ? '/api/user-likes/unlike' : '/api/user-likes/like'
    const method = oldState ? request.put : request.post
    const res = await method(apiPath, {
      target_type: 'comment',
      target_id: commentId
    })

    if (res.code === 200) {
      if (props.isLogin) {
        const statusRes = await request.get('/api/user-likes/is-liked', {
          target_type: 'comment',
          target_id: commentId
        })
        if (statusRes.code === 200) {
          commentLikes.value.set(commentId, !!statusRes.data?.is_liked)
          commentLikeCounts.value.set(commentId, statusRes.data?.count || 0)
        }
      }
    } else {
      commentLikes.value.set(commentId, oldState)
      commentLikeCounts.value.set(commentId, oldCount)
      toast.error(res.msg || '操作失败')
    }
  } catch (err) {
    commentLikes.value.set(commentId, oldState)
    commentLikeCounts.value.set(commentId, oldCount)
    console.error('评论点赞失败:', err)
  }
}

const initLikeData = async () => {
  const allIds = []
  commentList.value.forEach(c => {
    if (c.id) allIds.push(c.id)
    if (c.replies) {
      c.replies.forEach(r => {
        if (r.id) allIds.push(r.id)
      })
    }
  })

  if (!allIds.length) return

  if (props.isLogin) {
    await Promise.all(allIds.map(async (id) => {
      try {
        const res = await request.get('/api/user-likes/is-liked', {
          target_type: 'comment',
          target_id: id
        })
        if (res.code === 200) {
          commentLikes.value.set(id, !!res.data?.is_liked)
          commentLikeCounts.value.set(id, res.data?.count || 0)
        }
      } catch (err) {
        // ignore
      }
    }))
  } else {
    try {
      const res = await request.get('/api/user-likes/counts', {
        target_type: 'comment',
        target_ids: allIds
      })
      if (res.code === 200 && res.data?.counts) {
        allIds.forEach(id => {
          commentLikeCounts.value.set(id, res.data.counts[String(id)] || 0)
        })
      }
    } catch (err) {
      // ignore
    }
  }
}

const loadMore = async () => {
  currentPage.value++
  await loadComments()
}

watch(() => props.momentId, () => {
  currentPage.value = 1
  commentList.value = []
  loadComments(true)
})

onMounted(() => {
  loadComments(true)
})

defineExpose({ loadComments })
</script>

<style scoped>
.wx-comments {
  width: 100%;
}

/* 顶部操作栏 */
.wx-comments-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
  padding-bottom: 0.625rem;
  border-bottom: 1px solid var(--bs-border-color);
}

.wx-comments-count {
  font-size: 0.875rem;
  color: var(--bs-secondary-color);
}

.wx-comments-count.wx-no-comment {
  color: var(--bs-tertiary-color);
  font-style: italic;
}

/* 复用全局 .wx-btn-outline，仅做尺寸微调 */
.wx-comment-toggle-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.375rem 0.75rem;
  font-size: 0.875rem;
}

.wx-comment-toggle-btn i {
  font-size: 0.95rem;
}

/* 输入区 */
.wx-comment-input-wrap {
  margin-bottom: 0.75rem;
  background: var(--bs-tertiary-bg);
  border: 1px solid var(--bs-border-color);
  border-radius: var(--wx-radius-md);
  padding: 0.75rem;
  transition: var(--wx-transition);
}

.wx-comment-input-wrap:focus-within {
  border-color: var(--bs-primary);
  box-shadow: 0 0 0 3px rgba(var(--bs-primary-rgb), 0.12);
}

.wx-reply-hint {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.8rem;
  color: var(--bs-primary);
  margin-bottom: 0.5rem;
  cursor: pointer;
  padding: 0.25rem 0.625rem;
  background: var(--bs-body-bg);
  border: 1px solid var(--bs-border-color);
  border-radius: var(--wx-radius-sm);
  transition: var(--wx-transition);
}

.wx-reply-hint:hover {
  border-color: var(--bs-primary);
}

.wx-reply-hint i {
  font-size: 0.9rem;
  color: var(--bs-secondary-color);
}

.wx-reply-name {
  font-weight: 600;
}

.wx-comment-input {
  width: 100%;
  border: 1px solid var(--bs-border-color);
  background: var(--bs-body-bg);
  border-radius: var(--wx-radius-sm);
  padding: 0.625rem 0.875rem;
  font-size: 0.9rem;
  line-height: 1.5;
  resize: none;
  min-height: 2.5rem;
  max-height: 8rem;
  color: var(--bs-body-color);
  transition: var(--wx-transition);
}

.wx-comment-input::placeholder {
  color: var(--bs-secondary-color);
}

.wx-comment-input:focus {
  outline: none;
  border-color: var(--bs-primary);
  box-shadow: 0 0 0 3px rgba(var(--bs-primary-rgb), 0.15);
}

.wx-input-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 0.5rem;
}

.wx-input-btn {
  background: transparent;
  border: none;
  font-size: 1.2rem;
  color: var(--bs-secondary-color);
  padding: 0.25rem 0.5rem;
  border-radius: var(--wx-radius-sm);
  cursor: pointer;
  transition: var(--wx-transition);
}

.wx-input-btn:hover,
.wx-input-btn.active {
  color: var(--bs-primary);
  background: rgba(var(--bs-primary-rgb), 0.08);
}

/* 复用全局 .wx-btn-gradient，仅做尺寸微调 */
.wx-send-btn {
  padding: 0.375rem 1.25rem;
  font-size: 0.85rem;
}

.wx-send-btn.small {
  padding: 0.25rem 0.75rem;
  font-size: 0.8rem;
}

/* OwO 表情面板 */
.wx-emoji-panel {
  margin-top: 0.5rem;
  background: var(--bs-body-bg);
  border: 1px solid var(--bs-border-color);
  border-radius: var(--wx-radius-md);
  overflow: hidden;
  box-shadow: var(--wx-shadow-sm);
}

.wx-emoji-tabs {
  display: flex;
  border-bottom: 1px solid var(--bs-border-color);
  background: var(--bs-tertiary-bg);
}

.wx-emoji-tab {
  flex: 1;
  background: transparent;
  border: none;
  padding: 0.5rem 0.5rem;
  font-size: 0.8rem;
  color: var(--bs-secondary-color);
  cursor: pointer;
  border-bottom: 2px solid transparent;
  transition: var(--wx-transition);
}

.wx-emoji-tab:hover {
  color: var(--bs-body-color);
}

.wx-emoji-tab.active {
  color: var(--bs-primary);
  border-bottom-color: var(--bs-primary);
  font-weight: 600;
}

.wx-emoji-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 0.125rem;
  padding: 0.5rem;
  max-height: 12rem;
  overflow-y: auto;
}

.wx-emoji-item {
  background: transparent;
  border: none;
  padding: 0.25rem 0.125rem;
  font-size: 1.15rem;
  cursor: pointer;
  border-radius: var(--wx-radius-sm);
  line-height: 1;
  transition: var(--wx-transition);
}

.wx-emoji-item:hover {
  background: var(--bs-tertiary-bg);
  transform: scale(1.12);
}

/* 登录提示 */
.wx-login-prompt {
  text-align: center;
  font-size: 0.875rem;
  color: var(--bs-primary);
  padding: 0.75rem 0;
  cursor: pointer;
}

.wx-login-prompt:hover {
  text-decoration: underline;
}

/* 评论列表 */
.wx-comment-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.wx-comments-header {
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--bs-border-color);
  margin-bottom: 0.25rem;
}

.wx-comments-title {
  font-size: 0.875rem;
  color: var(--bs-secondary-color);
}

/* 评论项卡片化 */
.wx-comment-item {
  padding: 0.625rem 0.75rem;
  font-size: 0.9rem;
  line-height: 1.6;
  border-radius: var(--wx-radius-md);
  background: var(--bs-body-bg);
  border: 1px solid var(--bs-border-color);
  transition: var(--wx-transition);
}

.wx-comment-item:hover {
  background: var(--bs-tertiary-bg);
  border-color: rgba(var(--bs-primary-rgb), 0.25);
}

.wx-comment-content {
  display: flex;
  flex-wrap: wrap;
  gap: 0.375rem;
  color: var(--bs-body-color);
  word-break: break-word;
}

.wx-comment-author {
  color: var(--bs-primary);
  font-weight: 600;
}

.wx-comment-text {
  color: var(--bs-body-color);
}

/* 回复列表 */
.wx-replies {
  margin-top: 0.5rem;
  padding: 0.5rem 0.625rem;
  background: var(--bs-tertiary-bg);
  border-radius: var(--wx-radius-sm);
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
}

.wx-reply-item {
  padding: 0.25rem 0;
  border-radius: var(--wx-radius-sm);
  transition: var(--wx-transition);
}

.wx-reply-item:hover {
  transform: translateX(2px);
}

.wx-reply-content {
  display: flex;
  flex-wrap: wrap;
  gap: 0.375rem;
  color: var(--bs-body-color);
  word-break: break-word;
}

.wx-reply-footer {
  display: flex;
  align-items: center;
  gap: 0.375rem;
  margin-top: 0.25rem;
}

/* 底部操作栏 */
.wx-comment-footer {
  display: flex;
  align-items: center;
  gap: 0.375rem;
  margin-top: 0.375rem;
}

.wx-like-action,
.wx-reply-action {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  background: transparent;
  border: none;
  font-size: 0.8rem;
  color: var(--bs-secondary-color);
  cursor: pointer;
  padding: 0.25rem 0.5rem;
  border-radius: var(--wx-radius-sm);
  transition: var(--wx-transition);
}

.wx-like-action:hover,
.wx-reply-action:hover {
  color: var(--bs-primary);
  background: rgba(var(--bs-primary-rgb), 0.06);
}

.wx-like-action.active {
  color: var(--bs-danger);
}

.wx-like-action i {
  font-size: 0.85rem;
}

.wx-dot {
  color: var(--bs-tertiary-color);
  font-size: 0.8rem;
}

/* 加载更多 */
.wx-load-more {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem;
  margin-top: 0.5rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--bs-primary);
  cursor: pointer;
  background: var(--bs-body-bg);
  border: 1px solid var(--bs-border-color);
  border-radius: var(--wx-radius-md);
  transition: var(--wx-transition);
}

.wx-load-more:hover {
  border-color: var(--bs-primary);
  background: rgba(var(--bs-primary-rgb), 0.05);
  transform: translateY(-1px);
  box-shadow: var(--wx-shadow-sm);
}

.wx-comment-more-count {
  font-size: 0.75rem;
  color: var(--bs-secondary-color);
  padding: 0.125rem 0.5rem;
  background: var(--bs-tertiary-bg);
  border-radius: var(--wx-radius-sm);
}

/* 移动端 */
@media (max-width: 768px) {
  .wx-comment-input {
    font-size: 0.85rem;
  }

  .wx-comment-item {
    font-size: 0.85rem;
  }

  .wx-comment-footer {
    gap: 0.25rem;
  }

  .wx-emoji-grid {
    grid-template-columns: repeat(6, 1fr);
  }
}
</style>
