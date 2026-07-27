<template>
  <div class="moments-container">
    <div class="card mt-2">
      <div class="card-body">
        <span class="card-title">动态</span>
      </div>
    </div>
    <div v-if="isDetail" class="mt-2 mb-2">
      <button 
        type="button" 
        class="btn btn-primary btn-sm"
        @click="goBack"
      >
        <i class="bi bi-arrow-left me-1"></i>
        返回动态列表
      </button>
    </div>

    <MomentEditor
      v-if="!isDetail && isLogin"
      mode="create"
      @published="onMomentPublished"
      @draft-saved="onMomentPublished"
    />

    <MomentEditor
      v-if="editData"
      mode="edit"
      :editData="editData"
      @updated="onMomentUpdated"
      @cancelled="editData = null"
    />

    <div v-if="isDetail && loading && !singleMoment" class="text-center py-8">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="mt-2 text-muted">加载中...</p>
    </div>

    <div v-else-if="isDetail && !singleMoment" class="alert alert-light text-center py-8">
      <i class="bi bi-chat-dots text-4xl text-muted mb-2"></i>
      <p class="text-muted">动态不存在</p>
    </div>

    <div v-else-if="isDetail && singleMoment" class="moment-detail">
      <MomentCard
        :moment="singleMoment"
        :likeStatus="!!momentLikeStatus[singleMoment.id]"
        :collectStatus="!!momentCollectStatus[singleMoment.id]"
        :likeCount="momentLikeCounts[singleMoment.id] || 0"
        :collectCount="momentCollectCounts[singleMoment.id] || 0"
        :isOwner="canEdit(singleMoment)"
        :commentExpanded="expandedCommentId === singleMoment.id"
        :hideCommentBtn="true"
        @like="handleLike"
        @collect="handleCollect"
        @share="shareMoment"
        @toggle-comment="toggleComment"
        @edit="startEdit"
        @delete="deleteMoment"
        @preview-image="previewImageSrc = $event"
      >
        <template #comments>
          <CommentList
            :bindId="singleMoment.id"
            bindType="moments"
            @comment-added="singleMoment.comment_count = (singleMoment.comment_count || 0) + 1"
          />
        </template>
      </MomentCard>
    </div>

    <div v-else-if="loading && momentList.length === 0" class="text-center py-8 mt-2">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Loading...</span>
      </div>
      <p class="mt-2 text-muted">加载中...</p>
    </div>

    <div v-else-if="momentList.length === 0 && !loading" class="alert alert-light text-center py-8">
      <i class="bi bi-chat-dots text-4xl text-muted mb-2"></i>
      <p class="text-muted">暂无动态内容</p>
    </div>

    <div v-else class="moment-list mt-2">
      <MomentCard
        v-for="moment in momentList"
        :key="moment.id"
        :moment="moment"
        :likeStatus="!!momentLikeStatus[moment.id]"
        :collectStatus="!!momentCollectStatus[moment.id]"
        :likeCount="momentLikeCounts[moment.id] || 0"
        :collectCount="momentCollectCounts[moment.id] || 0"
        :isOwner="canEdit(moment)"
        :commentExpanded="expandedCommentId === moment.id"
        @like="handleLike"
        @collect="handleCollect"
        @share="shareMoment"
        @toggle-comment="toggleComment"
        @edit="startEdit"
        @delete="deleteMoment"
        @preview-image="previewImageSrc = $event"
      >
        <template #comments>
          <CommentList
            v-if="expandedCommentId === moment.id"
            :bindId="moment.id"
            bindType="moments"
            @comment-added="moment.comment_count = (moment.comment_count || 0) + 1"
          />
        </template>
      </MomentCard>
    </div>

    <div v-if="!isDetail && !loading && hasMore" class="text-center py-4">
      <button 
        type="button" 
        class="btn btn-outline-secondary"
        @click="loadMore"
        :disabled="loadingMore"
      >
        <span v-if="loadingMore" class="spinner-border spinner-border-sm me-2"></span>
        {{ loadingMore ? '加载中...' : '加载更多' }}
      </button>
    </div>

    <div v-if="previewImageSrc" class="fixed inset-0 bg-black bg-opacity-90 flex items-center justify-center z-50" @click="previewImageSrc = ''">
      <img :src="previewImageSrc" class="max-w-full max-h-full" />
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useCommStore } from '@/store/comm'
import { request } from '@/utils/network'
import { toast, usePageTitle } from '@/utils/app'
import utils from '@/utils/utils'
import MomentCard from '@/comps/moments/MomentCard.vue'
import CommentList from '@/comps/moments/CommentList.vue'
import MomentEditor from '@/comps/moments/MomentEditor.vue'

