<!-- 音标卡片滑动学习页面 -->
<route lang="jsonc">
{
  "style": {
    "navigationBarTitleText": "音标卡片",
    "navigationBarBackgroundColor": "#3b82f6",
    "navigationBarTextStyle": "white",
    "navigationBarHeight": "44px"
  }
}
</route>

<script lang="ts" setup>
import { computed, onMounted, ref } from 'vue'

defineOptions({
  name: 'PhoneticsCards',
})

// 当前音标索引
const currentIndex = ref(0)
// 是否显示单词列表
const showWords = ref(false)
// 滑动距离
const translateX = ref(0)
// 触摸开始位置
const startX = ref(0)
// 是否正在滑动
const isDragging = ref(false)

// 所有音标数据（扁平化处理）
const allPhonetics = ref([
  // 元音
  { symbol: '/iː/', example: 'see', chinese: '长音i', type: 'vowel', words: ['see', 'tree', 'free', 'bee', 'key', 'tea', 'sea', 'read'] },
  { symbol: '/ɪ/', example: 'sit', chinese: '短音i', type: 'vowel', words: ['sit', 'bit', 'hit', 'fit', 'big', 'pig', 'win', 'thin'] },
  { symbol: '/e/', example: 'bed', chinese: 'e音', type: 'vowel', words: ['bed', 'red', 'pen', 'ten', 'hen', 'men', 'get', 'let'] },
  { symbol: '/æ/', example: 'cat', chinese: 'a音', type: 'vowel', words: ['cat', 'bat', 'hat', 'rat', 'fat', 'mat', 'bad', 'sad'] },
  { symbol: '/ɜː/', example: 'bird', chinese: '长音er', type: 'vowel', words: ['bird', 'word', 'work', 'turn', 'burn', 'learn', 'earth', 'heard'] },
  { symbol: '/ə/', example: 'about', chinese: '弱读音', type: 'vowel', words: ['about', 'again', 'banana', 'camera', 'sofa', 'pizza', 'china', 'drama'] },
  { symbol: '/ʌ/', example: 'cup', chinese: 'a音', type: 'vowel', words: ['cup', 'but', 'cut', 'run', 'sun', 'fun', 'gun', 'bus'] },
  { symbol: '/uː/', example: 'food', chinese: '长音u', type: 'vowel', words: ['food', 'moon', 'soon', 'cool', 'pool', 'tool', 'school', 'room'] },
  { symbol: '/ʊ/', example: 'book', chinese: '短音u', type: 'vowel', words: ['book', 'look', 'good', 'foot', 'wood', 'cook', 'took', 'hook'] },
  { symbol: '/ɔː/', example: 'door', chinese: '长音o', type: 'vowel', words: ['door', 'floor', 'more', 'four', 'your', 'pour', 'store', 'before'] },
  { symbol: '/ɒ/', example: 'hot', chinese: '短音o', type: 'vowel', words: ['hot', 'pot', 'not', 'got', 'lot', 'top', 'stop', 'shop'] },
  { symbol: '/ɑː/', example: 'car', chinese: '长音a', type: 'vowel', words: ['car', 'far', 'star', 'park', 'dark', 'hard', 'card', 'start'] },
  // 双元音
  { symbol: '/eɪ/', example: 'day', chinese: 'ei音', type: 'vowel', words: ['day', 'way', 'say', 'play', 'may', 'pay', 'stay', 'today'] },
  { symbol: '/aɪ/', example: 'my', chinese: 'ai音', type: 'vowel', words: ['my', 'fly', 'try', 'buy', 'eye', 'sky', 'cry', 'why'] },
  { symbol: '/ɔɪ/', example: 'boy', chinese: 'oi音', type: 'vowel', words: ['boy', 'toy', 'joy', 'enjoy', 'voice', 'choice', 'noise', 'point'] },
  { symbol: '/aʊ/', example: 'now', chinese: 'au音', type: 'vowel', words: ['now', 'how', 'cow', 'down', 'town', 'brown', 'house', 'mouse'] },
  { symbol: '/əʊ/', example: 'go', chinese: 'ou音', type: 'vowel', words: ['go', 'no', 'so', 'home', 'phone', 'hope', 'note', 'boat'] },
  { symbol: '/ɪə/', example: 'here', chinese: 'ia音', type: 'vowel', words: ['here', 'near', 'dear', 'clear', 'year', 'beer', 'fear', 'tear'] },
  { symbol: '/eə/', example: 'hair', chinese: 'ea音', type: 'vowel', words: ['hair', 'chair', 'fair', 'pair', 'care', 'share', 'where', 'there'] },
  { symbol: '/ʊə/', example: 'sure', chinese: 'ua音', type: 'vowel', words: ['sure', 'pure', 'tour', 'poor', 'cure', 'during', 'secure', 'mature'] },
  // 辅音
  { symbol: '/p/', example: 'pen', chinese: 'p音', type: 'consonant', words: ['pen', 'pig', 'put', 'cup', 'top', 'stop', 'happy', 'apple'] },
  { symbol: '/b/', example: 'bag', chinese: 'b音', type: 'consonant', words: ['bag', 'big', 'boy', 'book', 'baby', 'table', 'maybe', 'about'] },
  { symbol: '/t/', example: 'top', chinese: 't音', type: 'consonant', words: ['top', 'ten', 'tea', 'cat', 'sit', 'water', 'better', 'little'] },
  { symbol: '/d/', example: 'dog', chinese: 'd音', type: 'consonant', words: ['dog', 'day', 'door', 'red', 'good', 'hand', 'under', 'today'] },
  { symbol: '/k/', example: 'cat', chinese: 'k音', type: 'consonant', words: ['cat', 'car', 'come', 'back', 'book', 'make', 'take', 'like'] },
  { symbol: '/g/', example: 'go', chinese: 'g音', type: 'consonant', words: ['go', 'get', 'give', 'big', 'dog', 'again', 'begin', 'together'] },
  { symbol: '/f/', example: 'fish', chinese: 'f音', type: 'consonant', words: ['fish', 'fun', 'food', 'if', 'of', 'life', 'before', 'coffee'] },
  { symbol: '/v/', example: 'very', chinese: 'v音', type: 'consonant', words: ['very', 'voice', 'love', 'give', 'have', 'live', 'seven', 'never'] },
  { symbol: '/θ/', example: 'think', chinese: 'th音(清)', type: 'consonant', words: ['think', 'three', 'thank', 'thing', 'month', 'both', 'nothing', 'everything'] },
  { symbol: '/ð/', example: 'this', chinese: 'th音(浊)', type: 'consonant', words: ['this', 'that', 'they', 'there', 'then', 'other', 'mother', 'father'] },
  { symbol: '/s/', example: 'sun', chinese: 's音', type: 'consonant', words: ['sun', 'see', 'say', 'yes', 'house', 'nice', 'place', 'class'] },
  { symbol: '/z/', example: 'zoo', chinese: 'z音', type: 'consonant', words: ['zoo', 'zero', 'his', 'is', 'has', 'these', 'please', 'because'] },
  { symbol: '/ʃ/', example: 'ship', chinese: 'sh音', type: 'consonant', words: ['ship', 'shop', 'she', 'fish', 'wish', 'finish', 'English', 'machine'] },
  { symbol: '/ʒ/', example: 'vision', chinese: 'zh音', type: 'consonant', words: ['vision', 'measure', 'pleasure', 'usual', 'television', 'decision', 'conclusion', 'garage'] },
  { symbol: '/h/', example: 'hat', chinese: 'h音', type: 'consonant', words: ['hat', 'he', 'home', 'how', 'here', 'help', 'happy', 'house'] },
  { symbol: '/tʃ/', example: 'chair', chinese: 'ch音', type: 'consonant', words: ['chair', 'child', 'much', 'each', 'teach', 'watch', 'kitchen', 'question'] },
  { symbol: '/dʒ/', example: 'jump', chinese: 'j音', type: 'consonant', words: ['jump', 'job', 'just', 'age', 'page', 'large', 'change', 'orange'] },
  { symbol: '/m/', example: 'man', chinese: 'm音', type: 'consonant', words: ['man', 'make', 'my', 'come', 'home', 'time', 'name', 'family'] },
  { symbol: '/n/', example: 'no', chinese: 'n音', type: 'consonant', words: ['no', 'new', 'name', 'can', 'one', 'then', 'when', 'open'] },
  { symbol: '/ŋ/', example: 'sing', chinese: 'ng音', type: 'consonant', words: ['sing', 'ring', 'long', 'young', 'thing', 'morning', 'evening', 'nothing'] },
  { symbol: '/l/', example: 'love', chinese: 'l音', type: 'consonant', words: ['love', 'like', 'look', 'all', 'call', 'tell', 'people', 'little'] },
  { symbol: '/r/', example: 'red', chinese: 'r音', type: 'consonant', words: ['red', 'run', 'right', 'very', 'sorry', 'three', 'from', 'great'] },
  { symbol: '/j/', example: 'yes', chinese: 'y音', type: 'consonant', words: ['yes', 'you', 'year', 'young', 'yesterday', 'yellow', 'beyond', 'beautiful'] },
  { symbol: '/w/', example: 'we', chinese: 'w音', type: 'consonant', words: ['we', 'what', 'when', 'where', 'why', 'will', 'work', 'water'] },
])

