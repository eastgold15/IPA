<!-- 26个字母发音学习页面 -->
<route lang="jsonc">
{
  "style": {
    "navigationBarTitleText": "字母发音",
    "navigationBarBackgroundColor": "#10b981",
    "navigationBarTextStyle": "white",
    "navigationBarHeight": "44px"
  }
}
</route>

<script lang="ts" setup>
import { computed, onMounted, ref } from 'vue'

defineOptions({
  name: 'AlphabetPronunciation',
})

// 26个字母数据，包含字母、音标和示例单词
const alphabetData = ref([
  { letter: 'A', phonetic: '/eɪ/', example: 'apple', chinese: 'ei音' },
  { letter: 'B', phonetic: '/biː/', example: 'book', chinese: 'bi音' },
  { letter: 'C', phonetic: '/siː/', example: 'cat', chinese: 'si音' },
  { letter: 'D', phonetic: '/diː/', example: 'dog', chinese: 'di音' },
  { letter: 'E', phonetic: '/iː/', example: 'egg', chinese: 'i音' },
  { letter: 'F', phonetic: '/ef/', example: 'fish', chinese: 'ef音' },
  { letter: 'G', phonetic: '/dʒiː/', example: 'good', chinese: 'ji音' },
  { letter: 'H', phonetic: '/eɪtʃ/', example: 'hat', chinese: 'eich音' },
  { letter: 'I', phonetic: '/aɪ/', example: 'ice', chinese: 'ai音' },
  { letter: 'J', phonetic: '/dʒeɪ/', example: 'jump', chinese: 'jei音' },
  { letter: 'K', phonetic: '/keɪ/', example: 'key', chinese: 'kei音' },
  { letter: 'L', phonetic: '/el/', example: 'love', chinese: 'el音' },
  { letter: 'M', phonetic: '/em/', example: 'man', chinese: 'em音' },
  { letter: 'N', phonetic: '/en/', example: 'new', chinese: 'en音' },
  { letter: 'O', phonetic: '/əʊ/', example: 'open', chinese: 'ou音' },
  { letter: 'P', phonetic: '/piː/', example: 'pen', chinese: 'pi音' },
  { letter: 'Q', phonetic: '/kjuː/', example: 'queen', chinese: 'kju音' },
  { letter: 'R', phonetic: '/ɑː/', example: 'red', chinese: 'a音' },
  { letter: 'S', phonetic: '/es/', example: 'sun', chinese: 'es音' },
  { letter: 'T', phonetic: '/tiː/', example: 'tea', chinese: 'ti音' },
  { letter: 'U', phonetic: '/juː/', example: 'use', chinese: 'ju音' },
  { letter: 'V', phonetic: '/viː/', example: 'very', chinese: 'vi音' },
  { letter: 'W', phonetic: '/ˈdʌbljuː/', example: 'water', chinese: 'dablju音' },
  { letter: 'X', phonetic: '/eks/', example: 'box', chinese: 'eks音' },
  { letter: 'Y', phonetic: '/waɪ/', example: 'yes', chinese: 'wai音' },
  { letter: 'Z', phonetic: '/ziː/', example: 'zoo', chinese: 'zi音' },
])

// 学习进度
const learnedLetters = ref([])

// 页面加载时获取学习进度
onMounted(() => {
  const progress = uni.getStorageSync('alphabet_progress') || []
  learnedLetters.value = progress
})

// 检查字母是否已学习
function isLetterLearned(letter) {
  return learnedLetters.value.includes(letter)
}

// 标记/取消标记学习状态
function toggleLetterLearned(letter) {
  if (isLetterLearned(letter)) {
    // 取消标记
    learnedLetters.value = learnedLetters.value.filter(l => l !== letter)
  }
  else {
    // 标记为已学习
    learnedLetters.value.push(letter)
  }
  // 保存到本地存储
  uni.setStorageSync('alphabet_progress', learnedLetters.value)
}

// 播放字母发音
function playLetterPronunciation(letter) {
  const audioUrl = `https://dict.youdao.com/dictvoice?audio=${letter}&type=0` // type=0为美式发音

  // 创建音频对象
  const audio = uni.createInnerAudioContext()
  audio.src = audioUrl
  audio.autoplay = true

  audio.onPlay(() => {
    console.log('开始播放字母发音:', letter)
    uni.showToast({
      title: `播放字母 ${letter}`,
      icon: 'none',
      duration: 800,
    })
  })

  audio.onError((res) => {
    console.error('字母音频播放失败:', res)
    uni.showToast({
      title: '字母发音播放失败',
      icon: 'none',
      duration: 1000,
    })
  })

  audio.onEnded(() => {
    audio.destroy()
  })
}