const { setDynamicTitle, setLoadingTitle, setErrorTitle } = usePageTitle({
  staticTitle: '动态',
  defaultTitle: '动态'
})

const router = useRouter()
const route = useRoute()
const store = useCommStore()

const momentList = ref([])
const singleMoment = ref(null)
const loading = ref(true)
const loadingMore = ref(false)
const hasMore = ref(true)
const page = ref(1)
const pageSize = 5
const editData = ref(null)
const expandedCommentId = ref(null)
const previewImageSrc = ref('')

const momentLikeStatus = reactive({})
const momentCollectStatus = reactive({})
const momentLikeCounts = reactive({})
const momentCollectCounts = reactive({})

const isDetail = computed(() => !!route.params.id)

const isLogin = computed(() => {
  const loginState = store.login
  return loginState.finish && !utils.is.empty(loginState.user)
})

const loggedInUserId = computed(() => {
  return store.login.user?.id
})

const canEdit = (moment) => {
  if (!isLogin.value) return false
  return moment.uid === loggedInUserId.value
}

const batchLoadMomentActions = async (momentIds) => {
  if (!momentIds.length) return
  const idsStr = momentIds.join(',')

  const promises = [
    request.get('/api/user-likes/counts', {
      target_type: 'moment',
      target_ids: idsStr
    }).then(res => {
      if (res.code === 200 && res.data?.counts) {
        Object.entries(res.data.counts).forEach(([id, count]) => {
          momentLikeCounts[id] = Number(count)
        })
      }
    }).catch(err => console.error('获取点赞数失败', err)),

    request.get('/api/user-collects/counts', {
      target_type: 'moment',
      target_ids: idsStr
    }).then(res => {
      if (res.code === 200 && res.data?.counts) {
        Object.entries(res.data.counts).forEach(([id, count]) => {
          momentCollectCounts[id] = Number(count)
        })
      }
    }).catch(err => console.error('获取收藏数失败', err))
  ]

  if (isLogin.value) {
    promises.push(
      request.get('/api/user-likes/likes', { target_type: 'moment' })
        .then(res => {
          if (res.code === 200 && res.data?.list) {
            const likedIds = new Set(res.data.list.map(item => String(item.target_id)))
            momentIds.forEach(id => {
              momentLikeStatus[id] = likedIds.has(String(id))
            })
          }
        }).catch(err => console.error('获取点赞状态失败', err)),
      
      request.get('/api/user-collects/collects', { target_type: 'moment' })
        .then(res => {
          if (res.code === 200 && res.data?.list) {
            const collectedIds = new Set(res.data.list.map(item => String(item.target_id)))
            momentIds.forEach(id => {
              momentCollectStatus[id] = collectedIds.has(String(id))
            })
          }
        }).catch(err => console.error('获取收藏状态失败', err))
    )
  } else {
    momentIds.forEach(id => {
      momentLikeStatus[id] = false
      momentCollectStatus[id] = false
    })
  }

  await Promise.all(promises)
}

