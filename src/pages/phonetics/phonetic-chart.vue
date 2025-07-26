<script>
export default {
  data() {
    return {
      isPlaying: false,
      currentPhonetic: '',
      audioContext: null,

      // 长元音 (根据README文档正确对应关系)
      longVowels: [
        { symbol: 'iː', example: 'see', audioFile: 'Vowels_1a.mp3' },
        { symbol: 'uː', example: 'too', audioFile: 'Vowels_3a.mp3' },
        { symbol: 'ɑː', example: 'car', audioFile: 'Vowels_11a.mp3' },
        { symbol: 'ɔː', example: 'saw', audioFile: 'Vowels_8a.mp3' },
        { symbol: 'ɜː', example: 'her', audioFile: 'Vowels_7a.mp3' },
      ],

      // 短元音 (根据README文档正确对应关系)
      shortVowels: [
        { symbol: 'ɪ', example: 'sit', audioFile: 'Vowels_2a.mp3' },
        { symbol: 'ʊ', example: 'put', audioFile: 'Vowels_4a.mp3' },
        { symbol: 'ʌ', example: 'cup', audioFile: 'Vowels_10a.mp3' },
        { symbol: 'ɒ', example: 'hot', audioFile: 'Vowels_12a.mp3' },
        { symbol: 'ə', example: 'about', audioFile: 'Vowels_6a.mp3' },
        { symbol: 'e', example: 'pen', audioFile: 'Vowels_5a.mp3' },
        { symbol: 'æ', example: 'cat', audioFile: 'Vowels_9a.mp3' },
      ],

      // 双元音 (根据图片标注：1,3,7,4,5,6,8,2号)
      diphthongs: [
        { symbol: 'ɪə', example: 'here', audioFile: 'Dipthongs_1a.mp3' },
        { symbol: 'ʊə', example: 'sure', audioFile: 'Dipthongs_3a.mp3' },
        { symbol: 'aɪ', example: 'my', audioFile: 'Dipthongs_7a.mp3' },
        { symbol: 'ɔɪ', example: 'boy', audioFile: 'Dipthongs_4a.mp3' },
        { symbol: 'eʊ', example: 'go', audioFile: 'Dipthongs_5a.mp3' },
        { symbol: 'eə', example: 'hair', audioFile: 'Dipthongs_6a.mp3' },
        { symbol: 'aʊ', example: 'now', audioFile: 'Dipthongs_8a.mp3' },
        { symbol: 'eɪ', example: 'day', audioFile: 'Dipthongs_2a.mp3' },
      ],

      // 清辅音 (根据图片标注：1,3,5,7,9,11,13,15号)
      voicelessConsonants: [
        { symbol: 'p', example: 'pen', audioFile: 'Consonants_1a.mp3' },
        { symbol: 't', example: 'ten', audioFile: 'Consonants_3a.mp3' },
        { symbol: 'tʃ', example: 'chair', audioFile: 'Consonants_5a.mp3' },
        { symbol: 'k', example: 'key', audioFile: 'Consonants_7a.mp3' },
        { symbol: 'f', example: 'fish', audioFile: 'Consonants_9a.mp3' },
        { symbol: 'θ', example: 'think', audioFile: 'Consonants_11a.mp3' },
        { symbol: 's', example: 'see', audioFile: 'Consonants_13a.mp3' },
        { symbol: 'ʃ', example: 'she', audioFile: 'Consonants_15a.mp3' },
      ],

      // 浊辅音 (根据图片标注：2,4,6,8,10,12,14,16号)
      voicedConsonants: [
        { symbol: 'b', example: 'bed', audioFile: 'Consonants_2a.mp3' },
        { symbol: 'd', example: 'dog', audioFile: 'Consonants_4a.mp3' },
        { symbol: 'dʒ', example: 'jump', audioFile: 'Consonants_6a.mp3' },
        { symbol: 'g', example: 'go', audioFile: 'Consonants_8a.mp3' },
        { symbol: 'v', example: 'very', audioFile: 'Consonants_10a.mp3' },
        { symbol: 'ð', example: 'this', audioFile: 'Consonants_12a.mp3' },
        { symbol: 'z', example: 'zoo', audioFile: 'Consonants_14a.mp3' },
        { symbol: 'ʒ', example: 'vision', audioFile: 'Consonants_16a.mp3' },
      ],

      // 其他辅音 (根据图片标注：17,18,19,20,21,22,23,24号)
      otherConsonants: [
        { symbol: 'm', example: 'man', audioFile: 'Consonants_17a.mp3' },
        { symbol: 'n', example: 'no', audioFile: 'Consonants_18a.mp3' },
        { symbol: 'ŋ', example: 'sing', audioFile: 'Consonants_19a.mp3' },
        { symbol: 'h', example: 'hat', audioFile: 'Consonants_20a.mp3' },
        { symbol: 'l', example: 'let', audioFile: 'Consonants_21a.mp3' },
        { symbol: 'r', example: 'red', audioFile: 'Consonants_22a.mp3' },
        { symbol: 'w', example: 'we', audioFile: 'Consonants_23a.mp3' },
        { symbol: 'j', example: 'yes', audioFile: 'Consonants_24a.mp3' },
      ],
    }
  },

  methods: {
    // 播放音标发音
    async playPhonetic(symbol, audioFile) {
      if (this.isPlaying)
        return

      this.isPlaying = true
      this.currentPhonetic = symbol

      try {
        if (!audioFile) {
          throw new Error('音频文件未找到')
        }

        // 使用本地音频文件
        const audioUrl = `/static/music/${audioFile}`

        const audioContext = uni.createInnerAudioContext()
        audioContext.src = audioUrl
        audioContext.autoplay = true

        audioContext.onPlay(() => {
          console.log('开始播放音标:', symbol)
        })

        audioContext.onEnded(() => {
          this.isPlaying = false
          this.currentPhonetic = ''
          audioContext.destroy()
        })

        audioContext.onError((res) => {
          console.error('音频播放失败:', res)
          this.isPlaying = false
          this.currentPhonetic = ''
          audioContext.destroy()

          uni.showToast({
            title: '音频文件未找到',
            icon: 'none',
          })
        })
      }
      catch (error) {
        console.error('播放音标发音失败:', error)
        this.isPlaying = false
        this.currentPhonetic = ''

        uni.showToast({
          title: '播放失败',
          icon: 'none',
        })
      }
    },
  },

  onLoad() {
    console.log('音标发音表页面加载完成')
  },
}
</script>

