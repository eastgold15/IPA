<route lang="json5" type="page">
{
  layout: 'tabbar',
  style: {
    navigationStyle: 'custom',
    navigationBarTitleText: '对话',
  },
}
</route>

<template>
  <view class="conversation-container">
    <!-- 顶部标题栏 -->
    <view class="header">
      <view class="title">智能问答</view>
      <view class="subtitle">条件式对话流</view>
    </view>

    <!-- 对话内容区域 -->
    <view class="chat-container">
      <!-- 对话历史 -->
      <scroll-view class="chat-history" :scroll-y="true" :scroll-top="scrollTop">
        <view 
          v-for="(message, index) in chatHistory" 
          :key="index" 
          class="message-item"
          :class="message.type"
        >
          <view v-if="message.type === 'question'" class="question-bubble">
            <view class="question-text">{{ message.content }}</view>
            <!-- 选项按钮 -->
            <view v-if="message.options && index === chatHistory.length - 1" class="options-container">
              <view 
                v-for="(option, optionIndex) in message.options" 
                :key="optionIndex"
                class="option-button"
                @click="selectOption(option)"
              >
                {{ option.text }}
              </view>
            </view>
          </view>
          
          <view v-else-if="message.type === 'answer'" class="answer-bubble">
            <view class="answer-text">{{ message.content }}</view>
          </view>
        </view>
        
        <!-- 加载状态 -->
        <view v-if="isLoading" class="loading-message">
          <view class="loading-dots">
            <view class="dot"></view>
            <view class="dot"></view>
            <view class="dot"></view>
          </view>
        </view>
      </scroll-view>
    </view>

    <!-- 底部操作栏 -->
    <view class="footer">
      <view class="action-buttons">
        <button 
          class="reset-btn"
          @click="resetConversation"
          :disabled="chatHistory.length === 0"
        >
          重新开始
        </button>
        <button 
          class="export-btn"
          @click="exportResults"
          :disabled="!isCompleted"
        >
          导出结果
        </button>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

// 定义页面名称
defineOptions({
  name: 'ConversationPage',
})

// 决策树数据结构
interface DecisionOption {
  value: string
  text: string
  next: string
}

interface DecisionNode {
  question: string
  options: DecisionOption[]
}

interface DecisionTree {
  [key: string]: DecisionNode
}

// 消息类型
interface ChatMessage {
  type: 'question' | 'answer'
  content: string
  options?: DecisionOption[]
  timestamp: number
}

// 决策树配置（模拟后端数据）
const decisionTree = ref<DecisionTree>({
  start: {
    question: "你的学历是？",
    options: [
      { value: "high_school", text: "高中", next: "high_school_flow" },
      { value: "bachelor", text: "本科", next: "bachelor_flow" },
      { value: "master", text: "硕士", next: "master_flow" }
    ]
  },
  high_school_flow: {
    question: "你高中毕业几年了？",
    options: [
      { value: "1-3", text: "1-3年", next: "job_question" },
      { value: "3-5", text: "3-5年", next: "job_question" },
      { value: "5+", text: "5年以上", next: "experience_question" }
    ]
  },
  bachelor_flow: {
    question: "你的专业方向是？",
    options: [
      { value: "tech", text: "理工科", next: "tech_experience" },
      { value: "business", text: "商科", next: "business_experience" },
      { value: "liberal", text: "文科", next: "job_question" }
    ]
  },
  master_flow: {
    question: "你的研究方向是？",
    options: [
      { value: "research", text: "学术研究", next: "research_path" },
      { value: "industry", text: "产业应用", next: "industry_experience" }
    ]
  },
  tech_experience: {
    question: "你有相关技术项目经验吗？",
    options: [
      { value: "yes", text: "有", next: "project_details" },
      { value: "no", text: "没有", next: "learning_plan" }
    ]
  },
  business_experience: {
    question: "你有商业实习或项目经验吗？",
    options: [
      { value: "internship", text: "有实习经验", next: "career_goal" },
      { value: "project", text: "有项目经验", next: "career_goal" },
      { value: "none", text: "都没有", next: "skill_development" }
    ]
  },
  experience_question: {
    question: "你有什么工作经验？",
    options: [
      { value: "same_field", text: "相关领域", next: "career_advancement" },
      { value: "different_field", text: "其他领域", next: "career_change" },
      { value: "no_experience", text: "无工作经验", next: "entry_level" }
    ]
  },
  job_question: {
    question: "你现在有工作吗？",
    options: [
      { value: "yes", text: "有", next: "job_satisfaction" },
      { value: "no", text: "没有", next: "job_search" }
    ]
  },
  research_path: {
    question: "你希望继续学术道路还是转向产业？",
    options: [
      { value: "academic", text: "继续学术", next: "academic_plan" },
      { value: "industry", text: "转向产业", next: "industry_transition" }
    ]
  },
  industry_experience: {
    question: "你在哪个行业有经验？",
    options: [
      { value: "tech", text: "科技行业", next: "tech_career" },
      { value: "finance", text: "金融行业", next: "finance_career" },
      { value: "consulting", text: "咨询行业", next: "consulting_career" }
    ]
  },
  // 结束节点
  project_details: {
    question: "根据你的技术背景，建议你申请技术类职位，重点突出项目经验。",
    options: []
  },
  learning_plan: {
    question: "建议你先通过在线课程或实习积累技术经验，然后申请初级技术职位。",
    options: []
  },
  career_goal: {
    question: "你的商科背景很好，建议申请管理培训生或商业分析师职位。",
    options: []
  },
  skill_development: {
    question: "建议你参加商业竞赛或实习项目，积累实践经验后再求职。",
    options: []
  },
  career_advancement: {
    question: "你有相关经验，建议申请更高级别的职位或考虑跳槽到更好的公司。",
    options: []
  },
  career_change: {
    question: "转行需要重新规划，建议先了解目标行业，可能需要额外培训。",
    options: []
  },
  entry_level: {
    question: "建议从入门级职位开始，重点展示学习能力和工作态度。",
    options: []
  },
  job_satisfaction: {
    question: "如果对现在工作不满意，可以考虑内部转岗或寻找新机会。",
    options: []
  },
  job_search: {
    question: "建议制定求职计划，完善简历，多渠道投递职位。",
    options: []
  },
  academic_plan: {
    question: "学术道路需要持续发表论文，建议申请博士后或研究员职位。",
    options: []
  },
  industry_transition: {
    question: "从学术转向产业，建议申请研发类职位，发挥研究背景优势。",
    options: []
  },
  tech_career: {
    question: "科技行业发展很好，建议继续深耕技术或转向技术管理。",
    options: []
  },
  finance_career: {
    question: "金融行业竞争激烈，建议考虑金融科技或量化分析方向。",
    options: []
  },
  consulting_career: {
    question: "咨询经验很宝贵，可以考虑转向企业战略或自主创业。",
    options: []
  }
})

