<template>
  <div class="page-wrapper">
    <div class="feed-layout">
      <!-- Left sidebar -->
      <aside class="feed-sidebar hide-mobile">
        <div class="card sidebar-nav">
          <router-link to="/profile" class="sidebar-link">
            <div class="avatar avatar-sm">
              <img v-if="authStore.user?.avatar" :src="authStore.user.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
              <span v-else>{{ myInitials }}</span>
            </div>
            <span>{{ authStore.user?.first_name }} {{ authStore.user?.last_name }}</span>
          </router-link>
          <router-link to="/groups" class="sidebar-link">
            <span class="sidebar-icon">👥</span>
            <span>Groups</span>
          </router-link>
          <router-link to="/chat" class="sidebar-link">
            <span class="sidebar-icon">💬</span>
            <span>Messages</span>
          </router-link>
          <router-link to="/notifications" class="sidebar-link">
            <span class="sidebar-icon">🔔</span>
            <span>Notifications</span>
            <span v-if="notifStore.unreadCount > 0" class="badge" style="margin-left:auto">{{ notifStore.unreadCount }}</span>
          </router-link>
        </div>
      </aside>

      <!-- Main feed -->
      <main class="feed-main">
        <!-- Create Post -->
        <div class="card create-post">
          <div class="create-post-top">
            <div class="avatar avatar-sm">
              <img v-if="authStore.user?.avatar" :src="authStore.user.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
              <span v-else>{{ myInitials }}</span>
            </div>
            <button class="create-post-btn" @click="showCreatePost = true">
              What's on your mind, {{ authStore.user?.first_name }}?
            </button>
          </div>
        </div>

        <!-- Feed posts -->
        <div v-if="loadingFeed" class="card" style="text-align:center;padding:32px">
          <span class="spinner"></span>
        </div>
        <div v-else-if="feedPosts.length === 0" class="empty-state card">
          <div class="icon">📰</div>
          <h3>Your feed is empty</h3>
          <p>Follow people or join groups to see posts here.</p>
        </div>
        <PostCard
          v-for="post in feedPosts"
          :key="post.id"
          :post="post"
          :currentUserId="authStore.user?.id"
          @deleted="fetchFeed"
        />
      </main>

      <!-- Right sidebar: people you may know / following -->
      <aside class="feed-sidebar-right hide-mobile">
        <div class="card">
          <h3 style="margin-bottom:12px;font-size:16px">People You Follow</h3>
          <div v-if="following.length === 0" style="color:var(--text-secondary);font-size:14px">
            You're not following anyone yet.
          </div>
          <div v-for="user in following.slice(0, 8)" :key="user.id" class="user-item" style="padding:6px 0">
            <router-link :to="`/profile/${user.id}`" class="avatar avatar-sm" style="text-decoration:none">
              <img v-if="user.avatar" :src="user.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
              <span v-else>{{ getInitials(user) }}</span>
            </router-link>
            <div class="user-item-info">
              <router-link :to="`/profile/${user.id}`" class="user-item-name" style="font-size:14px">
                {{ user.first_name }} {{ user.last_name }}
              </router-link>
            </div>
          </div>
        </div>
      </aside>
    </div>

    <!-- Create Post Modal -->
    <div v-if="showCreatePost" class="modal-overlay" @click.self="showCreatePost = false">
      <div class="modal card">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px">
          <h3>Create Post</h3>
          <button class="btn btn-ghost btn-sm" @click="showCreatePost = false">✕</button>
        </div>
        <div v-if="postError" class="alert alert-error">{{ postError }}</div>
        <form @submit.prevent="handleCreatePost">
          <div class="form-group">
            <textarea
              v-model="postForm.content"
              class="form-input"
              :placeholder="`What's on your mind, ${authStore.user?.first_name}?`"
              rows="4"
              required
            ></textarea>
          </div>
          <div class="form-group">
            <label class="form-label">Image URL (optional)</label>
            <input v-model="postForm.image_url" type="url" class="form-input" placeholder="https://..." />
          </div>
          <div class="form-group">
            <label class="form-label">Privacy</label>
            <select v-model="postForm.privacy" class="form-input">
              <option value="public">🌍 Public</option>
              <option value="almost_private">👥 Friends Only</option>
              <option value="private">🔒 Private</option>
            </select>
          </div>
          <div style="display:flex;gap:8px;justify-content:flex-end">
            <button type="button" class="btn btn-secondary" @click="showCreatePost = false">Cancel</button>
            <button type="submit" class="btn btn-primary" :disabled="postLoading">
              <span v-if="postLoading" class="spinner"></span>
              <span v-else>Post</span>
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'
import { useNotificationsStore } from '@/stores/notifications'
import { getFeed, createPost, getFollowing } from '@/api'
import PostCard from '@/components/posts/PostCard.vue'