// 播放示例单词发音
function playWordPronunciation(word) {
  const audioUrl = `https://dict.youdao.com/dictvoice?audio=${word}&type=0` // type=0为美式发音

  // 创建音频对象
  const audio = uni.createInnerAudioContext()
  audio.src = audioUrl
  audio.autoplay = true

  audio.onPlay(() => {
    console.log('开始播放单词发音:', word)
    uni.showToast({
      title: `播放 ${word}`,
      icon: 'none',
      duration: 800,
    })
  })

  audio.onError((res) => {
    console.error('单词音频播放失败:', res)
    uni.showToast({
      title: '单词发音播放失败',
      icon: 'none',
      duration: 1000,
    })
  })

  audio.onEnded(() => {
    audio.destroy()
  })
}

// 计算学习进度
const learningProgress = computed(() => {
  return Math.round((learnedLetters.value.length / alphabetData.value.length) * 100)
})
</script>

<template>
  <view class="min-h-screen from-green-50 to-emerald-100 bg-gradient-to-br">
    <!-- 顶部进度统计 -->
    <view class="px-4 pb-6 pt-4">
      <view class="rounded-2xl bg-white p-4 shadow-lg">
        <view class="mb-3 flex items-center justify-between">
          <text class="text-lg text-gray-800 font-semibold">
            字母发音学习
          </text>
          <text class="text-sm text-gray-600">
            {{ learnedLetters.length }}/26
          </text>
        </view>
        <view class="h-3 w-full rounded-full bg-gray-200">
          <view
            class="h-3 rounded-full from-green-500 to-emerald-500 bg-gradient-to-r transition-all duration-500"
            :style="{ width: `${learningProgress}%` }"
          />
        </view>
        <view class="mt-2 text-center">
          <text class="text-sm text-gray-600">
            学习进度: {{ learningProgress }}%
          </text>
        </view>
      </view>
    </view>

    <!-- 字母网格 -->
    <view class="px-4 pb-6">
      <view class="grid grid-cols-2 gap-4">
        <view
          v-for="(item, index) in alphabetData" :key="index"
          class="relative overflow-hidden rounded-2xl bg-white p-4 shadow-lg"
        >
          <!-- 学习状态标识 -->
          <view v-if="isLetterLearned(item.letter)" class="absolute right-3 top-3">
            <view class="h-6 w-6 flex items-center justify-center rounded-full bg-green-500">
              <text class="text-xs text-white">
                ✓
              </text>
            </view>
          </view>

          <!-- 字母和音标 -->
          <view class="mb-4 text-center">
            <view
              class="mb-2 cursor-pointer text-4xl text-green-600 font-bold transition-transform active:scale-95"
              @click="playLetterPronunciation(item.letter)"
            >
              {{ item.letter }}
            </view>
            <view class="mb-1 text-lg text-gray-600">
              {{ item.phonetic }}
            </view>
            <view class="text-sm text-gray-500">
              {{ item.chinese }}
            </view>
          </view>

          <!-- 示例单词 -->
          <view class="mb-4 text-center">
            <text class="mb-1 block text-xs text-gray-400">
              示例单词
            </text>
            <view
              class="cursor-pointer rounded-lg bg-gray-50 px-3 py-2 text-base text-gray-800 font-medium transition-transform active:scale-95"
              @click="playWordPronunciation(item.example)"
            >
              {{ item.example }}
            </view>
            <text class="mt-1 text-xs text-gray-400">
              点击播放
            </text>
          </view>

          <!-- 操作按钮 -->
          <view class="flex justify-center space-x-2">
            <button
              class="rounded-lg px-3 py-2 text-xs font-medium shadow-sm transition-transform active:scale-95"
              :class="{
                'bg-green-500 text-white': isLetterLearned(item.letter),
                'bg-gray-200 text-gray-700': !isLetterLearned(item.letter),
              }" @click="toggleLetterLearned(item.letter)"
            >
              {{ isLetterLearned(item.letter) ? '✓ 已掌握' : '标记掌握' }}
            </button>
          </view>
        </view>
      </view>
    </view>

    <!-- 学习提示 -->
    <view class="px-4 pb-8">
      <view class="rounded-2xl bg-white p-4 shadow-lg">
        <view class="text-center">
          <text class="text-sm text-gray-600">
            💡 学习提示
          </text>
          <view class="mt-2 text-xs text-gray-500 leading-relaxed">
            • 点击字母播放字母发音\n• 点击示例单词播放单词发音\n• 通过字母发音学习相关音标\n• 标记已掌握的字母追踪学习进度
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<style scoped>
/* 网格布局样式 */
.grid {
  display: grid;
}

.grid-cols-2 {
  grid-template-columns: repeat(2, 1fr);
}

.gap-4 {
  gap: 1rem;
}

.space-x-2 > * + * {
  margin-left: 0.5rem;
}

/* 响应式调整 */
@media (min-width: 768px) {
  .grid-cols-2 {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1024px) {
  .grid-cols-2 {
    grid-template-columns: repeat(4, 1fr);
  }
}
</style>
