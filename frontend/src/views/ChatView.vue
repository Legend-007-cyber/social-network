<template>
  <div class="chat-page">
    <!-- Conversations sidebar -->
    <div class="chat-sidebar">
      <div class="chat-sidebar-header">
        <h2>Messages</h2>
      </div>
      <div class="conversations-list">
        <div v-if="conversations.length === 0" class="empty-state" style="padding:24px">
          <p style="font-size:14px;color:var(--text-secondary)">No conversations yet.</p>
          <p style="font-size:13px;color:var(--text-light)">Follow people to start chatting.</p>
        </div>
        <div
          v-for="conv in conversations"
          :key="conv.id"
          class="conversation-item"
          :class="{ active: activeConvId === conv.id }"
          @click="openConversation(conv)"
        >
          <div class="avatar avatar-sm">
            <img v-if="conv.avatar" :src="conv.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
            <span v-else>{{ getInitials(conv) }}</span>
          </div>
          <div class="conv-info">
            <div class="conv-name">{{ conv.first_name }} {{ conv.last_name }}</div>
            <div class="conv-last-msg">{{ conv.last_message || 'Start a conversation' }}</div>
          </div>
          <div v-if="chatStore.unreadMessages[conv.id] > 0" class="badge">
            {{ chatStore.unreadMessages[conv.id] }}
          </div>
        </div>
      </div>
    </div>

    <!-- Chat area -->
    <div class="chat-main">
      <!-- No conversation selected -->
      <div v-if="!activeConv" class="chat-empty">
        <div class="icon" style="font-size:64px">💬</div>
        <h3>Select a conversation</h3>
        <p>Choose someone from the list to start chatting.</p>
      </div>

      <!-- Active conversation -->
      <template v-else>
        <div class="chat-header">
          <router-link :to="`/profile/${activeConv.id}`" class="chat-user-info">
            <div class="avatar avatar-sm">
              <img v-if="activeConv.avatar" :src="activeConv.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
              <span v-else>{{ getInitials(activeConv) }}</span>
            </div>
            <div>
              <div class="chat-user-name">{{ activeConv.first_name }} {{ activeConv.last_name }}</div>
              <div class="chat-status">
                <span class="status-dot" :class="{ online: chatStore.connected }"></span>
                {{ chatStore.connected ? 'Online' : 'Offline' }}
              </div>
            </div>
          </router-link>
        </div>

        <div class="messages-area" ref="messagesContainer">
          <div v-if="loadingMessages" style="text-align:center;padding:24px">
            <span class="spinner"></span>
          </div>
          <div v-else-if="currentMessages.length === 0" class="empty-state" style="padding:48px 24px">
            <div class="icon">👋</div>
            <h3>Say hello!</h3>
            <p>Start the conversation with {{ activeConv.first_name }}.</p>
          </div>
          <template v-else>
            <div
              v-for="msg in currentMessages"
              :key="msg.id"
              class="message-row"
              :class="{ 'own': msg.sender_id === authStore.user?.id }"
            >
              <div v-if="msg.sender_id !== authStore.user?.id" class="avatar avatar-sm msg-avatar">
                <img v-if="activeConv.avatar" :src="activeConv.avatar" style="width:100%;height:100%;object-fit:cover;border-radius:50%;" />
                <span v-else>{{ getInitials(activeConv) }}</span>
              </div>
              <div class="message-bubble-wrap">
                <div class="message-bubble" :class="{ 'own-bubble': msg.sender_id === authStore.user?.id }">
                  {{ msg.content }}
                </div>
                <div class="message-time">{{ formatTime(msg.created_at) }}</div>
              </div>
            </div>
          </template>
        </div>

        <div class="chat-input-bar">
          <div class="emoji-picker-wrap">
            <button class="emoji-toggle" @click="showEmojiPicker = !showEmojiPicker">😊</button>
            <div v-if="showEmojiPicker" class="emoji-picker">
              <button v-for="emoji in emojiList" :key="emoji" class="emoji-opt" @click="insertEmoji(emoji)">{{ emoji }}</button>
            </div>
          </div>
          <input
            v-model="messageInput"
            type="text"
            class="form-input chat-input"
            placeholder="Type a message..."
            @keydown.enter="sendMsg"
            @focus="showEmojiPicker = false"
          />
          <button class="btn btn-primary send-btn" @click="sendMsg" :disabled="!messageInput.trim()">
            ➤
          </button>
        </div>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { useChatStore } from '@/stores/chat'
import { getFollowing, getMessages, sendMessage } from '@/api'

const route = useRoute()
const authStore = useAuthStore()
const chatStore = useChatStore()

const conversations = ref([])
const activeConv = ref(null)
const activeConvId = ref(null)
const messageInput = ref('')
const loadingMessages = ref(false)
const messagesContainer = ref(null)
const showEmojiPicker = ref(false)
const emojiList = ['😀','😂','😍','🥰','😎','😢','😡','👍','👎','❤️','🔥','🎉','🙏','💯','😮','🤔','😴','🤣','😇','💪','🎊','✨','🌟','💬','🚀']

const currentMessages = computed(() => {
  if (!activeConvId.value) return []
  return chatStore.messages[activeConvId.value] || []
})

function getInitials(user) {
  return `${user.first_name?.[0] || ''}${user.last_name?.[0] || ''}`.toUpperCase()
}

function formatTime(dateStr) {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  const now = new Date()
  const diff = now - date
  if (diff < 60000) return 'Just now'
  if (diff < 3600000) return `${Math.floor(diff / 60000)}m ago`
  if (diff < 86400000) return `${Math.floor(diff / 3600000)}h ago`
  return date.toLocaleDateString()
}

