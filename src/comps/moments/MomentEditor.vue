<template>
  <div class="moment-editor card shadow-sm">
    <div class="card-body p-3">
      <!-- 标题 -->
      <div class="d-flex align-items-center mb-3">
        <h5 class="mb-0">
          <i class="bi bi-pencil-square me-2"></i>
          {{ isEditing ? '编辑动态' : '发布动态' }}
        </h5>
        <button v-if="isEditing" class="btn btn-sm btn-outline-secondary ms-auto" @click="handleCancel">
          <i class="bi bi-x-lg me-1"></i>取消编辑
        </button>
      </div>

      <!-- 内容输入 -->
      <div class="mb-3">
        <textarea
          v-model="formData.content"
          class="form-control border border-secondary-subtle bg-body"
          placeholder="分享你的想法..."
          rows="4"
          maxlength="2000"
          style="resize: vertical;"
        ></textarea>
        <div class="d-flex justify-content-between mt-1">
          <small class="text-muted">{{ formData.content.length }}/2000</small>
        </div>
      </div>

      <!-- 图片上传 -->
      <div class="mb-3">
        <div class="d-flex align-items-center gap-2 mb-2">
          <button
            type="button"
            class="btn btn-outline-primary btn-sm"
            @click="handleUploadImage"
            :disabled="uploadingImage || imageList.length >= MAX_IMAGES"
          >
            <i class="bi" :class="uploadingImage ? 'bi-arrow-clockwise spin' : 'bi-image'"></i>
            {{ uploadingImage ? '上传中...' : '添加图片' }}
          </button>
          <small class="text-muted">
            最多 {{ MAX_IMAGES }} 张
            <span v-if="imageList.length > 0" class="ms-1">{{ imageList.length }}/{{ MAX_IMAGES }}</span>
          </small>
        </div>

        <!-- 图片预览 -->
        <div v-if="imageList.length > 0" class="image-preview-grid">
          <div
            v-for="(img, idx) in imageList"
            :key="idx"
            class="image-preview-item"
          >
            <img :src="img" :alt="`图片 ${idx + 1}`" />
            <button
              type="button"
              class="btn btn-danger btn-sm image-remove-btn"
              @click="removeImage(idx)"
            >
              <i class="bi bi-x"></i>
            </button>
          </div>
        </div>

        <!-- 图片URL输入 -->
        <div v-if="showImageUrlInput" class="mt-2">
          <div class="input-group input-group-sm">
            <input
              v-model="newImageUrl"
              type="text"
              class="form-control"
              placeholder="输入图片URL..."
              @keyup.enter="addImageUrl"
            />
            <button class="btn btn-outline-primary" @click="addImageUrl" :disabled="!newImageUrl.trim() || imageList.length >= MAX_IMAGES">
              添加
            </button>
            <button class="btn btn-outline-secondary" @click="showImageUrlInput = false">
              取消
            </button>
          </div>
        </div>
      </div>

      <!-- 位置信息 -->
      <div class="mb-3">
        <div class="input-group input-group-sm">
          <span class="input-group-text"><i class="bi bi-geo-alt"></i></span>
          <v-region-selects
            v-model="regionValues"
            :city="false"
            :area="false"
            :town="false"
            class="flex-grow-1"
            @change="handleRegionChange"
          />
        </div>
      </div>

      <!-- 操作按钮 -->
      <div class="d-flex gap-2 justify-content-end">
        <button
          type="button"
          class="btn btn-outline-secondary"
          @click="handleSaveDraft"
          :disabled="isSubmitting || !formData.content.trim()"
        >
          <i class="bi bi-save me-1"></i>
          {{ isSubmitting ? '保存中...' : '保存草稿' }}
        </button>
        <button
          type="button"
          class="btn btn-primary"
          @click="handlePublish"
          :disabled="isSubmitting || !formData.content.trim()"
        >
          <i class="bi bi-send me-1"></i>
          {{ isSubmitting ? '发布中...' : '发布' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { request, uploadImage as uploadImageUtil } from '@/utils/network'
import { toast } from '@/utils/app'

const props = defineProps({
  editMoment: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['published', 'draftSaved', 'cancelEdit'])

const MAX_IMAGES = 9

// 表单数据
const formData = ref({
  content: '',
  images: '',
  location: ''
})

const isSubmitting = ref(false)
const uploadingImage = ref(false)
const showImageUrlInput = ref(false)
const newImageUrl = ref('')
const regionValues = ref({})

// 是否编辑模式
const isEditing = computed(() => !!props.editMoment)

// 图片列表
const imageList = computed(() => {
  const images = formData.value.images
  if (!images) return []
  if (Array.isArray(images)) return images.filter(Boolean)
  if (typeof images === 'string') return images.split(',').map(s => s.trim()).filter(Boolean)
  return []
})

// 监听编辑数据变化
watch(() => props.editMoment, (moment) => {
  if (moment) {
    formData.value = {
      content: moment.content || '',
      images: moment.images || '',
      location: moment.location || ''
    }
  }
}, { immediate: true })

// 上传图片
const handleUploadImage = async () => {
  if (uploadingImage.value) return
  if (imageList.value.length >= MAX_IMAGES) {
    toast.warning(`最多只能上传 ${MAX_IMAGES} 张图片`)
    return
  }

  uploadingImage.value = true

  try {
    const imageUrl = await uploadImageUtil()
    if (imageUrl) {
      const currentImages = imageList.value
      currentImages.push(imageUrl)
      formData.value.images = currentImages.join(',')
      toast.success('图片上传成功')
    }
  } catch (err) {
    if (err.message === '已取消选择' || err.message === '未选择文件') {
      // 用户主动取消，不提示错误
      return
    }
    console.error('图片上传失败:', err)
    toast.error(err.message || '图片上传失败')
  } finally {
    uploadingImage.value = false
  }
}

// 添加图片URL
const addImageUrl = () => {
  const url = newImageUrl.value.trim()
  if (!url) return

  if (imageList.value.length >= MAX_IMAGES) {
    toast.warning(`最多只能上传 ${MAX_IMAGES} 张图片`)
    return
  }

  if (!/^https?:\/\//.test(url)) {
    toast.error('请输入有效的图片链接')
    return
  }

  const currentImages = imageList.value
  currentImages.push(url)
  formData.value.images = currentImages.join(',')
  newImageUrl.value = ''
  showImageUrlInput.value = false
  toast.success('图片添加成功')
}

// 移除图片
const removeImage = (index) => {
  const currentImages = imageList.value
  currentImages.splice(index, 1)
  formData.value.images = currentImages.join(',')
}

// 地区选择变化
const handleRegionChange = (data) => {
  if (data && data.province) {
    formData.value.location = data.province.value || ''
  }
}

// 保存草稿
const handleSaveDraft = async () => {
  if (!formData.value.content.trim()) {
    toast.error('请输入动态内容')
    return
  }

  isSubmitting.value = true

  try {
    const data = {
      content: formData.value.content,
      images: formData.value.images,
      location: formData.value.location,
      status: 0 // 草稿
    }

    let res
    if (isEditing.value) {
      // 编辑模式 - 使用 PUT 方法
      data.id = props.editMoment.id
      res = await request.put('/api/moments/update', data)
    } else {
      // 新建模式
      res = await request.post('/api/moments/create', data)
    }

    if (res.code === 200) {
      toast.success('草稿保存成功')
      resetForm()
      emit('draftSaved', res.data)
    } else {
      toast.error(res.msg || '保存失败')
    }
  } catch (err) {
    console.error('保存草稿失败:', err)
    toast.error('保存失败，请稍后重试')
  } finally {
    isSubmitting.value = false
  }
}

// 发布动态
const handlePublish = async () => {
  if (!formData.value.content.trim()) {
    toast.error('请输入动态内容')
    return
  }

  isSubmitting.value = true

  try {
    const data = {
      content: formData.value.content,
      images: formData.value.images,
      location: formData.value.location,
      status: 1 // 发布
    }

    let res
    if (isEditing.value) {
      // 编辑模式 - 使用 PUT 方法
      data.id = props.editMoment.id
      res = await request.put('/api/moments/update', data)
    } else {
      // 新建模式
      res = await request.post('/api/moments/create', data)
    }

    if (res.code === 200) {
      toast.success(isEditing.value ? '更新成功' : '发布成功')
      resetForm()
      emit('published', res.data)
    } else {
      toast.error(res.msg || '发布失败')
    }
  } catch (err) {
    console.error('发布动态失败:', err)
    toast.error('发布失败，请稍后重试')
  } finally {
    isSubmitting.value = false
  }
}

// 取消编辑
const handleCancel = () => {
  resetForm()
  emit('cancelEdit')
}

// 重置表单
const resetForm = () => {
  formData.value = {
    content: '',
    images: '',
    location: ''
  }
  regionValues.value = {}
}

// 暴露方法供父组件调用
defineExpose({ resetForm })
</script>

<style scoped>
.moment-editor {
  margin-bottom: 1rem;
}

/* 图片预览网格 */
.image-preview-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  gap: 8px;
  margin-top: 8px;
}

.image-preview-item {
  position: relative;
  aspect-ratio: 1;
  border-radius: 8px;
  overflow: hidden;
  background-color: var(--bs-secondary-bg);
}

.image-preview-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-remove-btn {
  position: absolute;
  top: 4px;
  right: 4px;
  width: 24px;
  height: 24px;
  padding: 0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
}

/* 加载动画 */
.spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* 输入框焦点 */
:deep(textarea:focus),
:deep(input:focus) {
  border-color: var(--bs-primary) !important;
  box-shadow: 0 0 0 0.2rem rgba(var(--bs-primary-rgb), 0.25) !important;
  outline: none !important;
}

/* 按钮效果 */
:deep(.btn) {
  transition: all 0.2s ease;
}

:deep(.btn-primary:hover:not(:disabled)) {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(var(--bs-primary-rgb), 0.3);
}

/* 移动端适配 */
@media (max-width: 768px) {
  .image-preview-grid {
    grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
  }
}
</style>