// 当前音标
const currentPhonetic = computed(() => allPhonetics.value[currentIndex.value])

// 学习进度
const learnedPhonetics = ref([])

// 页面加载时获取学习进度
onMounted(() => {
  const progress = uni.getStorageSync('phonetics_progress') || []
  learnedPhonetics.value = progress
})

// 检查音标是否已学习
const isLearned = computed(() => {
  return learnedPhonetics.value.includes(currentPhonetic.value?.symbol)
})

// 标记/取消标记学习状态
function toggleLearned() {
  const symbol = currentPhonetic.value.symbol
  if (isLearned.value) {
    // 取消标记
    learnedPhonetics.value = learnedPhonetics.value.filter(s => s !== symbol)
  }
  else {
    // 标记为已学习
    learnedPhonetics.value.push(symbol)
  }
  // 保存到本地存储
  uni.setStorageSync('phonetics_progress', learnedPhonetics.value)
}

// 音标与音频文件映射关系 (根据phonetic-chart.vue中的正确对应关系)
const phoneticAudioMap = {
  // 长元音
  '/iː/': 'Vowels_1a.mp3',
  '/uː/': 'Vowels_3a.mp3',
  '/ɑː/': 'Vowels_11a.mp3',
  '/ɔː/': 'Vowels_8a.mp3',
  '/ɜː/': 'Vowels_7a.mp3',
  // 短元音
  '/ɪ/': 'Vowels_2a.mp3',
  '/ʊ/': 'Vowels_4a.mp3',
  '/ʌ/': 'Vowels_10a.mp3',
  '/ɒ/': 'Vowels_12a.mp3',
  '/ə/': 'Vowels_6a.mp3',
  '/e/': 'Vowels_5a.mp3',
  '/æ/': 'Vowels_9a.mp3',
  // 双元音
  '/ɪə/': 'Dipthongs_1a.mp3',
  '/eɪ/': 'Dipthongs_2a.mp3',
  '/ʊə/': 'Dipthongs_3a.mp3',
  '/ɔɪ/': 'Dipthongs_4a.mp3',
  '/əʊ/': 'Dipthongs_5a.mp3',
  '/eə/': 'Dipthongs_6a.mp3',
  '/aɪ/': 'Dipthongs_7a.mp3',
  '/aʊ/': 'Dipthongs_8a.mp3',
  // 辅音
  '/p/': 'Consonants_1a.mp3',
  '/b/': 'Consonants_2a.mp3',
  '/t/': 'Consonants_3a.mp3',
  '/d/': 'Consonants_4a.mp3',
  '/tʃ/': 'Consonants_5a.mp3',
  '/dʒ/': 'Consonants_6a.mp3',
  '/k/': 'Consonants_7a.mp3',
  '/g/': 'Consonants_8a.mp3',
  '/f/': 'Consonants_9a.mp3',
  '/v/': 'Consonants_10a.mp3',
  '/θ/': 'Consonants_11a.mp3',
  '/ð/': 'Consonants_12a.mp3',
  '/s/': 'Consonants_13a.mp3',
  '/z/': 'Consonants_14a.mp3',
  '/ʃ/': 'Consonants_15a.mp3',
  '/ʒ/': 'Consonants_16a.mp3',
  '/m/': 'Consonants_17a.mp3',
  '/n/': 'Consonants_18a.mp3',
  '/ŋ/': 'Consonants_19a.mp3',
  '/h/': 'Consonants_20a.mp3',
  '/l/': 'Consonants_21a.mp3',
  '/r/': 'Consonants_22a.mp3',
  '/w/': 'Consonants_23a.mp3',
  '/j/': 'Consonants_24a.mp3',
}

