<!-- 音标总览页面 -->
<route lang="jsonc">
{
  "style": {
    "navigationBarTitleText": "音标学习",
    "navigationBarBackgroundColor": "#3b82f6",
    "navigationBarTextStyle": "white",
    "navigationBarHeight": "44px"
  }
}
</route>

<script lang="ts" setup>
defineOptions({
  name: 'PhoneticsList',
})

// 音标数据 - 48个国际音标
const phoneticsData = ref([
  // 元音 (20个)
  {
    category: '单元音 - 前元音',
    phonetics: [
      { symbol: '/iː/', example: 'see', chinese: '长音i', type: 'vowel' },
      { symbol: '/ɪ/', example: 'sit', chinese: '短音i', type: 'vowel' },
      { symbol: '/e/', example: 'bed', chinese: 'e音', type: 'vowel' },
      { symbol: '/æ/', example: 'cat', chinese: 'a音', type: 'vowel' },
    ],
  },
  {
    category: '单元音 - 中元音',
    phonetics: [
      { symbol: '/ɜː/', example: 'bird', chinese: '长音er', type: 'vowel' },
      { symbol: '/ə/', example: 'about', chinese: '弱读音', type: 'vowel' },
      { symbol: '/ʌ/', example: 'cup', chinese: 'a音', type: 'vowel' },
    ],
  },
  {
    category: '单元音 - 后元音',
    phonetics: [
      { symbol: '/uː/', example: 'food', chinese: '长音u', type: 'vowel' },
      { symbol: '/ʊ/', example: 'book', chinese: '短音u', type: 'vowel' },
      { symbol: '/ɔː/', example: 'door', chinese: '长音o', type: 'vowel' },
      { symbol: '/ɒ/', example: 'hot', chinese: '短音o', type: 'vowel' },
      { symbol: '/ɑː/', example: 'car', chinese: '长音a', type: 'vowel' },
    ],
  },
  {
    category: '双元音',
    phonetics: [
      { symbol: '/eɪ/', example: 'day', chinese: 'ei音', type: 'vowel' },
      { symbol: '/aɪ/', example: 'my', chinese: 'ai音', type: 'vowel' },
      { symbol: '/ɔɪ/', example: 'boy', chinese: 'oi音', type: 'vowel' },
      { symbol: '/aʊ/', example: 'now', chinese: 'au音', type: 'vowel' },
      { symbol: '/əʊ/', example: 'go', chinese: 'ou音', type: 'vowel' },
      { symbol: '/ɪə/', example: 'here', chinese: 'ia音', type: 'vowel' },
      { symbol: '/eə/', example: 'hair', chinese: 'ea音', type: 'vowel' },
      { symbol: '/ʊə/', example: 'sure', chinese: 'ua音', type: 'vowel' },
    ],
  },
  // 辅音 (28个)
  {
    category: '爆破音',
    phonetics: [
      { symbol: '/p/', example: 'pen', chinese: 'p音', type: 'consonant' },
      { symbol: '/b/', example: 'bag', chinese: 'b音', type: 'consonant' },
      { symbol: '/t/', example: 'top', chinese: 't音', type: 'consonant' },
      { symbol: '/d/', example: 'dog', chinese: 'd音', type: 'consonant' },
      { symbol: '/k/', example: 'cat', chinese: 'k音', type: 'consonant' },
      { symbol: '/g/', example: 'go', chinese: 'g音', type: 'consonant' },
    ],
  },
  {
    category: '摩擦音',
    phonetics: [
      { symbol: '/f/', example: 'fish', chinese: 'f音', type: 'consonant' },
      { symbol: '/v/', example: 'very', chinese: 'v音', type: 'consonant' },
      { symbol: '/θ/', example: 'think', chinese: 'th音(清)', type: 'consonant' },
      { symbol: '/ð/', example: 'this', chinese: 'th音(浊)', type: 'consonant' },
      { symbol: '/s/', example: 'sun', chinese: 's音', type: 'consonant' },
      { symbol: '/z/', example: 'zoo', chinese: 'z音', type: 'consonant' },
      { symbol: '/ʃ/', example: 'ship', chinese: 'sh音', type: 'consonant' },
      { symbol: '/ʒ/', example: 'vision', chinese: 'zh音', type: 'consonant' },
      { symbol: '/h/', example: 'hat', chinese: 'h音', type: 'consonant' },
    ],
  },
  {
    category: '破擦音',
    phonetics: [
      { symbol: '/tʃ/', example: 'chair', chinese: 'ch音', type: 'consonant' },
      { symbol: '/dʒ/', example: 'jump', chinese: 'j音', type: 'consonant' },
      { symbol: '/tr/', example: 'tree', chinese: 'tr音', type: 'consonant' },
      { symbol: '/dr/', example: 'dream', chinese: 'dr音', type: 'consonant' },
      { symbol: '/ts/', example: 'cats', chinese: 'ts音', type: 'consonant' },
      { symbol: '/dz/', example: 'beds', chinese: 'dz音', type: 'consonant' },
    ],
  },
  {
    category: '鼻音',
    phonetics: [
      { symbol: '/m/', example: 'man', chinese: 'm音', type: 'consonant' },
      { symbol: '/n/', example: 'no', chinese: 'n音', type: 'consonant' },
      { symbol: '/ŋ/', example: 'sing', chinese: 'ng音', type: 'consonant' },
    ],
  },
  {
    category: '舌侧音',
    phonetics: [
      { symbol: '/l/', example: 'love', chinese: 'l音', type: 'consonant' },
    ],
  },
  {
    category: '半元音',
    phonetics: [
      { symbol: '/r/', example: 'red', chinese: 'r音', type: 'consonant' },
      { symbol: '/j/', example: 'yes', chinese: 'y音', type: 'consonant' },
      { symbol: '/w/', example: 'we', chinese: 'w音', type: 'consonant' },
    ],
  },
])