const authStore = useAuthStore()
const notifStore = useNotificationsStore()

const feedPosts = ref([])
const following = ref([])
const loadingFeed = ref(true)
const showCreatePost = ref(false)
const postError = ref('')
const postLoading = ref(false)
const postForm = ref({ content: '', image_url: '', privacy: 'public' })

const myInitials = computed(() => {
  const u = authStore.user
  if (!u) return '?'
  return `${u.first_name?.[0] || ''}${u.last_name?.[0] || ''}`.toUpperCase()
})

function getInitials(user) {
  return `${user.first_name?.[0] || ''}${user.last_name?.[0] || ''}`.toUpperCase()
}

async function fetchFeed() {
  loadingFeed.value = true
  try {
    const res = await getFeed()
    feedPosts.value = res.data || []
  } catch {
    feedPosts.value = []
  } finally {
    loadingFeed.value = false
  }
}

async function fetchFollowing() {
  try {
    const res = await getFollowing()
    following.value = res.data || []
  } catch {
    following.value = []
  }
}

async function handleCreatePost() {
  postError.value = ''
  postLoading.value = true
  try {
    const payload = { content: postForm.value.content, privacy: postForm.value.privacy }
    if (postForm.value.image_url) payload.image_url = postForm.value.image_url
    await createPost(payload)
    postForm.value = { content: '', image_url: '', privacy: 'public' }
    showCreatePost.value = false
    await fetchFeed()
  } catch (err) {
    postError.value = err.response?.data || 'Failed to create post'
  } finally {
    postLoading.value = false
  }
}

onMounted(() => {
  fetchFeed()
  fetchFollowing()
})
</script>

<style scoped>
.page-wrapper {
  padding-top: 72px;
  padding-left: 16px;
  padding-right: 16px;
  padding-bottom: 32px;
  max-width: 1200px;
  margin: 0 auto;
}

.feed-layout {
  display: grid;
  grid-template-columns: 240px 1fr 240px;
  gap: 16px;
}

@media (max-width: 1024px) {
  .feed-layout {
    grid-template-columns: 1fr;
  }
}

.feed-sidebar, .feed-sidebar-right {
  position: sticky;
  top: 72px;
  height: fit-content;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 12px;
}

.sidebar-link {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  border-radius: var(--radius);
  color: var(--text);
  text-decoration: none;
  font-weight: 500;
  font-size: 15px;
  transition: background var(--transition);
}

.sidebar-link:hover, .sidebar-link.router-link-active {
  background: var(--primary-light);
  color: var(--primary);
  text-decoration: none;
}

.sidebar-icon { font-size: 20px; }

.create-post { margin-bottom: 16px; }

.create-post-top {
  display: flex;
  align-items: center;
  gap: 12px;
}

.create-post-btn {
  flex: 1;
  text-align: left;
  padding: 10px 16px;
  background: var(--surface-2);
  border: 1.5px solid var(--border);
  border-radius: 24px;
  color: var(--text-secondary);
  font-size: 15px;
  transition: all var(--transition);
}

.create-post-btn:hover {
  background: var(--border);
  color: var(--text);
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 16px;
}

.modal {
  width: 100%;
  max-width: 520px;
}

.modal h3 { font-size: 20px; font-weight: 700; }
</style>