// 响应式数据
const chatHistory = ref<ChatMessage[]>([])
const currentNode = ref<string>('start')
const isLoading = ref<boolean>(false)
const isCompleted = ref<boolean>(false)
const scrollTop = ref<number>(0)
const userAnswers = ref<Array<{question: string, answer: string, value: string}>>([])

// 开始对话
const startConversation = () => {
  const startNode = decisionTree.value[currentNode.value]
  if (startNode) {
    addMessage('question', startNode.question, startNode.options)
  }
}

// 添加消息到聊天历史
const addMessage = (type: 'question' | 'answer', content: string, options?: DecisionOption[]) => {
  chatHistory.value.push({
    type,
    content,
    options,
    timestamp: Date.now()
  })
  
  // 滚动到底部
  nextTick(() => {
    scrollToBottom()
  })
}

// 选择选项
const selectOption = async (option: DecisionOption) => {
  // 添加用户回答
  const currentQuestion = chatHistory.value[chatHistory.value.length - 1].content
  addMessage('answer', option.text)
  
  // 记录用户答案
  userAnswers.value.push({
    question: currentQuestion,
    answer: option.text,
    value: option.value
  })
  
  // 显示加载状态
  isLoading.value = true
  
  // 模拟网络延迟
  await new Promise(resolve => setTimeout(resolve, 1000))
  
  isLoading.value = false
  
  // 检查是否有下一个节点
  if (option.next && decisionTree.value[option.next]) {
    currentNode.value = option.next
    const nextNode = decisionTree.value[option.next]
    
    // 如果没有选项，说明是结束节点
    if (!nextNode.options || nextNode.options.length === 0) {
      addMessage('question', nextNode.question)
      isCompleted.value = true
    } else {
      addMessage('question', nextNode.question, nextNode.options)
    }
  } else {
    // 对话结束
    addMessage('question', '感谢您的参与！对话已结束。')
    isCompleted.value = true
  }
}

// 重新开始对话
const resetConversation = () => {
  uni.showModal({
    title: '确认重新开始',
    content: '这将清除当前对话记录，确定要重新开始吗？',
    success: (res) => {
      if (res.confirm) {
        chatHistory.value = []
        currentNode.value = 'start'
        isCompleted.value = false
        userAnswers.value = []
        startConversation()
      }
    }
  })
}

// 导出结果
const exportResults = () => {
  const results = {
    timestamp: new Date().toLocaleString(),
    answers: userAnswers.value,
    recommendation: chatHistory.value[chatHistory.value.length - 1].content
  }
  
  uni.showModal({
    title: '导出结果',
    content: `对话记录已生成，包含${userAnswers.value.length}个问答和最终建议。`,
    confirmText: '复制到剪贴板',
    success: (res) => {
      if (res.confirm) {
        // 在实际应用中，这里可以调用复制到剪贴板的API
        uni.setClipboardData({
          data: JSON.stringify(results, null, 2),
          success: () => {
            uni.showToast({
              title: '已复制到剪贴板',
              icon: 'success'
            })
          }
        })
      }
    }
  })
}

