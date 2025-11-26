<script setup lang="ts">
import { ref } from 'vue'

const message = ref('')

const handleSend = () => {
  if (message.value.trim()) {
    console.log('发送消息:', message.value)
    message.value = ''
  }
}
</script>

<template>
  <div class="container">
    <div class="content">
      <!-- 标题区域 -->
      <div class="title">
        <svg class="icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path
            d="M12 2L2 7L12 12L22 7L12 2Z"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
          <path
            d="M2 17L12 22L22 17"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
          <path
            d="M2 12L12 17L22 12"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        <h1>今天有什么可以帮到你?</h1>
      </div>

      <!-- 输入卡片 -->
      <div class="input-card">
        <textarea
          v-model="message"
          class="input-area"
          placeholder="给 AI Chat 发送消息"
          rows="1"
          @keydown.enter.exact.prevent="handleSend"
        ></textarea>

        <!-- 底部操作栏 -->
        <div class="actions">
          <div class="left-actions">
            <button class="action-btn primary">
              <svg class="btn-icon" viewBox="0 0 24 24" fill="none">
                <path
                  d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
              深度思考
            </button>
            <button class="action-btn primary">
              <svg class="btn-icon" viewBox="0 0 24 24" fill="none">
                <path
                  d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
              联网搜索
            </button>
          </div>

          <div class="right-actions">
            <button class="icon-btn" title="上传文件">
              <svg viewBox="0 0 24 24" fill="none">
                <path
                  d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </button>
            <button class="icon-btn send-btn" :disabled="!message.trim()" @click="handleSend">
              <svg viewBox="0 0 24 24" fill="none">
                <path
                  d="M5 12h14M12 5l7 7-7 7"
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
    </div>
  </div>
</template>

<style scoped lang="scss">
.container {
  flex: 1;
  height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #f0f2f5 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow-y: auto;
}

.content {
  width: 100%;
  max-width: 800px;
  padding: 0 20px;

  .title {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    margin-bottom: 32px;

    .icon {
      width: 36px;
      height: 36px;
      color: #667eea;
    }

    h1 {
      font-size: 28px;
      font-weight: 600;
      color: #1a202c;
      margin: 0;
    }
  }

  .input-card {
    background: white;
    border-radius: 16px;
    box-shadow:
      0 4px 6px -1px rgba(0, 0, 0, 0.1),
      0 2px 4px -1px rgba(0, 0, 0, 0.06);
    padding: 20px;
    transition: all 0.3s ease;

    &:focus-within {
      box-shadow:
        0 10px 15px -3px rgba(0, 0, 0, 0.1),
        0 4px 6px -2px rgba(0, 0, 0, 0.05),
        0 0 0 3px rgba(102, 126, 234, 0.1);
    }

    .input-area {
      width: 100%;
      border: none;
      outline: none;
      font-size: 15px;
      line-height: 1.6;
      color: #2d3748;
      resize: none;
      min-height: 24px;
      max-height: 200px;
      font-family:
        -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      margin-bottom: 16px;

      &::placeholder {
        color: #a0aec0;
      }
    }

    .actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;

      .left-actions {
        display: flex;
        gap: 8px;
        flex-wrap: wrap;
      }

      .right-actions {
        display: flex;
        gap: 8px;
      }

      .action-btn {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 8px 16px;
        border: none;
        border-radius: 20px;
        font-size: 14px;
        font-weight: 500;
        cursor: pointer;
        transition: all 0.2s ease;
        background: transparent;
        color: #4a5568;

        &.primary {
          background: linear-gradient(135deg, #e0e7ff 0%, #e8eeff 100%);
          color: #5a67d8;

          &:hover {
            background: linear-gradient(135deg, #d4dbff 0%, #dce3ff 100%);
            transform: translateY(-1px);
          }

          &:active {
            transform: translateY(0);
          }
        }

        .btn-icon {
          width: 16px;
          height: 16px;
        }
      }

      .icon-btn {
        width: 36px;
        height: 36px;
        border: none;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        transition: all 0.2s ease;
        background: #f7fafc;
        color: #718096;

        svg {
          width: 20px;
          height: 20px;
        }

        &:hover:not(:disabled) {
          background: #edf2f7;
          color: #4a5568;
          transform: translateY(-1px);
        }

        &:active:not(:disabled) {
          transform: translateY(0);
        }

        &.send-btn {
          background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
          color: white;

          &:hover:not(:disabled) {
            background: linear-gradient(135deg, #5a67d8 0%, #6b46c1 100%);
          }

          &:disabled {
            opacity: 0.5;
            cursor: not-allowed;
          }
        }
      }
    }
  }
}

// 响应式设计
@media (max-width: 640px) {
  .content {
    .title {
      h1 {
        font-size: 22px;
      }

      .icon {
        width: 28px;
        height: 28px;
      }
    }

    .input-card {
      padding: 16px;

      .actions {
        flex-direction: column;
        align-items: stretch;

        .left-actions,
        .right-actions {
          justify-content: center;
        }
      }
    }
  }
}
</style>
