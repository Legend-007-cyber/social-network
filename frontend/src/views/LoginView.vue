<template>
  <div class="auth-page">
    <div class="auth-container">
      <div class="auth-brand">
        <span class="brand-icon">&#128101;</span>
        <h1>SocialNet</h1>
        <p>Connect with friends and the world around you.</p>
      </div>

      <div class="auth-card card">
        <h2>Log In</h2>
        <div v-if="error" class="alert alert-error">{{ error }}</div>

        <form @submit.prevent="handleLogin">
          <div class="form-group">
            <label class="form-label">Email</label>
            <input v-model="form.email" type="email" class="form-input" placeholder="Enter your email" required />
          </div>
          <div class="form-group">
            <label class="form-label">Password</label>
            <input v-model="form.password" type="password" class="form-input" placeholder="Enter your password" required />
          </div>
          <button type="submit" class="btn btn-primary btn-block btn-lg" :disabled="loading">
            <span v-if="loading" class="spinner"></span>
            <span v-else>Log In</span>
          </button>
        </form>

        <hr class="divider" />
        <p class="auth-switch">
          Don't have an account?
          <router-link to="/register">Register</router-link>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { useNotificationsStore } from '@/stores/notifications'
import { useChatStore } from '@/stores/chat'

const authStore = useAuthStore()
const notifStore = useNotificationsStore()
const chatStore = useChatStore()
const router = useRouter()

const form = ref({ email: '', password: '' })
const error = ref('')
const loading = ref(false)

async function handleLogin() {
  error.value = ''
  loading.value = true
  try {
    await authStore.loginUser(form.value)
    notifStore.fetchNotifications()
    chatStore.connect()
    router.push('/feed')
  } catch (err) {
    error.value = err.response?.data || 'Invalid email or password'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.auth-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg);
  padding: 24px 16px;
}

.auth-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  width: 100%;
  max-width: 420px;
}

.auth-brand {
  text-align: center;
}

.brand-icon {
  font-size: 56px;
  display: block;
  margin-bottom: 8px;
}

.auth-brand h1 {
  font-size: 36px;
  font-weight: 900;
  color: var(--primary);
  margin-bottom: 8px;
}

.auth-brand p {
  color: var(--text-secondary);
  font-size: 16px;
}

.auth-card {
  width: 100%;
}

.auth-card h2 {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 20px;
  color: var(--text);
}

.auth-switch {
  text-align: center;
  color: var(--text-secondary);
  font-size: 14px;
}
</style>
