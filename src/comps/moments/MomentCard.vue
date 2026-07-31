<template>
  <div class="wx-moment">
    <div class="wx-moment-inner">
      <!-- 左侧头像 -->
      <div class="wx-avatar-wrap">
        <router-link :to="`/author/${authorId}`" class="wx-avatar-link">
          <img
            :src="authorAvatar"
            class="wx-avatar"
            :alt="authorName"
          />
        </router-link>
      </div>

      <!-- 右侧内容 -->
      <div class="wx-content">
        <!-- 昵称 -->
        <router-link
          :to="`/author/${authorId}`"
          class="wx-nickname"
        >{{ authorName }}</router-link>

        <!-- 动态内容 -->
        <div class="wx-text" @click="goDetail">{{ moment.content }}</div>

        <!-- 图片 -->
        <div v-if="imageList.length > 0" class="wx-images" :class="'img-grid-' + getGridType(imageList.length)">
          <div
            v-for="(img, idx) in imageList"
            :key="idx"
            class="wx-img-wrap"
            @click.stop="openImage(idx)"
          >
            <img :src="img" class="wx-img" />
          </div>
        </div>

        <!-- 位置 -->
        <div v-if="moment.location" class="wx-location">
          <i class="bi bi-geo-alt"></i>{{ moment.location }}
        </div>

        <!-- 时间 + 点赞数 + 更多按钮 -->
        <div class="wx-meta">
          <div class="wx-meta-info">
            <span class="wx-time">{{ formatTime(moment.create_time) }}</span>
            <span v-if="likeCount > 0" class="wx-meta-count">
              <i class="bi bi-heart-fill"></i>{{ likeCount }}
            </span>
          </div>
          <div class="wx-more-wrap">
            <button
              class="wx-more-btn"
              @click.stop="toggleActionPanel"
            >
              <i class="bi bi-three-dots"></i>
            </button>

            <!-- 操作面板 -->
            <div
              v-if="showActionPanel"
              class="wx-action-panel"
              @click.stop
            >
              <button
                class="wx-action-item"
                :class="{ active: isLiked }"
                @click="handleLike"
              >
                <i :class="isLiked ? 'bi bi-heart-fill' : 'bi bi-heart'"></i>
                <span>赞</span>
                <span v-if="likeCount > 0" class="wx-action-count">{{ likeCount }}</span>
              </button>
              <div class="wx-action-divider"></div>
              <button
                class="wx-action-item"
                @click="handleToggleComments"
              >
                <i class="bi bi-chat"></i>
                <span>评论</span>
                <span v-if="commentCount > 0" class="wx-action-count">{{ commentCount }}</span>
              </button>
              <template v-if="isOwner">
                <div class="wx-action-divider"></div>
                <button class="wx-action-item" @click="handleEdit">
                  <i class="bi bi-pencil"></i>
                  <span>编辑</span>
                </button>
                <div class="wx-action-divider"></div>
                <button class="wx-action-item danger" @click="handleDelete">
                  <i class="bi bi-trash"></i>
                  <span>删除</span>
                </button>
              </template>
            </div>
          </div>
        </div>

        <!-- 草稿标识 -->
        <span v-if="moment.status === 0" class="wx-draft-tag">草稿</span>
      </div>
    </div>

    <!-- 评论区（内嵌） -->
    <div v-if="showComments" class="wx-comments-section">
      <CommentList
        :moment-id="moment.id"
        :is-login="isLogin"
        :is-dark-mode="isDarkMode"
        @comment-added="onCommentAdded"
        ref="commentListRef"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'
import { request } from '@/utils/network'
import { useCommStore } from '@/store/comm'
import { toast } from '@/utils/app'
import utils from '@/utils/utils'
import CommentList from './CommentList.vue'