// 播放音标发音
function playPhoneticSound() {
  const phonetic = currentPhonetic.value.symbol
  const audioFile = phoneticAudioMap[phonetic]

  if (!audioFile) {
    uni.showToast({
      title: '音频文件未找到',
      icon: 'none',
      duration: 1500,
    })
    return
  }

  try {
    const audioUrl = `/static/music/${audioFile}`
    const audio = uni.createInnerAudioContext()
    audio.src = audioUrl
    audio.autoplay = true

    audio.onPlay(() => {
      console.log('开始播放音标发音:', phonetic)
      uni.showToast({
        title: `播放音标 ${phonetic}`,
        icon: 'none',
        duration: 1000,
      })
    })

    audio.onError((res) => {
      console.error('音标音频播放失败:', res)
      uni.showToast({
        title: '音标发音播放失败',
        icon: 'none',
        duration: 1500,
      })
    })

    audio.onEnded(() => {
      audio.destroy()
    })
  }
  catch (error) {
    console.error('播放音标发音失败:', error)
    uni.showToast({
      title: '播放失败',
      icon: 'none',
      duration: 1500,
    })
  }
}

// 播放示例单词发音
function playPronunciation() {
  const word = currentPhonetic.value.example
  const audioUrl = `https://dict.youdao.com/dictvoice?audio=${word}&type=0` // type=0为美式发音

  // 创建音频对象
  const audio = uni.createInnerAudioContext()
  audio.src = audioUrl
  audio.autoplay = true

  audio.onPlay(() => {
    console.log('开始播放示例单词发音')
    uni.showToast({
      title: `播放 ${word} 发音`,
      icon: 'none',
      duration: 1000,
    })
  })

  audio.onError((res) => {
    console.error('音频播放失败:', res)
    uni.showToast({
      title: '发音播放失败',
      icon: 'none',
      duration: 1500,
    })
  })

  audio.onEnded(() => {
    audio.destroy()
  })
}

