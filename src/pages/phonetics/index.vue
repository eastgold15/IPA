<!-- 音标总览页面 -->
<route lang="json5" type="page">
{
  layout: 'default',
  style: {
    navigationBarTitleText: '音标总览',
    navigationBarBackgroundColor: '#f8f9fa',
  },
}
</route>

<script lang="ts" setup>
import { ref, onMounted } from 'vue'

// 定义音标数据接口
interface PhoneticSymbol {
  id: string
  symbol: string // 音标符号
  type: 'vowel' | 'consonant' // 元音/辅音
  audioUrl: string // 音频文件路径
  description: string // 发音描述
  learned: boolean // 是否已学习
}

// 元音音标数据（20个）
const vowelSymbols = ref<PhoneticSymbol[]>([
  { id: '1', symbol: '/iː/', type: 'vowel', audioUrl: '/static/audio/phonetics/i.mp3', description: '长元音，如 see', learned: false },
  { id: '2', symbol: '/ɪ/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɪ.mp3', description: '短元音，如 sit', learned: false },
  { id: '3', symbol: '/e/', type: 'vowel', audioUrl: '/static/audio/phonetics/e.mp3', description: '短元音，如 bed', learned: false },
  { id: '4', symbol: '/æ/', type: 'vowel', audioUrl: '/static/audio/phonetics/æ.mp3', description: '短元音，如 cat', learned: false },
  { id: '5', symbol: '/ɑː/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɑ.mp3', description: '长元音，如 car', learned: false },
  { id: '6', symbol: '/ɒ/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɒ.mp3', description: '短元音，如 hot', learned: false },
  { id: '7', symbol: '/ɔː/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɔ.mp3', description: '长元音，如 saw', learned: false },
  { id: '8', symbol: '/ʊ/', type: 'vowel', audioUrl: '/static/audio/phonetics/ʊ.mp3', description: '短元音，如 put', learned: false },
  { id: '9', symbol: '/uː/', type: 'vowel', audioUrl: '/static/audio/phonetics/u.mp3', description: '长元音，如 too', learned: false },
  { id: '10', symbol: '/ʌ/', type: 'vowel', audioUrl: '/static/audio/phonetics/ʌ.mp3', description: '短元音，如 cup', learned: false },
  { id: '11', symbol: '/ɜː/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɜ.mp3', description: '长元音，如 bird', learned: false },
  { id: '12', symbol: '/ə/', type: 'vowel', audioUrl: '/static/audio/phonetics/ə.mp3', description: '中性元音，如 about', learned: false },
  // 双元音
  { id: '13', symbol: '/eɪ/', type: 'vowel', audioUrl: '/static/audio/phonetics/eɪ.mp3', description: '双元音，如 day', learned: false },
  { id: '14', symbol: '/aɪ/', type: 'vowel', audioUrl: '/static/audio/phonetics/aɪ.mp3', description: '双元音，如 my', learned: false },
  { id: '15', symbol: '/ɔɪ/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɔɪ.mp3', description: '双元音，如 boy', learned: false },
  { id: '16', symbol: '/aʊ/', type: 'vowel', audioUrl: '/static/audio/phonetics/aʊ.mp3', description: '双元音，如 now', learned: false },
  { id: '17', symbol: '/əʊ/', type: 'vowel', audioUrl: '/static/audio/phonetics/əʊ.mp3', description: '双元音，如 go', learned: false },
  { id: '18', symbol: '/ɪə/', type: 'vowel', audioUrl: '/static/audio/phonetics/ɪə.mp3', description: '双元音，如 here', learned: false },
  { id: '19', symbol: '/eə/', type: 'vowel', audioUrl: '/static/audio/phonetics/eə.mp3', description: '双元音，如 hair', learned: false },
  { id: '20', symbol: '/ʊə/', type: 'vowel', audioUrl: '/static/audio/phonetics/ʊə.mp3', description: '双元音，如 sure', learned: false },
])