<template>
  <view class="phonetic-chart">
    <!-- 导航栏 -->
    <view class="navbar">
      <text class="title">
        英语音标发音表
      </text>
      <text class="subtitle">
        点击音标播放发音
      </text>
    </view>

    <!-- 音标表容器 -->
    <view class="chart-container">
      <!-- 元音区域 -->
      <view class="vowel-section">
        <view class="section-label">
          元音
        </view>

        <!-- 长元音 -->
        <view class="vowel-group">
          <view class="group-label">
            长元音
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in longVowels" :key="phonetic.symbol" class="vowel phonetic-item"
              @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>

        <!-- 短元音 -->
        <view class="vowel-group">
          <view class="group-label">
            短元音
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in shortVowels" :key="phonetic.symbol" class="phonetic-item vowel"
              @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>

        <!-- 双元音 -->
        <view class="vowel-group">
          <view class="group-label">
            双元音
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in diphthongs" :key="phonetic.symbol" class="phonetic-item vowel"
              @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>
      </view>

      <!-- 辅音区域 -->
      <view class="consonant-section">
        <view class="section-label">
          辅音
        </view>

        <!-- 清辅音 -->
        <view class="consonant-group">
          <view class="group-label">
            清辅音
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in voicelessConsonants" :key="phonetic.symbol"
              class="phonetic-item consonant voiceless" @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>

        <!-- 浊辅音 -->
        <view class="consonant-group">
          <view class="group-label">
            浊辅音
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in voicedConsonants" :key="phonetic.symbol" class="phonetic-item consonant voiced"
              @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>

        <!-- 其他辅音 -->
        <view class="consonant-group">
          <view class="group-label">
            其他
          </view>
          <view class="phonetic-row">
            <view
              v-for="phonetic in otherConsonants" :key="phonetic.symbol" class="phonetic-item consonant other"
              @click="playPhonetic(phonetic.symbol, phonetic.audioFile)"
            >
              <text class="symbol">
                {{ phonetic.symbol }}
              </text>
              <text class="example">
                {{ phonetic.example }}
              </text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 播放状态提示 -->
    <view v-if="isPlaying" class="playing-indicator">
      <text>正在播放: {{ currentPhonetic }}</text>
    </view>
  </view>
</template>

<style scoped>
.phonetic-chart {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 0;
}

.navbar {
  background: rgba(255, 255, 255, 0.95);
  padding: 44px 20px 20px;
  text-align: center;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.title {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  display: block;
  margin-bottom: 8px;
}

.subtitle {
  font-size: 14px;
  color: #666;
  display: block;
}

.chart-container {
  padding: 20px;
}

.vowel-section,
.consonant-section {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.section-label {
  font-size: 20px;
  font-weight: bold;
  color: #333;
  text-align: center;
  margin-bottom: 20px;
  padding: 10px;
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  border-radius: 10px;
}

.vowel-group,
.consonant-group {
  margin-bottom: 20px;
}

.group-label {
  font-size: 16px;
  font-weight: bold;
  color: #555;
  margin-bottom: 12px;
  padding: 8px 12px;
  background: #f8f9fa;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.phonetic-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: flex-start;
}

.phonetic-item {
  min-width: 80px;
  height: 80px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  position: relative;
  overflow: hidden;
}

.phonetic-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.phonetic-item:active {
  transform: scale(0.95);
}

/* 元音样式 */
.vowel {
  background: linear-gradient(135deg, #84fab0 0%, #8fd3f4 100%);
}

/* 辅音样式 */
.consonant.voiceless {
  background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
}

.consonant.voiced {
  background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
}

.consonant.other {
  background: linear-gradient(135deg, #e0c3fc 0%, #9bb5ff 100%);
}

.symbol {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  margin-bottom: 4px;
}

.example {
  font-size: 12px;
  color: #666;
  text-align: center;
}

.playing-indicator {
  position: fixed;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 12px 20px;
  border-radius: 25px;
  font-size: 14px;
  z-index: 1000;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% {
    opacity: 0.8;
  }

  50% {
    opacity: 1;
  }

  100% {
    opacity: 0.8;
  }
}

/* 响应式设计 */
@media (max-width: 750px) {
  .phonetic-item {
    min-width: 70px;
    height: 70px;
  }

  .symbol {
    font-size: 20px;
  }

  .example {
    font-size: 10px;
  }
}
</style>