// 上一个音标
function prevPhonetic() {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
  else {
    currentIndex.value = allPhonetics.value.length - 1
  }
}

// 下一个音标
function nextPhonetic() {
  if (currentIndex.value < allPhonetics.value.length - 1) {
    currentIndex.value++
  }
  else {
    currentIndex.value = 0
  }
}

// 触摸开始
function onTouchStart(e) {
  startX.value = e.touches[0].clientX
  isDragging.value = true
}

// 触摸移动
function onTouchMove(e) {
  if (!isDragging.value)
    return
  const currentX = e.touches[0].clientX
  translateX.value = currentX - startX.value
}

// 触摸结束
function onTouchEnd() {
  if (!isDragging.value)
    return
  isDragging.value = false

  // 判断滑动方向和距离
  if (Math.abs(translateX.value) > 50) {
    if (translateX.value > 0) {
      // 向右滑动，显示上一个
      prevPhonetic()
    }
    else {
      // 向左滑动，显示下一个
      nextPhonetic()
    }
  }

  // 重置位移
  translateX.value = 0
}

// 切换单词列表显示
function toggleWords() {
  showWords.value = !showWords.value
}

// 播放单词发音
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

// 跳转到音标详情页
function goToDetail() {
  const phonetic = currentPhonetic.value
  uni.navigateTo({
    url: `/pages/phonetics/detail?symbol=${encodeURIComponent(phonetic.symbol)}&example=${phonetic.example}&chinese=${phonetic.chinese}&type=${phonetic.type}`,
  })
}
</script>