// 辅音音标数据（28个）
const consonantSymbols = ref<PhoneticSymbol[]>([
  { id: '21', symbol: '/p/', type: 'consonant', audioUrl: '/static/audio/phonetics/p.mp3', description: '清辅音，如 pen', learned: false },
  { id: '22', symbol: '/b/', type: 'consonant', audioUrl: '/static/audio/phonetics/b.mp3', description: '浊辅音，如 big', learned: false },
  { id: '23', symbol: '/t/', type: 'consonant', audioUrl: '/static/audio/phonetics/t.mp3', description: '清辅音，如 top', learned: false },
  { id: '24', symbol: '/d/', type: 'consonant', audioUrl: '/static/audio/phonetics/d.mp3', description: '浊辅音，如 dog', learned: false },
  { id: '25', symbol: '/k/', type: 'consonant', audioUrl: '/static/audio/phonetics/k.mp3', description: '清辅音，如 cat', learned: false },
  { id: '26', symbol: '/g/', type: 'consonant', audioUrl: '/static/audio/phonetics/g.mp3', description: '浊辅音，如 go', learned: false },
  { id: '27', symbol: '/f/', type: 'consonant', audioUrl: '/static/audio/phonetics/f.mp3', description: '清辅音，如 fish', learned: false },
  { id: '28', symbol: '/v/', type: 'consonant', audioUrl: '/static/audio/phonetics/v.mp3', description: '浊辅音，如 very', learned: false },
  { id: '29', symbol: '/θ/', type: 'consonant', audioUrl: '/static/audio/phonetics/θ.mp3', description: '清辅音，如 think', learned: false },
  { id: '30', symbol: '/ð/', type: 'consonant', audioUrl: '/static/audio/phonetics/ð.mp3', description: '浊辅音，如 this', learned: false },
  { id: '31', symbol: '/s/', type: 'consonant', audioUrl: '/static/audio/phonetics/s.mp3', description: '清辅音，如 sun', learned: false },
  { id: '32', symbol: '/z/', type: 'consonant', audioUrl: '/static/audio/phonetics/z.mp3', description: '浊辅音，如 zoo', learned: false },
  { id: '33', symbol: '/ʃ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ʃ.mp3', description: '清辅音，如 ship', learned: false },
  { id: '34', symbol: '/ʒ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ʒ.mp3', description: '浊辅音，如 measure', learned: false },
  { id: '35', symbol: '/tʃ/', type: 'consonant', audioUrl: '/static/audio/phonetics/tʃ.mp3', description: '清辅音，如 chair', learned: false },
  { id: '36', symbol: '/dʒ/', type: 'consonant', audioUrl: '/static/audio/phonetics/dʒ.mp3', description: '浊辅音，如 jump', learned: false },
  { id: '37', symbol: '/m/', type: 'consonant', audioUrl: '/static/audio/phonetics/m.mp3', description: '鼻音，如 man', learned: false },
  { id: '38', symbol: '/n/', type: 'consonant', audioUrl: '/static/audio/phonetics/n.mp3', description: '鼻音，如 no', learned: false },
  { id: '39', symbol: '/ŋ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ŋ.mp3', description: '鼻音，如 sing', learned: false },
  { id: '40', symbol: '/l/', type: 'consonant', audioUrl: '/static/audio/phonetics/l.mp3', description: '边音，如 love', learned: false },
  { id: '41', symbol: '/r/', type: 'consonant', audioUrl: '/static/audio/phonetics/r.mp3', description: '颤音，如 red', learned: false },
  { id: '42', symbol: '/j/', type: 'consonant', audioUrl: '/static/audio/phonetics/j.mp3', description: '半元音，如 yes', learned: false },
  { id: '43', symbol: '/w/', type: 'consonant', audioUrl: '/static/audio/phonetics/w.mp3', description: '半元音，如 we', learned: false },
  { id: '44', symbol: '/h/', type: 'consonant', audioUrl: '/static/audio/phonetics/h.mp3', description: '清辅音，如 hat', learned: false },
  { id: '45', symbol: '/x/', type: 'consonant', audioUrl: '/static/audio/phonetics/x.mp3', description: '清辅音，如 loch', learned: false },
  { id: '46', symbol: '/ʔ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ʔ.mp3', description: '声门塞音', learned: false },
  { id: '47', symbol: '/ɾ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ɾ.mp3', description: '闪音', learned: false },
  { id: '48', symbol: '/ɹ/', type: 'consonant', audioUrl: '/static/audio/phonetics/ɹ.mp3', description: '近音，如 right', learned: false },
])