const fetchMomentStats = async (momentId) => {
  if (utils.is.empty(momentId)) return

  const inList = momentList.value.find(m => String(m.id) === String(momentId))
  const target = isDetail.value && singleMoment.value && String(singleMoment.value.id) === String(momentId)
    ? singleMoment.value
    : inList
  if (!target) return

  try {
    const commentRes = await request.get('/api/moments/comment', {
      bind_id: momentId,
      page: 1,
      limit: 1,
      silentError: true
    })

    if (commentRes.code === 200 && commentRes.data) {
      target.comment_count = commentRes.data.total ?? commentRes.data.count ?? 0
    } else if (commentRes.code === 204) {
      target.comment_count = 0
    }
  } catch (err) {
  }
}

const handleLike = async (moment) => {
  if (!isLogin.value) {
    toast.warning('请登录后再操作')
    return
  }

  const momentId = moment.id
  const currentStatus = !!momentLikeStatus[momentId]
  const newStatus = !currentStatus
  const currentCount = momentLikeCounts[momentId] || 0
  const newCount = Math.max(0, currentCount + (newStatus ? 1 : -1))

  momentLikeStatus[momentId] = newStatus
  momentLikeCounts[momentId] = newCount

  const apiPath = newStatus ? '/api/user-likes/like' : '/api/user-likes/unlike'
  
  try {
    const res = await (newStatus ? request.post : request.put)(apiPath, {
      target_type: 'moment',
      target_id: momentId
    })

    if (res.code == 200) {
      toast.success(res.msg || (newStatus ? '点赞成功！' : '取消点赞成功！'))
      request.get('/api/user-likes/counts', {
        target_type: 'moment',
        target_ids: momentId
      }).then(res => {
        if (res.code === 200 && res.data?.counts) {
          momentLikeCounts[momentId] = Number(res.data.counts[momentId] || 0)
        }
      }).catch(err => console.error('校准点赞数失败', err))
    } else {
      momentLikeStatus[momentId] = currentStatus
      momentLikeCounts[momentId] = currentCount
      toast.error(res.msg || '操作失败')
    }
  } catch (error) {
    momentLikeStatus[momentId] = currentStatus
    momentLikeCounts[momentId] = currentCount
    toast.error('操作失败，请稍后重试')
  }
}

const handleCollect = async (moment) => {
  if (!isLogin.value) {
    toast.warning('请登录后再操作')
    return
  }

  const momentId = moment.id
  const currentStatus = !!momentCollectStatus[momentId]
  const newStatus = !currentStatus
  const currentCount = momentCollectCounts[momentId] || 0
  const newCount = Math.max(0, currentCount + (newStatus ? 1 : -1))

  momentCollectStatus[momentId] = newStatus
  momentCollectCounts[momentId] = newCount

  const apiPath = newStatus ? '/api/user-collects/collect' : '/api/user-collects/uncollect'
  
  try {
    const res = await (newStatus ? request.post : request.put)(apiPath, {
      target_type: 'moment',
      target_id: momentId
    })

    if (res.code == 200) {
      toast.success(res.msg || (newStatus ? '收藏成功！' : '取消收藏成功！'))
      request.get('/api/user-collects/counts', {
        target_type: 'moment',
        target_ids: momentId
      }).then(res => {
        if (res.code === 200 && res.data?.counts) {
          momentCollectCounts[momentId] = Number(res.data.counts[momentId] || 0)
        }
      }).catch(err => console.error('校准收藏数失败', err))
    } else {
      momentCollectStatus[momentId] = currentStatus
      momentCollectCounts[momentId] = currentCount
      toast.error(res.msg || '操作失败')
    }
  } catch (error) {
    momentCollectStatus[momentId] = currentStatus
    momentCollectCounts[momentId] = currentCount
    toast.error('操作失败，请稍后重试')
  }
}

const shareMoment = async (moment) => {
  const url = `${window.location.origin}/moments/${moment.id}`

  if (isLogin.value) {
    try {
      await request.post('/api/exp/share', {
        bind_type: 'moments',
        bind_id: moment.id
      })
    } catch (error) {
      console.error('分享经验值失败:', error)
    }
  }

  navigator.clipboard.writeText(url).then(() => {
    toast.success('链接已复制')
  }).catch(() => {
    toast.error('复制失败')
  })
}