const props = defineProps({
  moment: {
    type: Object,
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

const emit = defineEmits(['edit', 'delete', 'toggleComments', 'commentAdded'])

const router = useRouter()
const store = useCommStore()
const commentListRef = ref(null)

const isLiked = ref(false)
const isCollected = ref(false)
const likeCount = ref(0)
const collectCount = ref(0)
const commentCount = ref(0)
const showActionPanel = ref(false)
const showComments = ref(true)

const authorId = computed(() => props.moment.result?.author?.id || props.moment.uid)
const authorName = computed(() => props.moment.result?.author?.nickname || '匿名用户')
const authorAvatar = computed(() => props.moment.result?.author?.avatar || 'https://picsum.photos/80/80')

const isOwner = computed(() => {
  if (!props.isLogin) return false
  const user = store.login?.user
  return user && String(user.id) === String(authorId.value)
})

const imageList = computed(() => {
  const images = props.moment.images
  if (!images) return []
  if (Array.isArray(images)) return images.filter(Boolean)
  if (typeof images === 'string') return images.split(',').map(s => s.trim()).filter(Boolean)
  return []
})

const getGridType = (count) => {
  if (count === 1) return '1'
  if (count <= 3) return '3'
  if (count <= 4) return '4'
  return '9'
}

const formatTime = (timestamp) => {
  if (!timestamp) return ''
  return utils.natureTime(timestamp, 5)
}

const goDetail = () => {
  router.push(`/moments/${props.moment.id}`)
}

const openImage = (idx) => {
  if (window.Fancybox) {
    const gallery = imageList.value.map((src, i) => ({
      src,
      caption: ''
    }))
    Fancybox.show(gallery, { startIndex: idx })
  }
}

const toggleActionPanel = () => {
  showActionPanel.value = !showActionPanel.value
}

const handleToggleComments = () => {
  showActionPanel.value = false
  showComments.value = !showComments.value
  emit('toggleComments', props.moment.id)
}

const handleEdit = () => {
  showActionPanel.value = false
  emit('edit', props.moment)
}

const handleDelete = async () => {
  showActionPanel.value = false
  if (!confirm('确定要删除这条动态吗？')) return

  try {
    const res = await request.delete('/api/moments/remove', {
      data: { ids: String(props.moment.id) }
    })
    if (res.code === 200) {
      toast.success('删除成功')
      emit('delete', props.moment.id)
    } else {
      toast.error(res.msg || '删除失败')
    }
  } catch (err) {
    console.error('删除失败:', err)
    toast.error('删除失败')
  }
}

const handleLike = async () => {
  if (!props.isLogin) {
    store.switchAuth('login', true)
    return
  }

  const oldState = isLiked.value
  const oldCount = likeCount.value

  isLiked.value = !oldState
  likeCount.value = oldState ? Math.max(0, oldCount - 1) : oldCount + 1

  try {
    const apiPath = oldState ? '/api/user-likes/unlike' : '/api/user-likes/like'
    const method = oldState ? request.put : request.post
    const res = await method(apiPath, {
      target_type: 'moment',
      target_id: props.moment.id
    })
    if (res.code === 200) {
      showActionPanel.value = false
      await refreshCounts()
    } else {
      isLiked.value = oldState
      likeCount.value = oldCount
      toast.error(res.msg || '操作失败')
    }
  } catch (err) {
    isLiked.value = oldState
    likeCount.value = oldCount
    console.error('点赞失败:', err)
  }
}

const refreshCounts = async () => {
  const momentId = props.moment.id
  try {
    const requests = []
    if (props.isLogin) {
      requests.push(
        request.get('/api/user-likes/is-liked', {
          target_type: 'moment', target_id: momentId
        }).then(res => {
          if (res.code === 200) {
            isLiked.value = !!res.data?.is_liked
            likeCount.value = res.data?.count || 0
          }
        })
      )
      requests.push(
        request.get('/api/user-collects/is-collected', {
          target_type: 'moment', target_id: momentId
        }).then(res => {
          if (res.code === 200) {
            isCollected.value = !!res.data?.is_collected
            collectCount.value = res.data?.count || 0
          }
        })
      )
    } else {
      requests.push(
        request.get('/api/user-likes/counts', {
          target_type: 'moment', target_ids: [momentId]
        }).then(res => {
          if (res.code === 200 && res.data?.counts) {
            likeCount.value = res.data.counts[String(momentId)] || 0
          }
        })
      )
      requests.push(
        request.get('/api/user-collects/counts', {
          target_type: 'moment', target_ids: [momentId]
        }).then(res => {
          if (res.code === 200 && res.data?.counts) {
            collectCount.value = res.data.counts[String(momentId)] || 0
          }
        })
      )
    }
    requests.push(
      request.get('/api/moments/comment_count', { bind_id: momentId }).then(res => {
        if (res.code === 200) {
          commentCount.value = res.data || 0
        }
      })
    )
    await Promise.all(requests)
  } catch (err) {
    console.error('刷新数量失败:', err)
  }
}

const batchLoadActions = async () => {
  await refreshCounts()
}

const onCommentAdded = () => {
  refreshCounts()
  emit('commentAdded')
}

const handleClickOutside = (event) => {
  if (showActionPanel.value && !event.target.closest('.wx-more-wrap')) {
    showActionPanel.value = false
  }
}

onMounted(() => {
  batchLoadActions()
  document.addEventListener('click', handleClickOutside)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', handleClickOutside)
})

defineExpose({ refreshCounts, batchLoadActions })
</script>

<style scoped>
.wx-moment {
  padding: 0;
}

.wx-moment-inner {
  display: flex;
  gap: 12px;
}

/* 左侧头像 */
.wx-avatar-wrap {
  flex-shrink: 0;
}

.wx-avatar {
  width: 42px;
  height: 42px;
  border-radius: 6px;
  object-fit: cover;
  display: block;
}

.wx-avatar-link {
  text-decoration: none;
}

/* 右侧内容 */
.wx-content {
  flex: 1;
  min-width: 0;
  position: relative;
}

.wx-nickname {
  display: inline-block;
  font-size: 15px;
  font-weight: 600;
  color: #576b95;
  text-decoration: none;
  margin-bottom: 4px;
}

.wx-nickname:hover {
  text-decoration: underline;
}

.wx-text {
  font-size: 15px;
  line-height: 1.5;
  color: var(--bs-body-color);
  word-break: break-word;
  white-space: pre-wrap;
  margin-bottom: 8px;
  cursor: pointer;
}

/* 图片网格 */
.wx-images {
  display: grid;
  gap: 4px;
  margin-bottom: 8px;
}

.wx-images.img-grid-1 {
  grid-template-columns: 1fr;
  max-width: 260px;
}

.wx-images.img-grid-3 {
  grid-template-columns: repeat(3, 1fr);
  max-width: 280px;
}

.wx-images.img-grid-4 {
  grid-template-columns: repeat(2, 1fr);
  max-width: 280px;
}

.wx-images.img-grid-9 {
  grid-template-columns: repeat(3, 1fr);
  max-width: 320px;
}

.wx-img-wrap {
  position: relative;
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: 4px;
  cursor: pointer;
}

.img-grid-1 .wx-img-wrap {
  aspect-ratio: auto;
  max-height: 260px;
}

.wx-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.img-grid-1 .wx-img {
  max-height: 260px;
  width: auto;
  object-fit: contain;
}

/* 位置 */
.wx-location {
  font-size: 12px;
  color: #576b95;
  margin-bottom: 6px;
}

.wx-location i {
  margin-right: 2px;
}

/* 元信息 */
.wx-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 4px;
}

.wx-meta-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.wx-time {
  font-size: 12px;
  color: var(--bs-secondary-color);
}

.wx-meta-count {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  font-size: 12px;
  color: #fa5151;
}

.wx-meta-count i {
  font-size: 12px;
}

.wx-more-btn {
  width: 24px;
  height: 24px;
  border: none;
  background: transparent;
  color: var(--bs-secondary-color);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.15s;
}

.wx-more-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.wx-more-btn:hover {
  background: var(--bs-secondary-bg);
  color: var(--bs-body-color);
}

.wx-more-btn i {
  font-size: 14px;
}

/* 操作面板 */
.wx-action-panel {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 4px;
  background: var(--bs-tertiary-bg);
  border-radius: 6px;
  display: flex;
  align-items: center;
  padding: 4px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
  z-index: 10;
  animation: slideDown 0.15s ease;
  white-space: nowrap;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.wx-action-item {
  display: flex;
  align-items: center;
  gap: 4px;
  background: none;
  border: none;
  color: var(--bs-body-color);
  font-size: 13px;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.15s;
  white-space: nowrap;
}

.wx-action-item:hover {
  background: var(--bs-secondary-bg);
}

.wx-action-item.active {
  color: #fa5151;
}

.wx-action-item.danger {
  color: var(--bs-danger);
}

.wx-action-count {
  font-size: 12px;
  color: var(--bs-secondary-color);
}

.wx-action-divider {
  width: 1px;
  height: 14px;
  background: var(--bs-border-color);
  margin: 0 2px;
}

/* 草稿标签 */
.wx-draft-tag {
  position: absolute;
  top: 0;
  right: 0;
  font-size: 11px;
  background: var(--bs-warning);
  color: var(--bs-dark);
  padding: 1px 6px;
  border-radius: 3px;
  font-weight: 500;
}

/* 评论区 */
.wx-comments-section {
  background: var(--bs-secondary-bg);
  border-radius: 6px;
  margin-top: 8px;
  padding: 8px 12px;
}

/* 分隔线 */
.wx-divider {
  height: 8px;
  border-bottom: 1px solid var(--bs-border-color-translucent);
  margin-top: 8px;
}

/* 移动端 */
@media (max-width: 768px) {
  .wx-avatar {
    width: 38px;
    height: 38px;
  }

  .wx-text {
    font-size: 14px;
  }

  .wx-images.img-grid-1 {
    max-width: 240px;
  }

  .wx-images.img-grid-3 {
    max-width: 260px;
  }

  .wx-images.img-grid-9 {
    max-width: 280px;
  }

  .img-grid-1 .wx-img-wrap,
  .img-grid-1 .wx-img {
    max-height: 240px;
  }

  .wx-nickname {
    font-size: 14px;
  }
}

/* 字体放大 +1px */
.wx-nickname,
.wx-text { font-size: 16px; }

.wx-more-btn i { font-size: 15px; }

.wx-action-item { font-size: 14px; }

.wx-location,
.wx-time,
.wx-meta-count,
.wx-meta-count i,
.wx-action-count { font-size: 13px; }

.wx-draft-tag { font-size: 12px; }

@media (max-width: 768px) {
  .wx-text,
  .wx-nickname { font-size: 15px; }
}
</style>
