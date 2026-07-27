<template>
  <div class="author-page-wrapper mt-2">
    <div v-if="loading" class="row g-3">
      <div class="col-12">
        <div class="card shadow-sm">
          <div class="card-body">
            <div class="placeholder-glow">
              <div class="placeholder col-12 mb-3" style="height: 160px;"></div>
              <div class="d-flex gap-3 mb-3">
                <div class="placeholder rounded" style="width: 100px; height: 100px;"></div>
                <div class="flex-grow-1">
                  <div class="placeholder col-6 mb-2" style="height: 24px;"></div>
                  <div class="placeholder col-4 mb-2" style="height: 16px;"></div>
                  <div class="placeholder col-8" style="height: 16px;"></div>
                </div>
              </div>
              <div class="placeholder col-12" style="height: 80px;"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-else-if="error" class="card shadow-sm">
      <div class="card-body text-center py-5">
        <i class="bi bi-exclamation-circle text-danger" style="font-size: 3rem;"></i>
        <p class="mt-3 text-body-secondary">{{ error }}</p>
        <button @click="fetchUserInfo" class="btn btn-outline-primary btn-sm">重试</button>
      </div>
    </div>

    <div v-else-if="!userInfo" class="card shadow-sm">
      <div class="card-body text-center py-5">
        <i class="bi bi-person-x text-body-secondary" style="font-size: 3rem;"></i>
        <p class="mt-3 text-body-secondary">用户不存在</p>
      </div>
    </div>

    <template v-else>
      <div class="row g-3 mb-3">
        <div class="col-12">
          <div class="card shadow-sm overflow-hidden">
            <div class="card-body">
              <div class="d-flex align-items-end gap-3">
                <div class="position-relative flex-shrink-0">
                  <img 
                    :src="userInfo.avatar || defaultAvatar" 
                    :alt="userInfo.nickname"
                    class="rounded-3 border border-4 border-white shadow-sm bg-white"
                    width="110"
                    height="110"
                    style="object-fit: cover;"
                    @error="handleAvatarError"
                  >
                </div>
                
                <div class="flex-grow-1 pb-1">
                  <div class="d-flex align-items-center flex-wrap gap-2 mb-1">
                    <h3 class="fw-bold mb-0">{{ userInfo.nickname }}</h3>
                    <span class="badge bg-primary-subtle text-primary">
                      UID: {{ userId }}
                    </span>
                    <span v-for="group in userGroups" :key="group.name" class="badge bg-success-subtle text-success">
                      {{ group.name }}
                    </span>
                  </div>
                  <p class="text-body-secondary small mb-0">
                    {{ userInfo.description || '这个人很懒，什么都没有留下！' }}
                  </p>
                  <a 
                    :href="userInfo?.json?.website?.url || '#'" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="text-decoration-none"
                  >
                    {{ userInfo?.json?.website?.url }}
                  </a>
                </div>
              </div>

              <div class="d-flex flex-wrap align-items-center gap-3 mt-3 pt-3 border-top">
                <span 
                  v-if="userLevelInfo" 
                  class="badge text-white px-2 py-1"
                  style="background: linear-gradient(135deg, #8b5cf6, #ec4899);"
                >
                  Lv.{{ userLevelInfo.current.value }} {{ userLevelInfo.current.name }}
                </span>
                <span v-if="genderText" class="d-inline-flex align-items-center text-body-secondary small">
                  <i class="bi bi-gender-ambiguous me-1"></i>{{ genderText }}
                </span>
                <span v-if="userInfo.title" class="d-inline-flex align-items-center text-body-secondary small">
                  <i class="bi bi-award me-1"></i>{{ userInfo.title }}
                </span>
                <span v-if="userInfo.create_time" class="d-inline-flex align-items-center text-body-secondary small">
                  <i class="bi bi-calendar me-1"></i>注册于 {{ formatRegisterTime(userInfo.create_time) }}
                </span>
              </div>

              <div v-if="userLevelInfo" class="level-progress-section mt-3">
                <div class="level-progress-header">
                  <span class="level-current">{{ userLevelInfo.current.name }}</span>
                  <span class="level-exp">{{ userStats.totalExp }} / {{ userLevelInfo.next?.exp || '∞' }} 经验</span>
                  <span v-if="userLevelInfo.next" class="level-next">→ {{ userLevelInfo.next.name }}</span>
                </div>
                <div class="level-progress-bar">
                  <div 
                    class="level-progress-fill" 
                    :style="{ width: getLevelProgress() + '%' }"
                  ></div>
                </div>
                <div v-if="userLevelInfo.current.description" class="level-description">
                  {{ userLevelInfo.current.description }}
                </div>
              </div>

              <div class="row text-center g-0 mt-4 mb-3">
                <div class="col">
                  <div class="fw-bold fs-4 text-body">{{ userStats.articleCount }}</div>
                  <div class="text-body-secondary small">文章</div>
                </div>
                <div class="col border-start">
                  <div class="fw-bold fs-4 text-body">{{ userStats.followerCount }}</div>
                  <div class="text-body-secondary small">粉丝</div>
                </div>
                <div class="col border-start">
                  <div class="fw-bold fs-4 text-body">{{ userStats.followingCount }}</div>
                  <div class="text-body-secondary small">关注</div>
                </div>
                <div class="col border-start">
                  <div class="fw-bold fs-4 text-body">{{ userStats.likeCount }}</div>
                  <div class="text-body-secondary small">点赞</div>
                </div>
              </div>

              <!-- 关注按钮 -->
              <div class="d-flex justify-content-center gap-2">
                <button 
                  v-if="!isOwnProfile"
                  @click="handleFollow"
                  class="btn"
                  :class="{ 'btn-primary': !isFollowing, 'btn-outline-secondary': isFollowing }"
                >
                  <i :class="isFollowing ? 'bi bi-person-dash' : 'bi bi-person-plus'" class="me-1"></i>
                  {{ isFollowing ? '已关注' : '关注' }}
                </button>
                <button 
                  v-if="!isOwnProfile"
                  @click="handleLikeUser"
                  class="btn"
                  :class="{ 'btn-danger': isUserLiked, 'btn-outline-danger': !isUserLiked }"
                >
                  <i :class="isUserLiked ? 'bi bi-hand-thumbs-up-fill' : 'bi bi-hand-thumbs-up'" class="me-1"></i>
                  <span>{{ userStats.likeCount }}</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="row g-3">
        <div class="col-12">
          <div class="card shadow-sm">
            <ul class="nav nav-pills card-header border-bottom px-3 py-2 gap-2">
              <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'articles' }"
                  @click="switchTab('articles')"
                >
                  <i class="bi bi-file-text"></i>
                  <span>文章</span>
                  <span class="badge bg-secondary">{{ userStats.articleCount }}</span>
                </button>
              </li>
              <li class="nav-item" v-if="isOwnProfile">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'pending' }"
                  @click="switchTab('pending')"
                >
                  <i class="bi bi-clock"></i>
                  <span>待审核</span>
                  <span class="badge bg-warning text-dark">{{ pendingArticleCount }}</span>
                </button>
              </li>
              <!-- <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'collections' }"
                  @click="switchTab('collections')"
                >
                  <i class="bi bi-bookmark"></i>
                  <span>收藏</span>
                  <span class="badge bg-secondary">{{ userStats.collectCount }}</span>
                </button>
              </li>
              <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'likes' }"
                  @click="switchTab('likes')"
                >
                  <i class="bi bi-heart"></i>
                  <span>点赞</span>
                  <span class="badge bg-secondary">{{ likeArticles.length }}</span>
                </button>
              </li> -->
              <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'followers' }"
                  @click="switchTab('followers')"
                >
                  <i class="bi bi-people"></i>
                  <span>粉丝</span>
                  <span class="badge bg-secondary">{{ userStats.followerCount }}</span>
                </button>
              </li>
              <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'following' }"
                  @click="switchTab('following')"
                >
                  <i class="bi bi-person-plus"></i>
                  <span>关注</span>
                  <span class="badge bg-secondary">{{ userStats.followingCount }}</span>
                </button>
              </li>
              <li class="nav-item">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'likes' }"
                  @click="switchTab('likes')"
                >
                  <i class="bi bi-heart"></i>
                  <span>点赞</span>
                  <span class="badge bg-secondary">{{ userStats.likeCount }}</span>
                </button>
              </li>
              <li class="nav-item" v-if="isOwnProfile">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'exp' }"
                  @click="switchTab('exp')"
                >
                  <i class="bi bi-graph-up"></i>
                  <span>经验明细</span>
                </button>
              </li>
              <li class="nav-item" v-if="isOwnProfile">
                <button 
                  class="nav-link d-flex align-items-center gap-2" 
                  :class="{ 'active': activeTab === 'attachments' }"
                  @click="switchTab('attachments')"
                >
                  <i class="bi bi-paperclip"></i>
                  <span>附件</span>
                  <span class="badge bg-secondary">{{ attachmentCount }}</span>
                </button>
              </li>
            </ul>

            <div class="card-body p-3">
              <div v-if="activeTab === 'articles'">
                <div v-if="articles.length === 0" class="text-center py-5">
                  <i class="bi bi-file-earmark-text text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无文章</p>
                </div>
                <div v-else class="row g-3">
                  <div 
                    v-for="article in articles" 
                    :key="article.id" 
                    class="col-12 col-sm-6 col-lg-4"
                  >
                    <div 
                      class="card h-100 shadow-sm overflow-hidden article-card"
                    >
                      <div class="article-cover-wrapper" @click="goToArticle(article.id)">
                        <img 
                          :src="article.covers || defaultCover" 
                          :alt="article.title"
                          class="article-cover-img"
                          loading="lazy"
                        >
                      </div>
                      <div class="card-body">
                        <div class="d-flex justify-content-between align-items-start mb-2">
                          <h6 class="card-title fw-bold text-truncate flex-grow-1" @click="goToArticle(article.id)">{{ article.title }}</h6>
                          <router-link 
                            v-if="isOwnProfile" 
                            :to="`/article-write/${article.id}`" 
                            class="btn btn-sm btn-outline-primary flex-shrink-0 ms-2"
                            @click.stop
                          >
                            <i class="bi bi-pencil"></i>
                          </router-link>
                        </div>
                        <p class="card-text text-body-secondary small line-clamp-2 mb-2" @click="goToArticle(article.id)">
                          {{ article.abstract || '暂无摘要' }}
                        </p>
                        <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                          <span>{{ article?.result?.group?.[0]?.name || '未分类' }}</span>
                          <span>{{ formatters.formatDate(article.publish_time) }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <div v-if="articleTotalPages > 1" class="d-flex justify-content-center pt-4">
                  <nav>
                    <ul class="pagination mb-0">
                      <li class="page-item" :class="{ disabled: currentArticlePage <= 1 }">
                        <button class="page-link" @click.prevent="changeArticlePage(currentArticlePage - 1)">
                          <i class="bi bi-chevron-left"></i>
                        </button>
                      </li>
                      <li 
                        v-for="page in visibleArticlePages" 
                        :key="page" 
                        class="page-item"
                        :class="{ active: page === currentArticlePage, disabled: page === '...' }"
                      >
                        <button class="page-link" @click.prevent="page !== '...' && changeArticlePage(page)">
                          {{ page }}
                        </button>
                      </li>
                      <li class="page-item" :class="{ disabled: currentArticlePage >= articleTotalPages }">
                        <button class="page-link" @click.prevent="changeArticlePage(currentArticlePage + 1)">
                          <i class="bi bi-chevron-right"></i>
                        </button>
                      </li>
                    </ul>
                  </nav>
                </div>
              </div>

              <div v-else-if="activeTab === 'pending'">
                <div v-if="pendingArticles.length === 0" class="text-center py-5">
                  <i class="bi bi-clock text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无待审核文章</p>
                </div>
                <div v-else class="row g-3">
                  <div 
                    v-for="article in pendingArticles" 
                    :key="article.id" 
                    class="col-12 col-sm-6 col-lg-4"
                  >
                    <div 
                      class="card h-100 border-warning border-2 shadow-sm overflow-hidden article-card"
                    >
                      <div class="article-cover-wrapper" @click="goToArticle(article.id)">
                        <img 
                          :src="article.covers || defaultCover" 
                          :alt="article.title"
                          class="article-cover-img"
                          loading="lazy"
                        >
                      </div>
                      <div class="card-body">
                        <div class="d-flex justify-content-between align-items-start mb-2">
                          <h6 class="card-title fw-bold text-truncate flex-grow-1" @click="goToArticle(article.id)">{{ article.title }}</h6>
                          <div class="flex-shrink-0 d-flex align-items-center gap-1">
                            <router-link 
                              :to="`/article-write/${article.id}`" 
                              class="btn btn-sm btn-outline-primary"
                              @click.stop
                            >
                              <i class="bi bi-pencil"></i>
                            </router-link>
                            <span class="badge bg-warning text-dark text-xs">待审核</span>
                          </div>
                        </div>
                        <p class="card-text text-body-secondary small line-clamp-2 mb-2" @click="goToArticle(article.id)">
                          {{ article.abstract || '暂无摘要' }}
                        </p>
                        <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                          <span>{{ article?.result?.group?.[0]?.name || '未分类' }}</span>
                          <span>{{ formatters.formatDate(article.publish_time) }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <div v-if="pendingTotalPages > 1" class="d-flex justify-content-center pt-4">
                  <nav>
                    <ul class="pagination mb-0">
                      <li class="page-item" :class="{ disabled: currentPendingPage <= 1 }">
                        <button class="page-link" @click.prevent="changePendingPage(currentPendingPage - 1)">
                          <i class="bi bi-chevron-left"></i>
                        </button>
                      </li>
                      <li 
                        v-for="page in visiblePendingPages" 
                        :key="page" 
                        class="page-item"
                        :class="{ active: page === currentPendingPage, disabled: page === '...' }"
                      >
                        <button class="page-link" @click.prevent="page !== '...' && changePendingPage(page)">
                          {{ page }}
                        </button>
                      </li>
                      <li class="page-item" :class="{ disabled: currentPendingPage >= pendingTotalPages }">
                        <button class="page-link" @click.prevent="changePendingPage(currentPendingPage + 1)">
                          <i class="bi bi-chevron-right"></i>
                        </button>
                      </li>
                    </ul>
                  </nav>
                </div>
              </div>

              <div v-else-if="activeTab === 'collections'">
                <div v-if="collectionLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="collectionArticles.length === 0" class="text-center py-5">
                  <i class="bi bi-bookmark-x text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无收藏</p>
                </div>
                <div v-else>
                  <div class="row g-3">
                    <div 
                      v-for="article in collectionArticles" 
                      :key="article.id" 
                      class="col-12 col-sm-6 col-lg-4"
                    >
                      <div 
                        class="card h-100 shadow-sm overflow-hidden article-card"
                        @click="goToArticle(article.id)"
                      >
                        <div class="article-cover-wrapper">
                          <img 
                            :src="article.covers || defaultCover" 
                            :alt="article.title"
                            class="article-cover-img"
                            loading="lazy"
                          >
                        </div>
                        <div class="card-body">
                          <h6 class="card-title fw-bold text-truncate mb-2">{{ article.title }}</h6>
                          <p class="card-text text-body-secondary small line-clamp-2 mb-2">
                            {{ article.abstract || '暂无摘要' }}
                          </p>
                          <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                            <span>{{ article?.result?.group?.[0]?.name || '未分类' }}</span>
                            <span>{{ formatters.formatDate(article.publish_time) }}</span>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-if="collectionTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentCollectionPage <= 1 }">
                          <button class="page-link" @click.prevent="changeCollectionPage(currentCollectionPage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleCollectionPages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentCollectionPage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeCollectionPage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentCollectionPage >= collectionTotalPages }">
                          <button class="page-link" @click.prevent="changeCollectionPage(currentCollectionPage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>

              <div v-else-if="activeTab === 'followers'">
                <div v-if="followersLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="followers.length === 0" class="text-center py-5">
                  <i class="bi bi-people text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无粉丝</p>
                </div>
                <div v-else>
                  <div class="row g-3">
                    <div 
                      v-for="follower in followers" 
                      :key="follower.id" 
                      class="col-12 col-sm-6 col-lg-4"
                    >
                      <div 
                        class="card h-100 shadow-sm overflow-hidden user-card"
                        @click="goToAuthor(follower.id)"
                      >
                        <div class="card-body d-flex align-items-center gap-3">
                          <img 
                            :src="follower.avatar || defaultAvatar" 
                            :alt="follower.nickname"
                            class="rounded-circle"
                            width="60"
                            height="60"
                            style="object-fit: cover;"
                            @error="handleAvatarError"
                          >
                          <div class="flex-grow-1">
                            <h6 class="card-title fw-bold mb-1">{{ follower.nickname }}</h6>
                            <p class="card-text text-body-secondary small">
                              UID: {{ follower.id }}
                            </p>
                          </div>
                          <button 
                            v-if="!isOwnProfile"
                            @click.stop="handleFollowUser(follower.id)"
                            class="btn btn-sm"
                            :class="{ 'btn-outline-secondary': isFollowingUser(follower.id), 'btn-primary': !isFollowingUser(follower.id) }"
                          >
                            {{ isFollowingUser(follower.id) ? '已关注' : '关注' }}
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-if="followerTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentFollowerPage <= 1 }">
                          <button class="page-link" @click.prevent="changeFollowerPage(currentFollowerPage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleFollowerPages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentFollowerPage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeFollowerPage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentFollowerPage >= followerTotalPages }">
                          <button class="page-link" @click.prevent="changeFollowerPage(currentFollowerPage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>

              <div v-else-if="activeTab === 'following'">
                <div v-if="followingLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="following.length === 0" class="text-center py-5">
                  <i class="bi bi-person-plus text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无关注</p>
                </div>
                <div v-else>
                  <div class="row g-3">
                    <div 
                      v-for="follow in following" 
                      :key="follow.id" 
                      class="col-12 col-sm-6 col-lg-4"
                    >
                      <div 
                        class="card h-100 shadow-sm overflow-hidden user-card"
                        @click="goToAuthor(follow.id)"
                      >
                        <div class="card-body d-flex align-items-center gap-3">
                          <img 
                            :src="follow.avatar || defaultAvatar" 
                            :alt="follow.nickname"
                            class="rounded-circle"
                            width="60"
                            height="60"
                            style="object-fit: cover;"
                            @error="handleAvatarError"
                          >
                          <div class="flex-grow-1">
                            <h6 class="card-title fw-bold mb-1">{{ follow.nickname }}</h6>
                            <p class="card-text text-body-secondary small">
                              UID: {{ follow.id }}
                            </p>
                          </div>
                          <button 
                            v-if="!isOwnProfile"
                            @click.stop="handleFollowUser(follow.id)"
                            class="btn btn-sm"
                            :class="{ 'btn-outline-secondary': isFollowingUser(follow.id), 'btn-primary': !isFollowingUser(follow.id) }"
                          >
                            {{ isFollowingUser(follow.id) ? '已关注' : '关注' }}
                          </button>
                          <button 
                            v-if="isOwnProfile"
                            @click.stop="handleUnfollowUser(follow.id)"
                            class="btn btn-sm btn-outline-danger"
                          >
                            取消关注
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-if="followingTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentFollowingPage <= 1 }">
                          <button class="page-link" @click.prevent="changeFollowingPage(currentFollowingPage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleFollowingPages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentFollowingPage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeFollowingPage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentFollowingPage >= followingTotalPages }">
                          <button class="page-link" @click.prevent="changeFollowingPage(currentFollowingPage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>

              <div v-else-if="activeTab === 'likes'">
                <div v-if="likeLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="likeArticles.length === 0" class="text-center py-5">
                  <i class="bi bi-heart text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无点赞</p>
                </div>
                <div v-else>
                  <div class="row g-3">
                    <div 
                      v-for="item in likeArticles" 
                      :key="item.id" 
                      class="col-12 col-sm-6 col-lg-4"
                    >
                      <div 
                        class="card h-100 shadow-sm overflow-hidden"
                        :class="{ 'article-card': item.target_type === 'article', 'user-card': item.target_type === 'user' }"
                        @click="handleLikeItemClick(item)"
                      >
                        <template v-if="item.target_type === 'article' && item.targetData">
                          <div class="article-cover-wrapper">
                            <img 
                              :src="item.targetData.covers || defaultCover" 
                              :alt="item.targetData.title"
                              class="article-cover-img"
                              loading="lazy"
                            >
                          </div>
                          <div class="card-body">
                            <h6 class="card-title fw-bold text-truncate mb-2">{{ item.targetData.title }}</h6>
                            <p class="card-text text-body-secondary small line-clamp-2 mb-2">
                              {{ item.targetData.abstract || '暂无摘要' }}
                            </p>
                            <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                              <span>{{ item.targetData?.result?.group?.[0]?.name || '未分类' }}</span>
                              <span>{{ formatters.formatDate(item.targetData.publish_time) }}</span>
                            </div>
                          </div>
                        </template>
                        <template v-else-if="item.target_type === 'user' && item.targetData">
                          <div class="card-body d-flex align-items-center gap-3">
                            <img 
                              :src="item.targetData.avatar || defaultAvatar" 
                              :alt="item.targetData.nickname"
                              class="rounded-circle"
                              width="60"
                              height="60"
                              style="object-fit: cover;"
                              @error="handleAvatarError"
                            >
                            <div class="flex-grow-1">
                              <h6 class="card-title fw-bold mb-1">{{ item.targetData.nickname }}</h6>
                              <p class="card-text text-body-secondary small">
                                {{ item.targetData.description || '暂无简介' }}
                              </p>
                            </div>
                            <span class="badge bg-danger-subtle text-danger text-xs">用户</span>
                          </div>
                        </template>
                        <template v-else-if="item.target_type === 'moment' && item.targetData">
                          <div class="card-body">
                            <p class="card-text text-body-secondary small line-clamp-3 mb-2">
                              {{ item.targetData.content || '暂无内容' }}
                            </p>
                            <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                              <span class="badge bg-info-subtle text-info text-xs">动态</span>
                              <span>{{ formatters.formatDate(item.targetData.create_time) }}</span>
                            </div>
                          </div>
                        </template>
                      </div>
                    </div>
                  </div>
                  <div v-if="likeTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentLikePage <= 1 }">
                          <button class="page-link" @click.prevent="changeLikePage(currentLikePage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleLikePages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentLikePage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeLikePage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentLikePage >= likeTotalPages }">
                          <button class="page-link" @click.prevent="changeLikePage(currentLikePage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>

              <div v-else-if="activeTab === 'exp'">
                <div v-if="expLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="expRecords.length === 0" class="text-center py-5">
                  <i class="bi bi-graph-up text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无经验记录</p>
                </div>
                <div v-else>
                  <div class="exp-list">
                    <div 
                      v-for="record in expRecords" 
                      :key="record.id"
                      class="exp-item"
                    >
                      <div class="exp-icon" :class="getExpTypeClass(record.type)">
                        <i class="bi" :class="getExpIcon(record.type)"></i>
                      </div>
                      <div class="exp-info">
                        <div class="exp-title">{{ getExpTitle(record) }}</div>
                        <div class="exp-time">{{ formatters.formatDate(record.create_time) }}</div>
                      </div>
                      <div class="exp-value" :class="{ positive: record.value > 0, negative: record.value < 0 }">
                        {{ record.value > 0 ? '+' : '' }}{{ record.value }}
                      </div>
                    </div>
                  </div>
                  <div v-if="expTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentExpPage <= 1 }">
                          <button class="page-link" @click.prevent="changeExpPage(currentExpPage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleExpPages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentExpPage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeExpPage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentExpPage >= expTotalPages }">
                          <button class="page-link" @click.prevent="changeExpPage(currentExpPage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>

              <div v-else-if="activeTab === 'attachments'">
                <div v-if="attachmentLoading" class="text-center py-5">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">加载中...</span>
                  </div>
                  <p class="text-body-secondary mt-3">加载中...</p>
                </div>
                <div v-else-if="attachments.length === 0" class="text-center py-5">
                  <i class="bi bi-paperclip text-body-secondary" style="font-size: 3rem;"></i>
                  <p class="text-body-secondary mt-2">暂无附件</p>
                </div>
                <div v-else>
                  <div class="row g-3">
                    <div 
                      v-for="attachment in attachments" 
                      :key="attachment.id" 
                      class="col-12 col-sm-6 col-lg-4"
                    >
                      <div 
                        class="card h-100 shadow-sm overflow-hidden attachment-card"
                      >
                        <div class="attachment-preview-wrapper" @click="openAttachment(attachment)">
                          <img 
                            v-if="isImage(attachment)"
                            :src="getCleanUrl(attachment.full_url)" 
                            :alt="attachment.original_name"
                            class="attachment-preview-img"
                            loading="lazy"
                          >
                          <div v-else class="attachment-icon-wrapper">
                            <i class="bi" :class="getAttachmentIcon(attachment)"></i>
                            <span class="attachment-icon-text">{{ attachment.original_name }}</span>
                          </div>
                        </div>
                        <div class="card-body">
                          <div class="d-flex justify-content-between align-items-start mb-2">
                            <h6 class="card-title fw-bold text-truncate flex-grow-1" @click="openAttachment(attachment)">{{ attachment.original_name }}</h6>
                            <button 
                              class="btn btn-sm btn-outline-danger flex-shrink-0 ms-2"
                              @click.stop="copyAttachmentUrl(attachment)"
                            >
                              <i class="bi bi-copy"></i>
                            </button>
                          </div>
                          <div class="d-flex justify-content-between align-items-center text-body-secondary small">
                            <span>{{ formatFileSize(attachment.file_size) }}</span>
                            <span>{{ formatters.formatDate(attachment.create_time) }}</span>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-if="attachmentTotalPages > 1" class="d-flex justify-content-center pt-4">
                    <nav>
                      <ul class="pagination mb-0">
                        <li class="page-item" :class="{ disabled: currentAttachmentPage <= 1 }">
                          <button class="page-link" @click.prevent="changeAttachmentPage(currentAttachmentPage - 1)">
                            <i class="bi bi-chevron-left"></i>
                          </button>
                        </li>
                        <li 
                          v-for="page in visibleAttachmentPages" 
                          :key="page" 
                          class="page-item"
                          :class="{ active: page === currentAttachmentPage, disabled: page === '...' }"
                        >
                          <button class="page-link" @click.prevent="page !== '...' && changeAttachmentPage(page)">
                            {{ page }}
                          </button>
                        </li>
                        <li class="page-item" :class="{ disabled: currentAttachmentPage >= attachmentTotalPages }">
                          <button class="page-link" @click.prevent="changeAttachmentPage(currentAttachmentPage + 1)">
                            <i class="bi bi-chevron-right"></i>
                          </button>
                        </li>
                      </ul>
                    </nav>
                  </div>
                </div>
              </div>


            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { request } from '@/utils/network'
import { cache } from '@/utils/network'
import utils from '@/utils/utils'
import defaultAvatar from '@/assets/img/avatar.png'
import defaultCover from '@/assets/img/fm.avif'
import { useCommStore } from '@/store/comm'
import { formatters, usePageTitle, toast } from '@/utils/app'

const route = useRoute()
const router = useRouter()
const store = useCommStore()

const { setDynamicTitle, setLoadingTitle, setErrorTitle } = usePageTitle({
  staticTitle: '用户主页',
  defaultTitle: '用户主页'
})

const loading = ref(false)
const error = ref('')
const userInfo = ref(null)
const activeTab = ref('articles')

const articles = ref([])
const articleCount = ref(0)
const currentArticlePage = ref(1)
const articleTotalPages = ref(1)

const pendingArticles = ref([])
const pendingArticleCount = ref(0)
const currentPendingPage = ref(1)
const pendingTotalPages = ref(1)

const collectionArticles = ref([])
const collectionLoading = ref(false)
const currentCollectionPage = ref(1)
const collectionTotalPages = ref(1)
const collectionTotalCount = ref(0)

const likeArticles = ref([])
const likeLoading = ref(false)
const currentLikePage = ref(1)
const likeTotalPages = ref(1)
const likeTotalCount = ref(0)

const followers = ref([])
const followersLoading = ref(false)
const currentFollowerPage = ref(1)
const followerTotalPages = ref(1)
const followerTotalCount = ref(0)

const following = ref([])
const followingLoading = ref(false)
const currentFollowingPage = ref(1)
const followingTotalPages = ref(1)
const followingTotalCount = ref(0)

const expRecords = ref([])
const expLoading = ref(false)
const currentExpPage = ref(1)
const expTotalPages = ref(1)
const expTotalCount = ref(0)

const attachments = ref([])
const attachmentLoading = ref(false)
const currentAttachmentPage = ref(1)
const attachmentTotalPages = ref(1)
const attachmentCount = ref(0)

const userStats = ref({
  articleCount: 0,
  collectCount: 0,
  likeCount: 0,
  totalExp: 0,
  followerCount: 0,
  followingCount: 0
})

const isFollowing = ref(false)
const isUserLiked = ref(false)

const userId = computed(() => {
  return route.params.id || 1
})

const isOwnProfile = computed(() => {
  const loggedInUserId = store.login.user?.id
  return loggedInUserId && String(loggedInUserId) === String(userId.value)
})

const isAdmin = computed(() => {
  if (!userInfo.value || !userInfo.value.result?.auth) return false
  return userInfo.value.result.auth.all || 
    (userInfo.value.result.auth.group?.list && 
     userInfo.value.result.auth.group.list.some(group => group.key === 'admin'))
})

const userLevelInfo = computed(() => {
  return userInfo.value?.result?.level
})

const getLevelProgress = () => {
  if (!userLevelInfo.value) return 0
  const currentExp = userLevelInfo.value.current.exp || 0
  const nextExp = userLevelInfo.value.next?.exp || 0
  const totalExp = userStats.value.totalExp || 0
  
  if (nextExp === 0) return 100 // 已满级
  
  const progress = ((totalExp - currentExp) / (nextExp - currentExp)) * 100
  return Math.min(Math.max(progress, 0), 100)
}

const userAuthInfo = computed(() => {
  return userInfo.value?.result?.auth
})

const userGroups = computed(() => {
  if (!userAuthInfo.value) {
    return []
  }
  if (userAuthInfo.value.group?.list && userAuthInfo.value.group.list.length > 0) {
    return userAuthInfo.value.group.list
  }
  return []
})

const genderText = computed(() => {
  const gender = userInfo.value?.gender
  const genderMap = {
    'boy': '男',
    'girl': '女',
    1: '男',
    2: '女'
  }
  return genderMap[gender] || ''
})

const formatRegisterTime = (timestamp) => {
  return utils.timeToDate(timestamp, 'Y年m月d日')
}

const fetchUserInfo = async () => {
  loading.value = true
  error.value = ''
  
  try {
    const cacheKey = `author_user_info_${userId.value}`
    const cacheExpire = 30
    
    const cachedUserInfo = cache.get(cacheKey)
    if (cachedUserInfo) {
      userInfo.value = cachedUserInfo
      if (cachedUserInfo.exp !== undefined) {
        userStats.value.totalExp = cachedUserInfo.exp
      }
      loading.value = false
      return
    }
    
    const res = await request.get('/api/users/one', {
      id: userId.value
    })
    
    if (res.code === 200 && res.data) {
      userInfo.value = res.data
      cache.set(cacheKey, res.data, cacheExpire)
      if (res.data.exp !== undefined) {
        userStats.value.totalExp = res.data.exp
      }
    } else {
      error.value = res.msg || '获取用户信息失败'
      userInfo.value = null
    }
  } catch (err) {
    error.value = '网络错误，请稍后重试'
    userInfo.value = null
  } finally {
    loading.value = false
  }
}

const fetchUserArticles = async () => {
  try {
    if (!userId.value) return
    
    const whereParam = JSON.stringify({ uid: userId.value, audit: 1 })
    
    const [articlesRes, countRes] = await Promise.all([
      request.get('/api/article/all', {
        where: whereParam,
        page: currentArticlePage.value,
        limit: 9,
        order: 'create_time desc'
      }),
      request.get('/api/article/count', {
        where: whereParam
      })
    ])
    
    if (articlesRes.code === 200) {
      if (articlesRes.data && articlesRes.data.data) {
        articles.value = articlesRes.data.data
        articleCount.value = articlesRes.data.count || 0
      } else if (articlesRes.data && Array.isArray(articlesRes.data)) {
        articles.value = articlesRes.data
        articleCount.value = articlesRes.count || 0
      } else {
        articles.value = []
        articleCount.value = 0
      }
    } else {
      articles.value = []
      articleCount.value = 0
    }
    
    if (countRes.code === 200) {
      const count = countRes.data?.count ?? countRes.count ?? countRes.data ?? 0
      articleCount.value = count
      articleTotalPages.value = Math.ceil(count / 9) || 1
    }
  } catch (err) {
    articles.value = []
    articleCount.value = 0
  }
}

const fetchPendingArticles = async () => {
  try {
    if (!userId.value) return
    
    const whereParam = JSON.stringify({ uid: userId.value, audit: 0 })
    
    const [articlesRes, countRes] = await Promise.all([
      request.get('/api/article/all', {
        where: whereParam,
        page: currentPendingPage.value,
        limit: 9,
        order: 'create_time desc'
      }),
      request.get('/api/article/count', {
        where: whereParam
      })
    ])
    
    if (articlesRes.code === 200) {
      if (articlesRes.data && articlesRes.data.data) {
        pendingArticles.value = articlesRes.data.data
        pendingArticleCount.value = articlesRes.data.count || 0
      } else if (articlesRes.data && Array.isArray(articlesRes.data)) {
        pendingArticles.value = articlesRes.data
        pendingArticleCount.value = articlesRes.count || 0
      } else {
        pendingArticles.value = []
        pendingArticleCount.value = 0
      }
    } else {
      pendingArticles.value = []
      pendingArticleCount.value = 0
    }
    
    if (countRes.code === 200) {
      const count = countRes.data?.count ?? countRes.count ?? countRes.data ?? 0
      pendingArticleCount.value = count
      pendingTotalPages.value = Math.ceil(count / 9) || 1
    }
  } catch (err) {
    pendingArticles.value = []
    pendingArticleCount.value = 0
  }
}

const fetchUserCollections = async () => {
  try {
    if (!userId.value) return
    
    collectionLoading.value = true
    
    const whereParam = JSON.stringify({ uid: userId.value, type: 'collect', bind_type: 'article', state: 1 })
    const res = await request.get('/api/exp/all', {
      where: whereParam,
      field: 'bind_id,create_time',
      page: currentCollectionPage.value,
      limit: 10,
      order: 'create_time desc'
    })
    
    if (res.code === 200 && res.data) {
      const expList = Array.isArray(res.data) ? res.data : res.data.data || []
      collectionTotalCount.value = res.data.count || res.count || expList.length || 0
      collectionTotalPages.value = Math.ceil(collectionTotalCount.value / 10) || 1
      
      const articleIds = expList.map(item => item.bind_id).filter(id => id)
      
      if (articleIds.length > 0) {
        const articleWhere = JSON.stringify({ id: { '$in': articleIds } })
        const articleRes = await request.get('/api/article/all', {
          where: articleWhere,
          limit: 10
        })
        
        if (articleRes.code === 200) {
          collectionArticles.value = articleRes.data?.data || articleRes.data || []
        } else {
          collectionArticles.value = []
        }
      } else {
        collectionArticles.value = []
      }
    } else {
      collectionArticles.value = []
      collectionTotalCount.value = 0
      collectionTotalPages.value = 1
    }
  } catch (err) {
    collectionArticles.value = []
    collectionTotalCount.value = 0
    collectionTotalPages.value = 1
  } finally {
    collectionLoading.value = false
  }
}

const fetchUserLikes = async () => {
  try {
    if (!userId.value) return
    
    likeLoading.value = true
    
    const res = await request.get('/api/user-likes/likes', {
      uid: userId.value,
      page: currentLikePage.value,
      size: 10
    })
    
    if (res.code === 200 && res.data) {
      const likeList = res.data.list || []
      likeTotalCount.value = likeList.length || 0
      likeTotalPages.value = Math.ceil(likeTotalCount.value / 10) || 1
      
      const articleIds = likeList
        .filter(item => item.target_type === 'article')
        .map(item => item.target_id)
        .filter(id => id)
      
      const momentIds = likeList
        .filter(item => item.target_type === 'moment')
        .map(item => item.target_id)
        .filter(id => id)
      
      const userIds = likeList
        .filter(item => item.target_type === 'user')
        .map(item => item.target_id)
        .filter(id => id)
      
      const [articleRes, momentRes, userRes] = await Promise.all([
        articleIds.length > 0 
          ? request.get('/api/article/all', {
              where: JSON.stringify({ id: { '$in': articleIds } }),
              limit: 10
            })
          : { code: 200, data: [] },
        momentIds.length > 0
          ? request.get('/api/moment/all', {
              where: JSON.stringify({ id: { '$in': momentIds } }),
              limit: 10
            })
          : { code: 200, data: [] },
        userIds.length > 0
          ? request.get('/api/users/all', {
              where: JSON.stringify({ id: { '$in': userIds } }),
              limit: 10
            })
          : { code: 200, data: [] }
      ])
      
      const articlesMap = {}
      const momentsMap = {}
      const usersMap = {}
      
      if (articleRes.code === 200) {
        const articles = articleRes.data?.data || articleRes.data || []
        articles.forEach(item => {
          articlesMap[item.id] = item
        })
      }
      
      if (momentRes.code === 200) {
        const moments = momentRes.data?.data || momentRes.data || []
        moments.forEach(item => {
          momentsMap[item.id] = item
        })
      }
      
      if (userRes.code === 200) {
        const users = userRes.data?.data || userRes.data || []
        users.forEach(item => {
          usersMap[item.id] = item
        })
      }
      
      likeArticles.value = likeList.map(item => {
        let targetData = null
        if (item.target_type === 'article' && articlesMap[item.target_id]) {
          targetData = articlesMap[item.target_id]
        } else if (item.target_type === 'moment' && momentsMap[item.target_id]) {
          targetData = momentsMap[item.target_id]
        } else if (item.target_type === 'user' && usersMap[item.target_id]) {
          targetData = usersMap[item.target_id]
        }
        
        return {
          ...item,
          targetData
        }
      }).filter(item => item.targetData)
    } else {
      likeArticles.value = []
      likeTotalCount.value = 0
      likeTotalPages.value = 1
    }
  } catch (err) {
    likeArticles.value = []
    likeTotalCount.value = 0
    likeTotalPages.value = 1
  } finally {
    likeLoading.value = false
  }
}

const fetchFollowers = async () => {
  try {
    if (!userId.value) return
    
    followersLoading.value = true
    
    const res = await request.get('/api/user-follows/followers', {
      uid: userId.value,
      page: currentFollowerPage.value,
      size: 10
    })
    
    if (res.code === 200 && res.data) {
      followers.value = res.data.data || []
      followerTotalCount.value = res.data.count || 0
      followerTotalPages.value = Math.ceil(followerTotalCount.value / 10) || 1
    } else {
      followers.value = []
      followerTotalCount.value = 0
      followerTotalPages.value = 1
    }
  } catch (err) {
    followers.value = []
    followerTotalCount.value = 0
    followerTotalPages.value = 1
  } finally {
    followersLoading.value = false
  }
}

const fetchFollowing = async () => {
  try {
    if (!userId.value) return
    
    followingLoading.value = true
    
    const res = await request.get('/api/user-follows/following', {
      uid: userId.value,
      page: currentFollowingPage.value,
      size: 10
    })
    
    if (res.code === 200 && res.data) {
      following.value = res.data.data || []
      followingTotalCount.value = res.data.count || 0
      followingTotalPages.value = Math.ceil(followingTotalCount.value / 10) || 1
    } else {
      following.value = []
      followingTotalCount.value = 0
      followingTotalPages.value = 1
    }
  } catch (err) {
    following.value = []
    followingTotalCount.value = 0
    followingTotalPages.value = 1
  } finally {
    followingLoading.value = false
  }
}

const visibleArticlePages = computed(() => {
  const total = articleTotalPages.value
  const current = currentArticlePage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visiblePendingPages = computed(() => {
  const total = pendingTotalPages.value
  const current = currentPendingPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleExpPages = computed(() => {
  const total = expTotalPages.value
  const current = currentExpPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleAttachmentPages = computed(() => {
  const total = attachmentTotalPages.value
  const current = currentAttachmentPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleFollowerPages = computed(() => {
  const total = followerTotalPages.value
  const current = currentFollowerPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleFollowingPages = computed(() => {
  const total = followingTotalPages.value
  const current = currentFollowingPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleLikePages = computed(() => {
  const total = likeTotalPages.value
  const current = currentLikePage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const visibleCollectionPages = computed(() => {
  const total = collectionTotalPages.value
  const current = currentCollectionPage.value
  const pages = []
  
  if (total <= 7) {
    for (let i = 1; i <= total; i++) {
      pages.push(i)
    }
  } else {
    if (current <= 4) {
      for (let i = 1; i <= 5; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    } else if (current >= total - 3) {
      pages.push(1)
      pages.push('...')
      for (let i = total - 4; i <= total; i++) pages.push(i)
    } else {
      pages.push(1)
      pages.push('...')
      for (let i = current - 1; i <= current + 1; i++) pages.push(i)
      pages.push('...')
      pages.push(total)
    }
  }
  
  return pages
})

const getExpIcon = (type) => {
  const iconMap = {
    'check-in': 'bi-calendar-check',
    'like': 'bi-heart',
    'collect': 'bi-bookmark',
    'share': 'bi-share',
    'comment': 'bi-chat-dots',
    'visit': 'bi-eye',
  }
  return iconMap[type] || 'bi-star'
}

const getExpTypeClass = (type) => {
  const classMap = {
    'check-in': 'exp-checkin',
    'like': 'exp-like',
    'collect': 'exp-collect',
    'share': 'exp-share',
    'comment': 'exp-comment',
    'visit': 'exp-visit',
  }
  return classMap[type] || 'exp-default'
}

const getExpTitle = (record) => {
  if (record.description) {
    return record.description
  }
  const titleMap = {
    'check-in': '签到奖励',
    'like': '点赞奖励',
    'collect': '收藏奖励',
    'share': '分享奖励',
    'comment': '评论奖励',
    'visit': '访问奖励',
  }
  return titleMap[record.type] || '经验变动'
}

const switchTab = (tab) => {
  if ((tab === 'pending' || tab === 'exp' || tab === 'attachments') && !isOwnProfile.value) {
    return
  }
  activeTab.value = tab
  if (tab === 'articles') {
    fetchUserArticles()
  } else if (tab === 'pending') {
    fetchPendingArticles()
  } else if (tab === 'collections') {
    fetchUserCollections()
  } else if (tab === 'likes') {
    fetchUserLikes()
  } else if (tab === 'followers') {
    fetchFollowers()
  } else if (tab === 'following') {
    fetchFollowing()
  } else if (tab === 'exp') {
    fetchExpRecords()
  } else if (tab === 'attachments') {
    fetchAttachments()
  }
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const fetchExpRecords = async () => {
  try {
    if (!userId.value) return
    
    expLoading.value = true
    const whereParam = JSON.stringify({ uid: userId.value })
    const res = await request.get('/api/exp/all', {
      where: whereParam,
      page: currentExpPage.value,
      limit: 20,
      order: 'create_time desc'
    })
    
    if (res.code === 200 && res.data) {
      if (res.data.data && Array.isArray(res.data.data)) {
        expRecords.value = res.data.data
        expTotalCount.value = res.data.count || 0
      } else if (Array.isArray(res.data)) {
        expRecords.value = res.data
        expTotalCount.value = res.count || res.data.length || 0
      } else {
        expRecords.value = []
        expTotalCount.value = 0
      }
      expTotalPages.value = Math.ceil(expTotalCount.value / 20) || 1
    } else {
      expRecords.value = []
      expTotalCount.value = 0
      expTotalPages.value = 1
    }
  } catch (err) {
    expRecords.value = []
    expTotalCount.value = 0
    expTotalPages.value = 1
  } finally {
    expLoading.value = false
  }
}

const fetchAttachments = async () => {
  try {
    if (!userId.value) return
    
    attachmentLoading.value = true
    const res = await request.get('/api/attachment/list', {
      page: currentAttachmentPage.value,
      limit: 12,
      order: 'create_time desc'
    })
    
    if (res.code === 200 && res.data) {
      if (res.data.data && Array.isArray(res.data.data)) {
        attachments.value = res.data.data
        attachmentCount.value = res.data.count || 0
      } else if (Array.isArray(res.data)) {
        attachments.value = res.data
        attachmentCount.value = res.count || res.data.length || 0
      } else {
        attachments.value = []
        attachmentCount.value = 0
      }
      attachmentTotalPages.value = Math.ceil(attachmentCount.value / 12) || 1
    } else {
      attachments.value = []
      attachmentCount.value = 0
      attachmentTotalPages.value = 1
    }
  } catch (err) {
    attachments.value = []
    attachmentCount.value = 0
    attachmentTotalPages.value = 1
  } finally {
    attachmentLoading.value = false
  }
}

const changeExpPage = (page) => {
  if (page < 1 || page > expTotalPages.value) return
  currentExpPage.value = page
  fetchExpRecords()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeAttachmentPage = (page) => {
  if (page < 1 || page > attachmentTotalPages.value) return
  currentAttachmentPage.value = page
  attachments.value = []
  fetchAttachments()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeCollectionPage = (page) => {
  if (page < 1 || page > collectionTotalPages.value) return
  currentCollectionPage.value = page
  collectionArticles.value = []
  fetchUserCollections()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeLikePage = (page) => {
  if (page < 1 || page > likeTotalPages.value) return
  currentLikePage.value = page
  likeArticles.value = []
  fetchUserLikes()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeFollowerPage = (page) => {
  if (page < 1 || page > followerTotalPages.value) return
  currentFollowerPage.value = page
  followers.value = []
  fetchFollowers()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeFollowingPage = (page) => {
  if (page < 1 || page > followingTotalPages.value) return
  currentFollowingPage.value = page
  following.value = []
  fetchFollowing()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changeArticlePage = (page) => {
  if (page < 1 || page > articleTotalPages.value) return
  currentArticlePage.value = page
  fetchUserArticles()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const changePendingPage = (page) => {
  if (page < 1 || page > pendingTotalPages.value) return
  currentPendingPage.value = page
  fetchPendingArticles()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const getArticleCount = async (userId) => {
  try {
    const publishedWhere = JSON.stringify({ uid: userId, audit: 1 })
    const pendingWhere = JSON.stringify({ uid: userId, audit: 0 })
    
    const [publishedRes, pendingRes] = await Promise.all([
      request.get('/api/article/count', { where: publishedWhere }),
      request.get('/api/article/count', { where: pendingWhere })
    ])
    const published = publishedRes.code === 200 ? publishedRes.data : 0
    const pending = pendingRes.code === 200 ? pendingRes.data : 0
    return { published, pending }
  } catch (error) {
    return { published: 0, pending: 0 }
  }
}

const getCollectCount = async (userId) => {
  try {
    const res = await request.get('/api/user-collects/counts', {
      target_type: 'article',
      target_ids: String(userId)
    })
    if (res.code === 200 && res.data?.counts) {
      return res.data.counts[String(userId)] || 0
    }
    return 0
  } catch (error) {
    return 0
  }
}

const getLikeCount = async (userId) => {
  try {
    const res = await request.get('/api/user-likes/counts', {
      target_type: 'user',
      target_ids: String(userId)
    })
    if (res.code === 200 && res.data?.counts) {
      return res.data.counts[String(userId)] || 0
    }
    return 0
  } catch (error) {
    return 0
  }
}

const getFollowerCount = async (userId) => {
  try {
    const res = await request.get('/api/user-follows/counts', {
      target_type: 'followers',
      target_ids: String(userId)
    })
    if (res.code === 200 && res.data?.counts) {
      return res.data.counts[String(userId)] || 0
    }
    return 0
  } catch (error) {
    return 0
  }
}

const getFollowingCount = async (userId) => {
  try {
    const res = await request.get('/api/user-follows/counts', {
      target_type: 'following',
      target_ids: String(userId)
    })
    if (res.code === 200 && res.data?.counts) {
      return res.data.counts[String(userId)] || 0
    }
    return 0
  } catch (error) {
    return 0
  }
}

const checkFollowStatus = async (userId) => {
  try {
    const res = await request.get('/api/user-follows/is-following', {
      follow_uid: userId
    })
    if (res.code === 200) {
      isFollowing.value = !!res.data?.is_following
    }
  } catch (error) {
    isFollowing.value = false
  }
}

const checkUserLikeStatus = async (userId) => {
  try {
    const res = await request.get('/api/user-likes/is-liked', {
      target_type: 'user',
      target_id: userId
    })
    if (res.code === 200) {
      isUserLiked.value = !!res.data?.is_liked
    }
  } catch (error) {
    isUserLiked.value = false
  }
}

const handleFollow = async () => {
  try {
    const currentState = isFollowing.value
    const newState = !currentState

    // 乐观更新
    isFollowing.value = newState
    userStats.value.followerCount = newState ? userStats.value.followerCount + 1 : Math.max(0, userStats.value.followerCount - 1)

    // 关注用 POST，取消关注用 PUT
    const apiPath = currentState ? '/api/user-follows/unfollow' : '/api/user-follows/follow'
    const res = await (currentState ? request.put : request.post)(apiPath, { follow_uid: userId.value })
    if (res.code === 200) {
      toast.success(newState ? '关注成功！' : '已取消关注')
    } else {
      // 接口失败，回滚状态
      isFollowing.value = currentState
      userStats.value.followerCount = currentState ? userStats.value.followerCount + 1 : Math.max(0, userStats.value.followerCount - 1)
      toast.error(res.msg || '操作失败')
    }
  } catch (error) {
    // 请求异常，回滚状态
    isFollowing.value = !isFollowing.value
    userStats.value.followerCount = isFollowing.value ? userStats.value.followerCount + 1 : Math.max(0, userStats.value.followerCount - 1)
    console.error('关注操作失败:', error)
  }
}

const handleLikeUser = async () => {
  try {
    const currentState = isUserLiked.value
    const newState = !currentState

    // 乐观更新
    isUserLiked.value = newState
    userStats.value.likeCount = newState ? userStats.value.likeCount + 1 : Math.max(0, userStats.value.likeCount - 1)

    // 点赞用 POST，取消点赞用 PUT
    const apiPath = currentState ? '/api/user-likes/unlike' : '/api/user-likes/like'
    const res = await (currentState ? request.put : request.post)(apiPath, { target_type: 'user', target_id: userId.value })
    if (res.code === 200) {
      toast.success(newState ? '点赞成功！' : '已取消点赞')
    } else {
      // 接口失败，回滚状态
      isUserLiked.value = currentState
      userStats.value.likeCount = currentState ? userStats.value.likeCount + 1 : Math.max(0, userStats.value.likeCount - 1)
      toast.error(res.msg || '操作失败')
    }
  } catch (error) {
    // 请求异常，回滚状态
    isUserLiked.value = !isUserLiked.value
    userStats.value.likeCount = isUserLiked.value ? userStats.value.likeCount + 1 : Math.max(0, userStats.value.likeCount - 1)
    console.error('点赞操作失败:', error)
  }
}

const initUserStats = async () => {
  if (!userId.value) return
  
  const cacheKey = `author_user_stats_${userId.value}`
  const cacheExpire = 10
  
  const cachedData = cache.get(cacheKey)
  if (cachedData) {
    userStats.value = cachedData
    if (userInfo.value?.exp !== undefined) {
      userStats.value.totalExp = userInfo.value.exp
    }
    if (cachedData.pendingArticleCount !== undefined) {
      pendingArticleCount.value = cachedData.pendingArticleCount
    }
    return
  }
  
  try {
    const [articleCountData, collectCount, likeCount, followerCount, followingCount] = await Promise.all([
      getArticleCount(userId.value),
      getCollectCount(userId.value),
      getLikeCount(userId.value),
      getFollowerCount(userId.value),
      getFollowingCount(userId.value)
    ])
    
    userStats.value = {
      articleCount: articleCountData.published,
      collectCount,
      likeCount,
      totalExp: userInfo.value?.exp || 0,
      pendingArticleCount: articleCountData.pending,
      followerCount,
      followingCount
    }
    pendingArticleCount.value = articleCountData.pending
    
    cache.set(cacheKey, userStats.value, cacheExpire)
  } catch (error) {
    userStats.value = {
      articleCount: 0,
      collectCount: 0,
      likeCount: 0,
      totalExp: userInfo.value?.exp || 0,
      followerCount: 0,
      followingCount: 0
    }
  }
}

const goToArticle = (articleId) => {
  const validArticleId = parseInt(articleId)
  if (!isNaN(validArticleId) && validArticleId > 0) {
    router.push(`/archives/${validArticleId}`)
  }
}

const goToAuthor = (authorId) => {
  const validAuthorId = parseInt(authorId)
  if (!isNaN(validAuthorId) && validAuthorId > 0) {
    router.push(`/author/${validAuthorId}`)
  }
}

const isFollowingUser = (targetUserId) => {
  const targetId = parseInt(targetUserId)
  return following.value.some(follow => follow.id === targetId)
}

const handleFollowUser = async (targetUserId) => {
  try {
    const res = await request.post('/api/user-follows/follow', { follow_uid: targetUserId })
    if (res.code === 200) {
      toast.success('关注成功！')
      fetchFollowing()
    } else {
      toast.error(res.msg || '关注失败')
    }
  } catch (error) {
    toast.error('关注失败')
  }
}

const handleUnfollowUser = async (targetUserId) => {
  try {
    const res = await request.put('/api/user-follows/unfollow', { follow_uid: targetUserId })
    if (res.code === 200) {
      toast.success('已取消关注')
      fetchFollowing()
    } else {
      toast.error(res.msg || '取消关注失败')
    }
  } catch (error) {
    toast.error('取消关注失败')
  }
}

const handleLikeItemClick = (item) => {
  if (item.target_type === 'article' && item.targetData) {
    goToArticle(item.targetData.id)
  } else if (item.target_type === 'user' && item.targetData) {
    goToAuthor(item.targetData.id)
  }
}

const handleAvatarError = (event) => {
  event.target.src = defaultAvatar
}

const isImage = (attachment) => {
  const imageExtensions = ['jpg', 'jpeg', 'png', 'gif', 'bmp', 'webp', 'svg', 'avif']
  const ext = attachment.original_name?.split('.').pop()?.toLowerCase() || ''
  return imageExtensions.includes(ext)
}

const getAttachmentIcon = (attachment) => {
  const ext = attachment.original_name?.split('.').pop()?.toLowerCase() || ''
  const iconMap = {
    'pdf': 'bi-file-pdf',
    'doc': 'bi-file-word',
    'docx': 'bi-file-word',
    'xls': 'bi-file-excel',
    'xlsx': 'bi-file-excel',
    'ppt': 'bi-file-powerpoint',
    'pptx': 'bi-file-powerpoint',
    'txt': 'bi-file-text',
    'zip': 'bi-file-zip',
    'rar': 'bi-file-zip',
    '7z': 'bi-file-zip',
    'mp3': 'bi-file-audio',
    'mp4': 'bi-file-video',
    'avi': 'bi-file-video',
    'mov': 'bi-file-video',
  }
  return iconMap[ext] || 'bi-file-earmark'
}

const formatFileSize = (bytes) => {
  if (!bytes) return '0 B'
  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

const getCleanUrl = (url) => {
  if (!url) return ''
  return url.trim().replace(/^`|`$/g, '')
}

const openAttachment = (attachment) => {
  window.open(attachment.full_url, '_blank')
}

const copyAttachmentUrl = async (attachment) => {
  try {
    await navigator.clipboard.writeText(attachment.full_url)
    toast.success('链接已复制')
  } catch (err) {
    toast.error('复制失败')
  }
}

onMounted(() => {
  setLoadingTitle()
  fetchUserInfo()
  fetchUserArticles()
  initUserStats()
  
  // 检查关注和点赞状态
  if (!isOwnProfile.value) {
    checkFollowStatus(userId.value)
    checkUserLikeStatus(userId.value)
  }
})

watch(
  () => userInfo.value,
  (newUserInfo) => {
    if (newUserInfo) {
      setDynamicTitle(newUserInfo.nickname)
    } else {
      setDynamicTitle('用户主页')
    }
  },
  { immediate: true }
)

watch(
  () => route.params.id,
  (newUserId) => {
    if (newUserId) {
      currentArticlePage.value = 1
      currentCollectionPage.value = 1
      currentLikePage.value = 1
      currentFollowerPage.value = 1
      currentFollowingPage.value = 1
      currentExpPage.value = 1
      currentAttachmentPage.value = 1
      expRecords.value = []
      collectionArticles.value = []
      likeArticles.value = []
      followers.value = []
      following.value = []
      attachments.value = []
      // 重置关注和点赞状态，避免展示上一页面残留值
      isFollowing.value = false
      isUserLiked.value = false
      fetchUserInfo()
      fetchUserArticles()
      initUserStats()
      // 查询当前用户的关注和点赞状态
      if (!isOwnProfile.value) {
        checkFollowStatus(userId.value)
        checkUserLikeStatus(userId.value)
      }
    }
  },
  { immediate: true }
)
</script>

<style scoped>
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.article-cover-wrapper {
  width: 100%;
  height: 180px;
  overflow: hidden;
  background-color: #f3f4f6;
}

.article-cover-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.nav-pills .nav-link {
  color: #6c757d;
  background: transparent;
  border-radius: 0.375rem;
  transition: all 0.2s ease;
}

.nav-pills .nav-link:hover {
  background-color: #f8f9fa;
}

.nav-pills .nav-link.active {
  background-color: #0d6efd;
  color: #fff;
}

.nav-pills .nav-link.active .badge {
  background-color: rgba(255, 255, 255, 0.25) !important;
}

[bs-theme=dark] .nav-pills .nav-link:hover {
  background-color: #2b2b2b;
}

[bs-theme=dark] .article-cover-wrapper {
  background-color: #1f1f1f;
}

.exp-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.exp-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 8px;
  background: var(--bs-tertiary-bg);
  transition: all 0.2s;
}

.exp-item:hover {
  background: var(--bs-secondary-bg);
}

.exp-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.exp-icon.exp-checkin {
  background: rgba(13, 110, 253, 0.15);
  color: #0d6efd;
}

.exp-icon.exp-like {
  background: rgba(220, 53, 69, 0.15);
  color: #dc3545;
}

.exp-icon.exp-collect {
  background: rgba(255, 193, 7, 0.15);
  color: #ffc107;
}

.exp-icon.exp-share {
  background: rgba(25, 135, 84, 0.15);
  color: #198754;
}

.exp-icon.exp-comment {
  background: rgba(111, 66, 193, 0.15);
  color: #6f42c1;
}

.exp-icon.exp-visit {
  background: rgba(13, 202, 240, 0.15);
  color: #0dcaf0;
}

.exp-icon.exp-default {
  background: rgba(108, 117, 125, 0.15);
  color: #6c757d;
}

.exp-info {
  flex: 1;
  min-width: 0;
}

.exp-title {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--bs-body-color);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.exp-time {
  font-size: 0.75rem;
  color: var(--bs-secondary-color);
  margin-top: 2px;
}

.exp-value {
  font-size: 1.1rem;
  font-weight: 600;
  flex-shrink: 0;
}

.exp-value.positive {
  color: #198754;
}

.exp-value.negative {
  color: #dc3545;
}

.pagination .page-link {
  min-width: 36px;
  text-align: center;
}

.level-progress-section {
  padding: 12px;
  border-radius: 8px;
  background: var(--bs-tertiary-bg);
}

.level-progress-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-size: 0.85rem;
}

.level-current {
  font-weight: 600;
  color: var(--bs-primary);
}

.level-exp {
  color: var(--bs-secondary-color);
}

.level-next {
  color: var(--bs-success);
  font-size: 0.8rem;
}

.level-progress-bar {
  height: 8px;
  border-radius: 4px;
  background: var(--bs-border-color);
  overflow: hidden;
}

.level-progress-fill {
  height: 100%;
  border-radius: 4px;
  background: linear-gradient(90deg, #8b5cf6, #ec4899);
  transition: width 0.3s ease;
}

.level-description {
  margin-top: 8px;
  font-size: 0.75rem;
  color: var(--bs-secondary-color);
  line-height: 1.4;
}

[data-bs-theme="dark"] .level-progress-section {
  background: rgba(139, 92, 246, 0.1);
}

[data-bs-theme="dark"] .level-progress-bar {
  background: rgba(255, 255, 255, 0.1);
}

.attachment-card {
  cursor: pointer;
  transition: all 0.2s ease;
}

.attachment-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.attachment-preview-wrapper {
  width: 100%;
  height: 180px;
  overflow: hidden;
  background-color: #f3f4f6;
}

.attachment-preview-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.attachment-card:hover .attachment-preview-img {
  transform: scale(1.05);
}

.attachment-icon-wrapper {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 2.5rem;
  color: #6c757d;
}

.attachment-icon-text {
  font-size: 0.75rem;
  text-align: center;
  padding: 0 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  width: 100%;
}

[data-bs-theme="dark"] .attachment-preview-wrapper {
  background-color: #1f1f1f;
}

[data-bs-theme="dark"] .attachment-icon-wrapper {
  color: #adb5bd;
}

/* 移动端响应式 */
@media (max-width: 576px) {
  /* 用户信息区域垂直排列 */
  .card-body > .d-flex:first-child {
    flex-direction: column;
    align-items: center !important;
    text-align: center;
    gap: 1rem !important;
  }
  
  /* 头像调整 */
  .card-body > .d-flex:first-child img {
    width: 100px;
    height: 100px;
  }
  
  /* 用户信息内容 */
  .card-body > .d-flex:first-child .flex-grow-1 {
    padding-bottom: 0 !important;
  }
  
  /* 昵称和标签行 */
  .card-body > .d-flex:first-child .flex-grow-1 > .d-flex:first-child {
    justify-content: center;
  }
  
  /* 简介文字 */
  .card-body > .d-flex:first-child .flex-grow-1 p {
    font-size: 0.85rem;
    line-height: 1.5;
  }
  
  /* 网址链接 */
  .card-body > .d-flex:first-child .flex-grow-1 a {
    font-size: 0.75rem;
    word-break: break-all;
    display: inline-block;
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  
  /* 等级、性别等信息行 */
  .card-body > .d-flex:nth-child(2) {
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.75rem !important;
  }
  
  /* 等级进度条 */
  .level-progress-section {
    padding: 10px;
  }
  
  .level-progress-header {
    font-size: 0.8rem;
    flex-wrap: wrap;
    gap: 0.25rem;
  }
  
  /* 统计数据 */
  .card-body .row.text-center.g-0 {
    margin-top: 0.75rem !important;
  }
  
  .card-body .row.text-center.g-0 .fw-bold {
    font-size: 1.25rem !important;
  }
  
  .card-body .row.text-center.g-0 .text-body-secondary {
    font-size: 0.7rem !important;
  }
}

.user-card {
  cursor: pointer;
  transition: all 0.2s ease;
}

.user-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  /* 中等屏幕也调整一下 */
  .card-body > .d-flex:first-child {
    gap: 1rem !important;
  }
  
  .card-body > .d-flex:first-child img {
    width: 100px;
    height: 100px;
  }
  
  .card-body > .d-flex:nth-child(2) {
    gap: 0.75rem !important;
  }
}
</style>