// 滚动到底部
const scrollToBottom = () => {
  scrollTop.value = 99999
}

// 页面加载
onLoad(() => {
  console.log('条件式对话流页面加载完成')
})

// 组件挂载
onMounted(() => {
  startConversation()
})
</script>

<style scoped>
.conversation-container {
  height: 100vh;
  background: #f5f5f5;
  display: flex;
  flex-direction: column;
}

/* 顶部标题栏 */
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 60rpx 40rpx 40rpx;
  text-align: center;
}

.title {
  font-size: 48rpx;
  font-weight: bold;
  margin-bottom: 10rpx;
}

.subtitle {
  font-size: 28rpx;
  opacity: 0.9;
}

/* 对话容器 */
.chat-container {
  flex: 1;
  padding: 20rpx;
  overflow: hidden;
}

.chat-history {
  height: 100%;
  padding: 20rpx 0;
}

/* 消息样式 */
.message-item {
  margin-bottom: 30rpx;
  animation: fadeInUp 0.3s ease-out;
}

.question-bubble {
  background: white;
  border-radius: 20rpx 20rpx 20rpx 5rpx;
  padding: 30rpx;
  margin-right: 80rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
  position: relative;
}

.question-bubble::before {
  content: '🤖';
  position: absolute;
  left: -60rpx;
  top: 20rpx;
  width: 50rpx;
  height: 50rpx;
  background: #667eea;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24rpx;
}

.question-text {
  font-size: 32rpx;
  color: #333;
  line-height: 1.6;
  margin-bottom: 20rpx;
}

.answer-bubble {
  background: #667eea;
  color: white;
  border-radius: 20rpx 20rpx 5rpx 20rpx;
  padding: 25rpx 30rpx;
  margin-left: 80rpx;
  margin-right: 20rpx;
  align-self: flex-end;
  position: relative;
}

.answer-bubble::after {
  content: '👤';
  position: absolute;
  right: -60rpx;
  top: 15rpx;
  width: 50rpx;
  height: 50rpx;
  background: #4CAF50;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24rpx;
}

.answer-text {
  font-size: 30rpx;
  line-height: 1.5;
}

/* 选项按钮 */
.options-container {
  display: flex;
  flex-direction: column;
  gap: 15rpx;
  margin-top: 20rpx;
}

.option-button {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 25rpx;
  padding: 20rpx 30rpx;
  font-size: 28rpx;
  text-align: center;
  transition: all 0.3s ease;
  cursor: pointer;
}

.option-button:hover {
  transform: translateY(-2rpx);
  box-shadow: 0 8rpx 20rpx rgba(102, 126, 234, 0.3);
}

.option-button:active {
  transform: translateY(0);
}

/* 加载状态 */
.loading-message {
  display: flex;
  justify-content: center;
  padding: 30rpx;
}

.loading-dots {
  display: flex;
  gap: 10rpx;
}

.dot {
  width: 12rpx;
  height: 12rpx;
  background: #667eea;
  border-radius: 50%;
  animation: bounce 1.4s ease-in-out infinite both;
}

.dot:nth-child(1) { animation-delay: -0.32s; }
.dot:nth-child(2) { animation-delay: -0.16s; }

/* 底部操作栏 */
.footer {
  background: white;
  padding: 30rpx;
  border-top: 1rpx solid #eee;
}

.action-buttons {
  display: flex;
  gap: 20rpx;
}

.reset-btn,
.export-btn {
  flex: 1;
  height: 80rpx;
  border-radius: 40rpx;
  font-size: 28rpx;
  border: none;
  transition: all 0.3s ease;
}

.reset-btn {
  background: #f8f9fa;
  color: #666;
  border: 2rpx solid #dee2e6;
}

.reset-btn:not(:disabled):active {
  background: #e9ecef;
}

.export-btn {
  background: linear-gradient(135deg, #28a745 0%, #20c997 100%);
  color: white;
}

.export-btn:not(:disabled):active {
  transform: translateY(2rpx);
}

.reset-btn:disabled,
.export-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* 动画 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30rpx);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes bounce {
  0%, 80%, 100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}

/* 响应式设计 */
@media (max-width: 750rpx) {
  .question-bubble {
    margin-right: 60rpx;
    padding: 25rpx;
  }
  
  .answer-bubble {
    margin-left: 60rpx;
    padding: 20rpx 25rpx;
  }
  
  .question-text {
    font-size: 30rpx;
  }
  
  .answer-text {
    font-size: 28rpx;
  }
  
  .option-button {
    padding: 18rpx 25rpx;
    font-size: 26rpx;
  }
}
</style>