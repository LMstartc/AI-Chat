<script setup lang="ts">
import { ref } from 'vue'

const chatHistory = ref([
  { id: 1, title: 'Vue 3 Composition API Guide', date: 'Today' },
  { id: 2, title: 'CSS Flexbox Layouts', date: 'Today' },
  { id: 3, title: 'React vs Vue Comparison', date: 'Yesterday' },
  { id: 4, title: 'Node.js Express Setup', date: 'Previous 7 Days' },
  { id: 5, title: 'Python Data Analysis', date: 'Previous 7 Days' },
])

const activeChatId = ref(1)
</script>

<template>
  <div class="sidebar">
    <!-- Header: New Chat -->
    <div class="sidebar-header">
      <button class="new-chat-btn">
        <svg class="icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path
            d="M12 5V19M5 12H19"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        New Chat
      </button>
    </div>

    <!-- Chat List -->
    <div class="chat-list">
      <div class="list-group">
        <div class="group-title">Recent</div>
        <div
          v-for="chat in chatHistory"
          :key="chat.id"
          class="chat-item"
          :class="{ active: activeChatId === chat.id }"
          @click="activeChatId = chat.id"
        >
          <svg class="item-icon" viewBox="0 0 24 24" fill="none">
            <path
              d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
          <span class="item-text">{{ chat.title }}</span>
        </div>
      </div>
    </div>

    <!-- Footer: User Profile -->
    <div class="sidebar-footer">
      <div class="user-profile">
        <div class="avatar">
          <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Felix" alt="User" />
        </div>
        <div class="user-info">
          <span class="username">User Name</span>
          <span class="plan-badge">Pro</span>
        </div>
        <button class="settings-btn">
          <svg viewBox="0 0 24 24" fill="none">
            <path
              d="M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
            <path
              d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1Z"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.sidebar {
  flex-shrink: 0;
  width: 300px;
  height: 100vh;
  background-color: #f8fafc;
  border-right: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  padding: 16px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.sidebar-header {
  margin-bottom: 24px;

  .new-chat-btn {
    width: 100%;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: white;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    color: #475569;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s ease;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);

    .icon {
      width: 20px;
      height: 20px;
      color: #64748b;
    }

    &:hover {
      border-color: #cbd5e1;
      background: #f1f5f9;
      transform: translateY(-1px);
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
    }

    &:active {
      transform: translateY(0);
    }
  }
}

.chat-list {
  flex: 1;
  overflow-y: auto;
  margin-right: -8px;
  padding-right: 8px;

  &::-webkit-scrollbar {
    width: 4px;
  }

  &::-webkit-scrollbar-thumb {
    background: #cbd5e1;
    border-radius: 2px;
  }

  .list-group {
    .group-title {
      font-size: 12px;
      font-weight: 600;
      color: #94a3b8;
      margin-bottom: 8px;
      padding: 0 12px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .chat-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      margin-bottom: 4px;
      border-radius: 8px;
      cursor: pointer;
      color: #475569;
      transition: all 0.2s ease;

      .item-icon {
        width: 16px;
        height: 16px;
        color: #94a3b8;
        flex-shrink: 0;
      }

      .item-text {
        font-size: 14px;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
      }

      &:hover {
        background-color: #e2e8f0;
        color: #1e293b;
      }

      &.active {
        background-color: #e0e7ff;
        color: #4f46e5;

        .item-icon {
          color: #6366f1;
        }
      }
    }
  }
}

.sidebar-footer {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #e2e8f0;

  .user-profile {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px;
    border-radius: 12px;
    cursor: pointer;
    transition: background 0.2s ease;

    &:hover {
      background: #e2e8f0;
    }

    .avatar {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      overflow: hidden;
      background: #e2e8f0;

      img {
        width: 100%;
        height: 100%;
        object-fit: cover;
      }
    }

    .user-info {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 2px;

      .username {
        font-size: 14px;
        font-weight: 500;
        color: #334155;
      }

      .plan-badge {
        font-size: 11px;
        color: #64748b;
        background: #f1f5f9;
        padding: 1px 6px;
        border-radius: 4px;
        align-self: flex-start;
      }
    }

    .settings-btn {
      background: transparent;
      border: none;
      padding: 4px;
      cursor: pointer;
      color: #94a3b8;
      border-radius: 4px;
      display: flex;
      align-items: center;
      justify-content: center;

      svg {
        width: 20px;
        height: 20px;
      }

      &:hover {
        color: #475569;
        background: #cbd5e1;
      }
    }
  }
}
</style>
