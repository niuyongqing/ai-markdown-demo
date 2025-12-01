<script setup>
import { ref, nextTick, watch, onMounted } from 'vue'
import MarkdownIt from 'markdown-it'
import hljs from 'highlight.js'
import 'highlight.js/styles/github-dark.css'
import './App.css'

// --- Markdown 配置 (保持不变) ---
const md = new MarkdownIt({
    html: true,
    linkify: true,
    typographer: true,
    highlight: function (str, lang) {
        if (lang && hljs.getLanguage(lang)) {
            try {
                return '<pre class="hljs"><code>' +
                    hljs.highlight(str, { language: lang, ignoreIllegals: true }).value +
                    '</code></pre>';
            } catch (__) { }
        }
        return '<pre class="hljs"><code>' + md.utils.escapeHtml(str) + '</code></pre>';
    }
})

// --- 状态变量 ---
const chatList = ref(JSON.parse(localStorage.getItem('deepseek-history') || '[]'))
const inputMessage = ref('')
const isTyping = ref(false)
const chatContainer = ref(null)

// 🌟 新增：设置相关的状态
const showSettings = ref(false) // 控制弹窗显示
const userApiKey = ref(localStorage.getItem('deepseek-api-key') || '') // 读取存的 Key

// 监听 Key 变化，自动保存到 LocalStorage
watch(userApiKey, (newVal) => {
    localStorage.setItem('deepseek-api-key', newVal)
})

// 监听聊天记录变化 (保持不变)
watch(chatList, (newVal) => {
    localStorage.setItem('deepseek-history', JSON.stringify(newVal))
}, { deep: true })

// 辅助函数 (保持不变)
const renderMarkdown = (text) => md.render(text)
const scrollToBottom = async () => {
    await nextTick()
    if (chatContainer.value) {
        chatContainer.value.scrollTop = chatContainer.value.scrollHeight
    }
}

// 清空对话 (保持不变)
const clearChat = () => {
    if (confirm('确定要清空所有聊天记录吗？')) {
        chatList.value = []
        localStorage.removeItem('deepseek-history')
    }
}

// 🌟 核心修改：发送请求逻辑
const sendRequest = async () => {
    if (isTyping.value || !inputMessage.value.trim()) return

    // 1. 检查有没有 Key
    if (!userApiKey.value.trim()) {
        alert('请先点击右上角设置图标，输入你的 DeepSeek API Key！')
        showSettings.value = true // 自动打开设置窗口
        return
    }

    const userMsg = inputMessage.value
    chatList.value.push({ role: 'user', content: userMsg })
    inputMessage.value = ''
    isTyping.value = true
    scrollToBottom()

    const aiMessage = { role: 'assistant', content: '' }
    chatList.value.push(aiMessage)

    try {
        const messagesToSend = chatList.value.map(msg => ({
            role: msg.role,
            content: msg.content
        }))

        const response = await fetch('https://api.deepseek.com/chat/completions', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                // 🔥 这里改成使用用户输入的 Key
                'Authorization': `Bearer ${userApiKey.value}`
            },
            body: JSON.stringify({
                model: 'deepseek-chat',
                messages: messagesToSend,
                stream: true
            })
        })

        if (!response.ok) {
            // 如果是 401，说明 Key 可能是错的
            if (response.status === 401) {
                throw new Error('API Key 无效，请检查设置')
            }
            throw new Error(`API Error: ${response.status}`)
        }

        const reader = response.body.getReader()
        const decoder = new TextDecoder()

        while (true) {
            const { done, value } = await reader.read()
            if (done) break
            const chunk = decoder.decode(value, { stream: true })
            const lines = chunk.split('\n')
            for (const line of lines) {
                if (line.startsWith('data: ')) {
                    const jsonStr = line.slice(6)
                    if (jsonStr.trim() === '[DONE]') break
                    try {
                        const data = JSON.parse(jsonStr)
                        const content = data.choices[0].delta.content || ''
                        chatList.value[chatList.value.length - 1].content += content
                        scrollToBottom()
                    } catch (e) { }
                }
            }
        }
    } catch (error) {
        chatList.value.push({ role: 'assistant', content: '**出错了：** ' + error.message })
    } finally {
        isTyping.value = false
    }
}
</script>

<template>
    <div class="container">
        <div class="header">
            <h1>DeepSeek AI 聊天室</h1>
            <div class="header-actions">
                <button @click="showSettings = true" class="icon-btn" title="设置 Key">
                    ⚙️
                </button>
                <button @click="clearChat" class="icon-btn" title="清空记录">
                    🗑️
                </button>
            </div>
        </div>

        <div v-if="showSettings" class="modal-overlay" @click.self="showSettings = false">
            <div class="modal-content">
                <h2>设置 API Key</h2>
                <p class="modal-desc">
                    为了保护隐私，Key 仅存储在你的浏览器本地，不会上传到我的服务器。
                </p>
                <input type="password" v-model="userApiKey" placeholder="sk-xxxxxxxxxxxxxxxx" class="api-input">
                <div class="modal-actions">
                    <a href="https://platform.deepseek.com/api_keys" target="_blank" class="link">获取 Key</a>
                    <button @click="showSettings = false" class="save-btn">保存并关闭</button>
                </div>
            </div>
        </div>

        <div class="chat-layout">
            <div class="messages-pane" ref="chatContainer">
                <div v-if="chatList.length === 0" class="empty-state">
                    👋 你好！我是 DeepSeek AI。<br>请先点击右上角 ⚙️ 设置 API Key 即可开始聊天。
                </div>

                <div v-for="(msg, index) in chatList" :key="index" class="message-row"
                    :class="msg.role === 'user' ? 'user-row' : 'ai-row'">
                    <div class="avatar">{{ msg.role === 'user' ? '👤' : '🤖' }}</div>
                    <div class="bubble">
                        <div v-if="msg.role === 'assistant'" class="markdown-body" v-html="renderMarkdown(msg.content)">
                        </div>
                        <div v-else class="user-text">{{ msg.content }}</div>
                    </div>
                </div>
            </div>

            <div class="input-area">
                <textarea v-model="inputMessage" placeholder="Shift + Enter 换行，Enter 发送..."
                    @keydown.enter.exact.prevent="sendRequest" :disabled="isTyping"></textarea>
                <button @click="sendRequest" :disabled="isTyping || !inputMessage" class="send-btn">
                    {{ isTyping ? '...' : '发送' }}
                </button>
            </div>
        </div>
    </div>
</template>