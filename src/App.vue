<script setup>
import { ref, computed } from 'vue'
import MarkdownIt from 'markdown-it'
import hljs from 'highlight.js'
import 'highlight.js/styles/github-dark.css'
import './App.css'

// --- Markdown 配置保持不变 ---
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
const aiResponse = ref('')
const isTyping = ref(false)
const inputMessage = ref('') // 用户输入的问题

// 读取环境变量里的 Key
const API_KEY = import.meta.env.VITE_DEEPSEEK_KEY

// --- 🚀 核心：发送真实请求 ---
const sendRequest = async () => {
    if (isTyping.value || !inputMessage.value.trim()) return

    isTyping.value = true
    aiResponse.value = '' // 清空上一轮回答

    try {
        // 1. 发起 Fetch 请求
        const response = await fetch('https://api.deepseek.com/chat/completions', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${API_KEY}`
            },
            body: JSON.stringify({
                model: 'deepseek-chat', // 或者是 'deepseek-coder'
                messages: [
                    { role: 'user', content: inputMessage.value } // 发送用户输入的内容
                ],
                stream: true // 🔥 重点：开启流式传输
            })
        })

        if (!response.ok) {
            throw new Error(`API 请求失败: ${response.status}`)
        }

        // 2. 获取读取器
        const reader = response.body.getReader()
        const decoder = new TextDecoder()

        // 3. 循环读取流
        while (true) {
            const { done, value } = await reader.read()
            if (done) break

            // 解码二进制数据
            const chunk = decoder.decode(value, { stream: true })

            // DeepSeek (和 OpenAI) 返回的数据格式是: "data: {json}\n\n"
            // 我们需要解析这些文本
            const lines = chunk.split('\n')

            for (const line of lines) {
                if (line.startsWith('data: ')) {
                    const jsonStr = line.slice(6) // 去掉前面的 "data: "

                    if (jsonStr.trim() === '[DONE]') break // 结束标志

                    try {
                        const data = JSON.parse(jsonStr)
                        // 获取实际的文本内容
                        const content = data.choices[0].delta.content || ''
                        aiResponse.value += content // 拼接到页面上
                    } catch (e) {
                        console.error('JSON解析错误:', e)
                    }
                }
            }
        }

    } catch (error) {
        aiResponse.value = '**出错啦：** ' + error.message
    } finally {
        isTyping.value = false
    }
}

// 计算属性保持不变
const renderedHtml = computed(() => md.render(aiResponse.value))
</script>

<template>
    <div class="container">
        <div class="header">
            <h1>DeepSeek AI 助手</h1>
        </div>

        <div class="editor-layout">
            <div class="input-pane">
                <textarea v-model="inputMessage" placeholder="请输入你的问题，例如：帮我写一个 Python 贪吃蛇游戏..."
                    :disabled="isTyping"></textarea>
                <button @click="sendRequest" :disabled="isTyping || !inputMessage" class="run-btn">
                    {{ isTyping ? '思考中...' : '发送提问' }}
                </button>
            </div>

            <div class="preview-pane">
                <div class="markdown-body" v-html="renderedHtml"></div>
                <span v-if="isTyping" class="cursor">▍</span>
            </div>
        </div>
    </div>
</template>