// 学习进度
const learnedPhonetics = ref([])

// 页面加载时获取学习进度
onLoad(() => {
  const progress = uni.getStorageSync('phonetics_progress') || []
  learnedPhonetics.value = progress
  console.log('已学习的音标:', progress)
})

// 检查音标是否已学习
function isLearned(symbol) {
  return learnedPhonetics.value.includes(symbol)
}

// 音标与音频文件映射关系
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
  // 其他辅音组合
  '/tr/': 'Consonants_22a.mp3', // 使用r音
  '/dr/': 'Consonants_22a.mp3', // 使用r音
  '/ts/': 'Consonants_13a.mp3', // 使用s音
  '/dz/': 'Consonants_14a.mp3', // 使用z音
}

// 播放音标发音
async function playPhonetic(symbol) {
  const audioFile = phoneticAudioMap[symbol]
  if (!audioFile) {
    uni.showToast({
      title: '音频文件未找到',
      icon: 'none',
    })
    return
  }

  try {
    const audioUrl = `/static/music/${audioFile}`
    const audioContext = uni.createInnerAudioContext()
    audioContext.src = audioUrl
    audioContext.autoplay = true

    audioContext.onPlay(() => {
      console.log('开始播放音标:', symbol)
    })

    audioContext.onEnded(() => {
      audioContext.destroy()
    })

    audioContext.onError((res) => {
      console.error('音频播放失败:', res)
      audioContext.destroy()
      uni.showToast({
        title: '播放失败',
        icon: 'none',
      })
    })
  }
  catch (error) {
    console.error('播放音标发音失败:', error)
    uni.showToast({
      title: '播放失败',
      icon: 'none',
    })
  }
}

// 跳转到音标详情页
function goToDetail(phonetic) {
  uni.navigateTo({
    url: `/pages/phonetics/detail?symbol=${encodeURIComponent(phonetic.symbol)}&example=${phonetic.example}&chinese=${phonetic.chinese}&type=${phonetic.type}`,
  })
}