async function fetchConversations() {
  try {
    const res = await getFollowing()
    conversations.value = res.data || []
  } catch {
    conversations.value = []
  }
}

async function openConversation(conv) {
  activeConv.value = conv
  activeConvId.value = conv.id
  chatStore.clearUnread(conv.id)
  loadingMessages.value = true
  try {
    const res = await getMessages(conv.id)
    chatStore.loadMessages(conv.id, res.data || [])
    await nextTick()
    scrollToBottom()
  } catch {
    chatStore.loadMessages(conv.id, [])
  } finally {
    loadingMessages.value = false
  }
}

function insertEmoji(emoji) {
  messageInput.value += emoji
  showEmojiPicker.value = false
}

function scrollToBottom() {
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

async function sendMsg() {
  if (!messageInput.value.trim() || !activeConv.value) return

  const content = messageInput.value.trim()
  messageInput.value = ''

  // Optimistically add message
  const tempMsg = {
    id: 'temp-' + Date.now(),
    sender_id: authStore.user?.id,
    receiver_id: activeConv.value.id,
    content,
    created_at: new Date().toISOString()
  }
  chatStore.appendMessage(activeConvId.value, tempMsg)
  await nextTick()
  scrollToBottom()

  // Try WebSocket first
  const sent = chatStore.sendMessage(activeConv.value.id, content)

  // Fallback to HTTP API
  if (!sent) {
    try {
      await sendMessage({ receiver_id: activeConv.value.id, content })
    } catch (err) {
      console.error('Failed to send message:', err)
    }
  }
}

// Watch for new incoming messages
watch(
  () => chatStore.messages[activeConvId.value],
  async () => {
    await nextTick()
    scrollToBottom()
  },
  { deep: true }
)

onMounted(async () => {
  await fetchConversations()

  // If route has userId param, open that conversation
  const userId = route.params.userId
  if (userId) {
    const conv = conversations.value.find(c => c.id === userId)
    if (conv) {
      await openConversation(conv)
    } else {
      // Try to load conversation even if not in following list
      activeConvId.value = userId
      activeConv.value = { id: userId, first_name: 'User', last_name: '' }
      await openConversation(activeConv.value)
    }
  }
})
</script>

<style scoped>
.chat-page {
  display: flex;
  height: 100vh;
  padding-top: 56px;
  background: var(--bg);
}

.chat-sidebar {
  width: 320px;
  flex-shrink: 0;
  background: var(--surface);
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.chat-sidebar-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border);
}

.chat-sidebar-header h2 {
  font-size: 20px;
  font-weight: 800;
}

.conversations-list {
  flex: 1;
  overflow-y: auto;
}

.conversation-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  cursor: pointer;
  transition: background var(--transition);
  border-bottom: 1px solid var(--border);
}

.conversation-item:hover {
  background: var(--surface-2);
}

.conversation-item.active {
  background: var(--primary-light);
}

.conv-info { flex: 1; min-width: 0; }
.conv-name { font-weight: 600; font-size: 15px; }
.conv-last-msg { font-size: 13px; color: var(--text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.chat-main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.chat-empty {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: var(--text-secondary);
  gap: 8px;
}

.chat-empty h3 { font-size: 20px; color: var(--text); }

.chat-header {
  padding: 12px 20px;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.chat-user-info {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: inherit;
}

.chat-user-name { font-weight: 700; font-size: 16px; }
.chat-status { font-size: 12px; color: var(--text-secondary); display: flex; align-items: center; gap: 4px; }

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--text-light);
}

.status-dot.online { background: var(--success); }

.messages-area {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.message-row {
  display: flex;
  align-items: flex-end;
  gap: 8px;
}

.message-row.own {
  flex-direction: row-reverse;
}

.msg-avatar { flex-shrink: 0; }

.message-bubble-wrap { max-width: 65%; }

.message-bubble {
  background: var(--surface-2);
  border-radius: 18px 18px 18px 4px;
  padding: 10px 14px;
  font-size: 15px;
  word-break: break-word;
  line-height: 1.4;
}

.message-bubble.own-bubble {
  background: var(--primary);
  color: white;
  border-radius: 18px 18px 4px 18px;
}

.message-time {
  font-size: 11px;
  color: var(--text-light);
  margin-top: 3px;
  padding: 0 4px;
}

.message-row.own .message-time { text-align: right; }

.chat-input-bar {
  display: flex;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid var(--border);
  background: var(--surface);
}

.chat-input {
  flex: 1;
  border-radius: 24px;
  padding: 10px 18px;
}

.send-btn {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  padding: 0;
  font-size: 18px;
  flex-shrink: 0;
}

.emoji-picker-wrap {
  position: relative;
  flex-shrink: 0;
}

.emoji-toggle {
  background: none;
  font-size: 22px;
  padding: 6px;
  border-radius: var(--radius);
  transition: background var(--transition);
}

.emoji-toggle:hover {
  background: var(--surface-2);
}

.emoji-picker {
  position: absolute;
  bottom: 52px;
  left: 0;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  padding: 8px;
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 4px;
  z-index: 100;
  width: 200px;
}

.emoji-opt {
  background: none;
  font-size: 20px;
  padding: 4px;
  border-radius: 4px;
  transition: background var(--transition);
  text-align: center;
}

.emoji-opt:hover {
  background: var(--surface-2);
}

@media (max-width: 768px) {
  .chat-sidebar {
    width: 100%;
    display: none;
  }

  .chat-sidebar.show {
    display: flex;
  }
}
</style>