<template>
  <view class="min-h-screen from-blue-50 to-indigo-100 bg-gradient-to-br">
    <!-- 顶部进度指示器 -->
    <view class="px-4 pb-2 pt-4">
      <view class="mb-2 flex items-center justify-between">
        <text class="text-sm text-gray-600">
          {{ currentIndex + 1 }} / {{ allPhonetics.length }}
        </text>
        <text class="text-sm text-gray-600">
          已学习: {{ learnedPhonetics.length }}/{{ allPhonetics.length }}
        </text>
      </view>
      <view class="h-2 w-full rounded-full bg-white shadow-inner">
        <view
          class="h-2 rounded-full from-blue-500 to-indigo-500 bg-gradient-to-r transition-all duration-300"
          :style="{ width: `${((currentIndex + 1) / allPhonetics.length) * 100}%` }"
        />
      </view>
    </view>

    <!-- 音标卡片容器 -->
    <view class="px-4 py-6">
      <view
        class="relative mx-2 rounded-3xl bg-white p-8 shadow-xl transition-transform duration-300"
        :style="{ transform: `translateX(${translateX}px)` }"
        @touchstart="onTouchStart"
        @touchmove="onTouchMove"
        @touchend="onTouchEnd"
      >
        <!-- 音标类型标识 -->
        <view class="absolute right-4 top-4">
          <view
            class="rounded-full px-3 py-1 text-xs font-medium"
            :class="{
              'bg-red-100 text-red-600': currentPhonetic.type === 'vowel',
              'bg-blue-100 text-blue-600': currentPhonetic.type === 'consonant',
            }"
          >
            {{ currentPhonetic.type === 'vowel' ? '元音' : '辅音' }}
          </view>
        </view>

        <!-- 学习状态标识 -->
        <view v-if="isLearned" class="absolute left-4 top-4">
          <view class="h-8 w-8 flex items-center justify-center rounded-full bg-green-500">
            <text class="text-sm text-white">
              ✓
            </text>
          </view>
        </view>

        <!-- 音标符号 -->
        <view class="mb-8 text-center">
          <view
            class="mb-4 cursor-pointer text-6xl text-blue-600 font-bold transition-transform active:scale-95"
            @click="playPhoneticSound"
          >
            {{ currentPhonetic.symbol }}
          </view>
          <view class="mb-3 text-xs text-gray-400">
            点击音标播放发音
          </view>
          <view class="mb-2 text-lg text-gray-600">
            {{ currentPhonetic.chinese }}
          </view>
          <view class="text-xl text-gray-800 font-medium">
            示例: {{ currentPhonetic.example }}
          </view>
        </view>

        <!-- 操作按钮 -->
        <view class="mb-6 flex justify-center space-x-4">
          <button
            class="rounded-xl bg-blue-500 px-6 py-3 text-white font-medium shadow-lg transition-transform active:scale-95"
            @click="playPronunciation"
          >
            🔊 播放发音
          </button>
          <button
            class="rounded-xl px-6 py-3 font-medium shadow-lg transition-transform active:scale-95"
            :class="{
              'bg-green-500 text-white': isLearned,
              'bg-gray-200 text-gray-700': !isLearned,
            }"
            @click="toggleLearned"
          >
            {{ isLearned ? '✓ 已掌握' : '标记掌握' }}
          </button>
        </view>

        <!-- 查看详情按钮 -->
        <view class="mb-4 text-center">
          <button
            class="rounded-xl bg-indigo-500 px-8 py-3 text-white font-medium shadow-lg transition-transform active:scale-95"
            @click="goToDetail"
          >
            📖 查看详情
          </button>
        </view>

        <!-- 滑动提示 -->
        <view class="text-center text-sm text-gray-400">
          ← 左右滑动切换音标 →
        </view>
      </view>
    </view>

    <!-- 导航按钮 -->
    <view class="mb-6 flex justify-between px-8">
      <button
        class="h-12 w-12 flex items-center justify-center rounded-full bg-white shadow-lg transition-transform active:scale-95"
        @click="prevPhonetic"
      >
        <text class="text-xl text-blue-500">
          ‹
        </text>
      </button>
      <button
        class="h-12 w-12 flex items-center justify-center rounded-full bg-white shadow-lg transition-transform active:scale-95"
        @click="nextPhonetic"
      >
        <text class="text-xl text-blue-500">
          ›
        </text>
      </button>
    </view>

    <!-- 单词练习区域 -->
    <view class="px-4 pb-6">
      <view class="overflow-hidden rounded-2xl bg-white shadow-lg">
        <!-- 单词列表标题 -->
        <view
          class="flex cursor-pointer items-center justify-between from-indigo-400 to-purple-400 bg-gradient-to-r px-4 py-2"
          @click="toggleWords"
        >
          <text class="text-sm text-white font-medium">
            相关单词练习
          </text>
          <text class="text-sm text-white">
            {{ showWords ? '▲' : '▼' }}
          </text>
        </view>

        <!-- 单词网格 -->
        <view v-if="showWords" class="p-4">
          <view class="grid grid-cols-2 gap-3">
            <view
              v-for="(word, index) in currentPhonetic.words"
              :key="index"
              class="border border-gray-200 rounded-lg bg-gray-50 p-3 text-center transition-colors active:bg-gray-100"
              @click="playWordPronunciation(word)"
            >
              <text class="text-gray-800 font-medium">
                {{ word }}
              </text>
              <view class="mt-1 text-xs text-gray-500">
                点击播放
              </view>
            </view>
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

.gap-3 {
  gap: 0.75rem;
}

.space-x-4 > * + * {
  margin-left: 1rem;
}

/* 渐变背景 */
.bg-gradient-to-br {
  background: linear-gradient(to bottom right, #eff6ff, #e0e7ff);
}

.bg-gradient-to-r {
  background: linear-gradient(to right, var(--tw-gradient-stops));
}

.from-blue-50 {
  --tw-gradient-from: #eff6ff;
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to, rgba(239, 246, 255, 0));
}

.to-indigo-100 {
  --tw-gradient-to: #e0e7ff;
}

.from-blue-500 {
  --tw-gradient-from: #3b82f6;
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to, rgba(59, 130, 246, 0));
}

.to-indigo-500 {
  --tw-gradient-to: #6366f1;
}

.from-indigo-500 {
  --tw-gradient-from: #6366f1;
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to, rgba(99, 102, 241, 0));
}

.to-purple-500 {
  --tw-gradient-to: #8b5cf6;
}
</style>