// 当前选中的标签页
const activeTab = ref('vowel')

// 音频播放上下文
let audioContext: UniApp.InnerAudioContext | null = null

// 播放音标发音
const playPhonetic = (symbol: PhoneticSymbol) => {
  try {
    // 停止之前的音频
    if (audioContext) {
      audioContext.stop()
      audioContext.destroy()
    }
    
    // 创建新的音频上下文
    audioContext = uni.createInnerAudioContext()
    audioContext.src = symbol.audioUrl
    
    // 播放音频
    audioContext.play()
    
    // 显示播放提示
    uni.showToast({
      title: `播放 ${symbol.symbol}`,
      icon: 'none',
      duration: 1000
    })
    
    // 监听播放错误
    audioContext.onError((err) => {
      console.error('音频播放失败:', err)
      uni.showToast({
        title: '音频文件不存在',
        icon: 'none'
      })
    })
  } catch (error) {
    console.error('播放音标发音失败:', error)
    uni.showToast({
      title: '播放失败',
      icon: 'none'
    })
  }
}

// 跳转到音标详情页
const goToDetail = (symbol: PhoneticSymbol) => {
  uni.navigateTo({
    url: `/pages/phonetics/detail?id=${symbol.id}&symbol=${encodeURIComponent(symbol.symbol)}`
  })
}

// 切换标签页
const switchTab = (tab: string) => {
  activeTab.value = tab
}

// 页面加载时初始化
onMounted(() => {
  console.log('音标总览页面加载完成')
})

// 页面卸载时清理音频资源
onUnmounted(() => {
  if (audioContext) {
    audioContext.destroy()
    audioContext = null
  }
})
</script>

<template>
  <view class="phonetics-container">
    <!-- 页面头部统计信息 -->
    <view class="stats-section">
      <view class="stats-card">
        <view class="stats-number">48</view>
        <view class="stats-label">国际音标</view>
      </view>
      <view class="stats-card">
        <view class="stats-number">20</view>
        <view class="stats-label">元音音标</view>
      </view>
      <view class="stats-card">
        <view class="stats-number">28</view>
        <view class="stats-label">辅音音标</view>
      </view>
    </view>

    <!-- 标签页切换 -->
    <view class="tab-section">
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'vowel' }"
        @click="switchTab('vowel')"
      >
        <text class="tab-text">元音 (20)</text>
      </view>
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'consonant' }"
        @click="switchTab('consonant')"
      >
        <text class="tab-text">辅音 (28)</text>
      </view>
    </view>

    <!-- 音标网格显示 -->
    <view class="phonetics-grid">
      <!-- 元音音标 -->
      <view v-if="activeTab === 'vowel'" class="grid-container">
        <view 
          v-for="symbol in vowelSymbols" 
          :key="symbol.id" 
          class="phonetic-item vowel-item"
          @click="goToDetail(symbol)"
        >
          <view class="phonetic-symbol">{{ symbol.symbol }}</view>
          <view class="phonetic-desc">{{ symbol.description }}</view>
          <view 
            class="play-btn"
            @click.stop="playPhonetic(symbol)"
          >
            🔊
          </view>
          <view v-if="symbol.learned" class="learned-badge">✓</view>
        </view>
      </view>

      <!-- 辅音音标 -->
      <view v-if="activeTab === 'consonant'" class="grid-container">
        <view 
          v-for="symbol in consonantSymbols" 
          :key="symbol.id" 
          class="phonetic-item consonant-item"
          @click="goToDetail(symbol)"
        >
          <view class="phonetic-symbol">{{ symbol.symbol }}</view>
          <view class="phonetic-desc">{{ symbol.description }}</view>
          <view 
            class="play-btn"
            @click.stop="playPhonetic(symbol)"
          >
            🔊
          </view>
          <view v-if="symbol.learned" class="learned-badge">✓</view>
        </view>
      </view>
    </view>

    <!-- 底部提示 -->
    <view class="tip-section">
      <text class="tip-text">💡 点击音标查看详情，点击🔊播放发音</text>
    </view>
  </view>