const toggleComment = (moment) => {
  if (expandedCommentId.value === moment.id) {
    expandedCommentId.value = null
  } else {
    expandedCommentId.value = moment.id
  }
}

const startEdit = (moment) => {
  editData.value = {
    id: moment.id,
    content: moment.content,
    images: Array.isArray(moment.images) ? [...moment.images] : (moment.images ? moment.images.split(',') : []),
    location: moment.location || ''
  }
}

const deleteMoment = async (moment) => {
  if (!confirm('确定要删除这条动态吗？')) return

  try {
    const { code, msg } = await request.delete('/api/moments/remove', {
      ids: moment.id
    })

    if (code == 200) {
      toast.success(msg || '删除成功')
      if (isDetail.value) {
        router.push('/moments')
      } else {
        loadMoments(true)
      }
    } else {
      toast.error(msg || '删除失败')
    }
  } catch (error) {
    toast.error('删除失败：' + (error.message || '请稍后重试'))
  }
}

const onMomentPublished = () => {
  loadMoments(true)
}

const onMomentUpdated = () => {
  editData.value = null
  if (isDetail.value) {
    loadSingleMoment()
  } else {
    loadMoments(true)
  }
}

const goBack = () => {
  singleMoment.value = null
  expandedCommentId.value = null
  router.push('/moments')
}

const loadMoments = async (reset = false) => {
  if (reset) {
    page.value = 1
    momentList.value = []
    hasMore.value = true
    loading.value = true
  }

  try {
    const { code, msg, data: resData } = await request.get('/api/moments/all', {
      page: page.value,
      limit: pageSize,
      order: 'create_time desc',
      where: JSON.stringify({ status: 1 })
    })

    if (code == 200) {
      const data = resData.data || []
      data.forEach(item => {
        if (item.images) {
          item.images = item.images.split(',').filter(img => img.trim())
        } else {
          item.images = []
        }
      })

      if (reset) {
        momentList.value = data
      } else {
        momentList.value = [...momentList.value, ...data]
      }

      const momentIds = data.map(item => item.id)
      
      await Promise.all([
        batchLoadMomentActions(momentIds),
        ...data.map(item => fetchMomentStats(item.id))
      ])

      hasMore.value = data.length === pageSize
    } else {
      toast.error(msg || '获取动态失败')
    }
  } catch (error) {
    console.error('获取动态失败:', error)
    toast.error('获取动态失败')
  } finally {
    loading.value = false
    loadingMore.value = false
  }
}

const loadSingleMoment = async () => {
  loading.value = true
  try {
    const { code, msg, data } = await request.get('/api/moments/one', {
      id: route.params.id
    })

    if (code == 200) {
      if (data.images) {
        data.images = data.images.split(',').filter(img => img.trim())
      } else {
        data.images = []
      }
      singleMoment.value = data
      expandedCommentId.value = data.id
      
      await Promise.all([
        batchLoadMomentActions([data.id]),
        fetchMomentStats(data.id)
      ])
    } else {
      toast.error(msg || '获取动态失败')
    }
  } catch (error) {
    console.error('获取动态失败:', error)
    toast.error('获取动态失败')
  } finally {
    loading.value = false
  }
}

const loadMore = () => {
  if (loadingMore.value || !hasMore.value) return
  loadingMore.value = true
  page.value++
  loadMoments()
}

onMounted(() => {
  if (isDetail.value) {
    loadSingleMoment()
  } else {
    loadMoments()
  }
})

watch(() => route.params.id, (newId, oldId) => {
  if (newId) {
    loadSingleMoment()
  } else if (oldId) {
    singleMoment.value = null
    expandedCommentId.value = null
    loadMoments(true)
  }
})
</script>

<style scoped>
.moment-list {
  margin-top: 0;
}

.moment-detail {
  margin-top: 0;
}
</style>