// 获取分类统计
function getCategoryStats(category) {
  const total = category.phonetics.length
  const learned = category.phonetics.filter(p => isLearned(p.symbol)).length
  return { total, learned, progress: Math.round((learned / total) * 100) }
}
</script>

<template>
  <view class="min-h-screen bg-gray-50">
    <!-- 顶部统计卡片 -->
    <view class="mx-4 mt-4 rounded-2xl bg-white p-4 shadow-sm">
      <view class="text-center">
        <view class="mb-1 text-2xl text-blue-600 font-bold">
          {{ learnedPhonetics.length }}/48
        </view>
        <view class="mb-3 text-sm text-gray-600">
          已掌握音标
        </view>
        <view class="h-2 w-full rounded-full bg-gray-200">
          <view
            class="h-2 rounded-full bg-blue-600 transition-all duration-300"
            :style="{ width: `${(learnedPhonetics.length / 48) * 100}%` }"
          />
        </view>
      </view>
    </view>

    <!-- 音标分类列表 -->
    <view class="px-4 pb-4">
      <view
        v-for="(category, index) in phoneticsData" :key="index"
        class="mt-4 overflow-hidden rounded-2xl bg-white shadow-sm"
      >
        <!-- 分类标题 -->
        <view class="from-blue-500 to-blue-600 bg-gradient-to-r px-4 py-3">
          <view class="flex items-center justify-between">
            <view class="text-white font-semibold">
              {{ category.category }}
            </view>
            <view class="text-sm text-white">
              {{ getCategoryStats(category).learned }}/{{ getCategoryStats(category).total }}
            </view>
          </view>
          <view class="mt-2 h-1 w-full rounded-full bg-blue-400">
            <view
              class="h-1 rounded-full bg-white transition-all duration-300"
              :style="{ width: `${getCategoryStats(category).progress}%` }"
            />
          </view>
        </view>

        <!-- 音标网格 -->
        <view class="p-4">
          <view class="grid grid-cols-2 gap-3">
            <view
              v-for="(phonetic, pIndex) in category.phonetics" :key="pIndex"
              class="relative border-2 rounded-xl bg-gray-50 p-4 transition-all duration-200" :class="{
                'border-green-300 bg-green-50': isLearned(phonetic.symbol),
                'border-gray-200 hover:border-blue-300': !isLearned(phonetic.symbol),
              }" @click="goToDetail(phonetic)"
            >
              <!-- 已学习标识 -->
              <view
                v-if="isLearned(phonetic.symbol)"
                class="absolute h-6 w-6 flex items-center justify-center rounded-full bg-green-500 -right-1 -top-1"
              >
                <text class="text-xs text-white">
                  ✓
                </text>
              </view>

              <!-- 音标符号 -->
              <view class="mb-2 text-center">
                <view
                  class="mb-1 cursor-pointer text-2xl text-blue-600 font-bold transition-transform active:scale-95"
                  @click.stop="playPhonetic(phonetic.symbol)"
                >
                  {{ phonetic.symbol }}
                </view>
                <view class="mb-1 text-xs text-gray-400">
                  点击音标播放发音
                </view>
                <view class="text-xs text-gray-500">
                  {{ phonetic.chinese }}
                </view>
              </view>

              <!-- 示例单词 -->
              <view class="text-center">
                <view class="text-sm text-gray-700 font-medium">
                  {{ phonetic.example }}
                </view>
              </view>

              <!-- 类型标识 -->
              <view class="absolute bottom-1 left-1">
                <view
                  class="rounded-full px-2 py-1 text-xs" :class="{
                    'bg-red-100 text-red-600': phonetic.type === 'vowel',
                    'bg-blue-100 text-blue-600': phonetic.type === 'consonant',
                  }"
                >
                  {{ phonetic.type === 'vowel' ? '元音' : '辅音' }}
                </view>
              </view>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<style scoped>
.grid {
  display: grid;
}

.grid-cols-2 {
  grid-template-columns: repeat(2, 1fr);
}

.gap-3 {
  gap: 0.75rem;
}
</style>