</template>

<style scoped>
.phonetics-container {
  min-height: 100vh;
  background: #f8f9fa;
  padding: 20rpx;
}

/* 统计信息样式 */
.stats-section {
  display: flex;
  justify-content: space-around;
  margin-bottom: 30rpx;
  padding: 0 20rpx;
}

.stats-card {
  background: white;
  border-radius: 15rpx;
  padding: 30rpx 20rpx;
  text-align: center;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
  flex: 1;
  margin: 0 10rpx;
}

.stats-number {
  font-size: 48rpx;
  font-weight: bold;
  color: #007aff;
  margin-bottom: 10rpx;
}

.stats-label {
  font-size: 24rpx;
  color: #666;
}

/* 标签页样式 */
.tab-section {
  display: flex;
  background: white;
  border-radius: 15rpx;
  margin-bottom: 30rpx;
  overflow: hidden;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
}

.tab-item {
  flex: 1;
  padding: 30rpx 20rpx;
  text-align: center;
  background: #f8f9fa;
  transition: all 0.3s ease;
}

.tab-item.active {
  background: #007aff;
}

.tab-text {
  font-size: 28rpx;
  font-weight: bold;
  color: #666;
}

.tab-item.active .tab-text {
  color: white;
}

/* 音标网格样式 */
.phonetics-grid {
  margin-bottom: 30rpx;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20rpx;
  padding: 0 10rpx;
}

.phonetic-item {
  position: relative;
  background: white;
  border-radius: 15rpx;
  padding: 30rpx 20rpx;
  text-align: center;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  min-height: 160rpx;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.phonetic-item:active {
  transform: scale(0.95);
}

.vowel-item {
  border-left: 6rpx solid #ff6b6b;
}

.consonant-item {
  border-left: 6rpx solid #4ecdc4;
}

.phonetic-symbol {
  font-size: 36rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 15rpx;
  font-family: 'Times New Roman', serif;
}

.phonetic-desc {
  font-size: 20rpx;
  color: #666;
  line-height: 1.4;
  margin-bottom: 10rpx;
}

.play-btn {
  position: absolute;
  top: 10rpx;
  right: 10rpx;
  font-size: 24rpx;
  padding: 8rpx;
  border-radius: 50%;
  background: rgba(0, 122, 255, 0.1);
  transition: all 0.3s ease;
}

.play-btn:active {
  background: rgba(0, 122, 255, 0.2);
  transform: scale(1.1);
}

.learned-badge {
  position: absolute;
  top: 10rpx;
  left: 10rpx;
  width: 32rpx;
  height: 32rpx;
  background: #4caf50;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 20rpx;
  font-weight: bold;
}

/* 提示信息样式 */
.tip-section {
  background: white;
  border-radius: 15rpx;
  padding: 30rpx;
  text-align: center;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
}

.tip-text {
  font-size: 24rpx;
  color: #666;
  line-height: 1.5;
}

/* 响应式设计 */
@media (max-width: 750rpx) {
  .grid-container {
    grid-template-columns: repeat(3, 1fr);
    gap: 15rpx;
  }
  
  .phonetic-item {
    padding: 25rpx 15rpx;
    min-height: 140rpx;
  }
  
  .phonetic-symbol {
    font-size: 32rpx;
  }
  
  .phonetic-desc {
    font-size: 18rpx;
  }
}

@media (max-width: 600rpx) {
  .grid-container {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>