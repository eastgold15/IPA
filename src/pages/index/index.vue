<!-- 使用 type="home" 属性设置首页，其他页面不需要设置，默认为page -->
<route lang="jsonc" type="home">
{
  "layout": "tabbar",
  "style": {
    // 'custom' 表示开启自定义导航栏，默认 'default'
    "navigationStyle": "custom",
    "navigationBarTitleText": "首页"
  }
}
</route>

<script lang="ts" setup>
defineOptions({
  name: 'Home',
})

// 获取屏幕边界到安全区域距离
let safeAreaInsets
let systemInfo

// #ifdef MP-WEIXIN
// 微信小程序使用新的API
systemInfo = uni.getWindowInfo()
safeAreaInsets = systemInfo.safeArea
  ? {
      top: systemInfo.safeArea.top,
      right: systemInfo.windowWidth - systemInfo.safeArea.right,
      bottom: systemInfo.windowHeight - systemInfo.safeArea.bottom,
      left: systemInfo.safeArea.left,
    }
  : null
// #endif

// #ifndef MP-WEIXIN
// 其他平台继续使用uni API
systemInfo = uni.getSystemInfoSync()
safeAreaInsets = systemInfo.safeAreaInsets
// #endif

// 学习进度数据
const learnedCount = ref(0)

// 页面加载时获取学习进度
onLoad(() => {
  // 从本地存储获取学习进度
  const progress = uni.getStorageSync('phonetics_progress') || []
  learnedCount.value = progress.length
  console.log('音标学习进度:', learnedCount.value)
})

// 跳转到音标学习页面
function goToPhonetics() {
  uni.navigateTo({
    url: '/pages/phonetics/list',
  })
}

// 跳转到卡片学习页面
function goToCards() {
  uni.navigateTo({
    url: '/pages/phonetics/cards',
  })
}

// 跳转到字母发音页面
function goToAlphabet() {
  uni.navigateTo({
    url: '/pages/phonetics/alphabet',
  })
}

// 跳转到音标发音表页面
function goToPhoneticChart() {
  uni.navigateTo({
    url: '/pages/phonetics/phonetic-chart',
  })
}

// 跳转到视频学习页面
function goToVideoPlayer() {
  uni.navigateTo({
    url: '/pages/video/video-player',
  })
}

// 跳转到音标口型学习页面
function goToMouthShape() {
  uni.navigateTo({
    url: '/pages/phonetics/mouth-shape',
  })
}

console.log('音标学习首页加载完成')
</script>

<template>
  <view class="min-h-screen from-blue-50 to-white bg-gradient-to-b px-4 pt-2" :style="{ marginTop: `${safeAreaInsets?.top}px` }">
    <!-- 头部标题区域 -->
    <view class="mb-8 mt-8 text-center">
      <view class="mb-2 text-4xl text-blue-600 font-bold">
        🎵 音标学习
      </view>
      <view class="text-lg text-gray-600">
        掌握美式英语发音
      </view>
    </view>

    <!-- 学习入口卡片 -->
    <view class="mb-6 space-y-4">
      <!-- 音标总览入口 -->
      <view
        class="rounded-2xl from-blue-500 to-indigo-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToPhonetics"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              🎵 音标总览
            </view>
            <view class="text-blue-100">
              浏览48个国际音标
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>

      <!-- 卡片学习入口 -->
      <view
        class="rounded-2xl from-purple-500 to-pink-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToCards"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              📱 卡片学习
            </view>
            <view class="text-purple-100">
              滑动卡片互动学习
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>

      <!-- 字母发音入口 -->
      <view
        class="rounded-2xl from-green-500 to-emerald-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToAlphabet"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              🔤 字母发音
            </view>
            <view class="text-green-100">
              通过26个字母学习音标发音
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>

      <!-- 音标发音表入口 -->
      <view
        class="rounded-2xl from-orange-500 to-red-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToPhoneticChart"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              📊 音标发音表
            </view>
            <view class="text-orange-100">
              完整音标表，点击播放发音
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>

      <!-- 视频学习入口 -->
      <view
        class="rounded-2xl from-pink-500 to-rose-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToVideoPlayer"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              🎬 视频学习
            </view>
            <view class="text-pink-100">
              音标教学视频，长按2倍速播放
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>

      <!-- 音标口型学习入口 -->
      <view
        class="rounded-2xl from-indigo-500 to-purple-600 bg-gradient-to-r p-6 text-white shadow-lg transition-transform active:scale-95"
        @click="goToMouthShape"
      >
        <view class="flex items-center justify-between">
          <view>
            <view class="mb-2 text-2xl font-bold">
              👄 音标口型图
            </view>
            <view class="text-indigo-100">
              48个国际音标口型舌位图解
            </view>
          </view>
          <view class="text-3xl">
            →
          </view>
        </view>
      </view>
    </view>

    <!-- 功能介绍卡片 -->
    <view class="mb-6 rounded-2xl bg-white p-6 shadow-lg">
      <view class="mb-4 text-lg text-gray-800 font-semibold">
        学习特色
      </view>

      <view class="space-y-3">
        <view class="flex items-center">
          <view class="mr-3 h-8 w-8 flex items-center justify-center rounded-full bg-blue-100">
            <text class="text-blue-600">
              🔊
            </text>
          </view>
          <view class="flex-1">
            <view class="text-gray-800 font-medium">
              标准美式发音
            </view>
            <view class="text-sm text-gray-600">
              专业录音，发音纯正
            </view>
          </view>
        </view>

        <view class="flex items-center">
          <view class="mr-3 h-8 w-8 flex items-center justify-center rounded-full bg-green-100">
            <text class="text-green-600">
              👄
            </text>
          </view>
          <view class="flex-1">
            <view class="text-gray-800 font-medium">
              口型示范
            </view>
            <view class="text-sm text-gray-600">
              详细的嘴型图解说明
            </view>
          </view>
        </view>

        <view class="flex items-center">
          <view class="mr-3 h-8 w-8 flex items-center justify-center rounded-full bg-purple-100">
            <text class="text-purple-600">
              📝
            </text>
          </view>
          <view class="flex-1">
            <view class="text-gray-800 font-medium">
              单词练习
            </view>
            <view class="text-sm text-gray-600">
              配套单词，加深记忆
            </view>
          </view>
        </view>

        <view class="flex items-center">
          <view class="mr-3 h-8 w-8 flex items-center justify-center rounded-full bg-orange-100">
            <text class="text-orange-600">
              📖
            </text>
          </view>
          <view class="flex-1">
            <view class="text-gray-800 font-medium">
              发音规则
            </view>
            <view class="text-sm text-gray-600">
              系统的发音技巧讲解
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 学习进度卡片 -->
    <view class="rounded-2xl bg-white p-6 shadow-lg">
      <view class="mb-4 text-lg text-gray-800 font-semibold">
        学习进度
      </view>
      <view class="mb-2 flex items-center justify-between">
        <view class="text-sm text-gray-600">
          已学习音标
        </view>
        <view class="text-sm text-blue-600 font-medium">
          {{ learnedCount }}/48
        </view>
      </view>
      <view class="h-2 w-full rounded-full bg-gray-200">
        <view
          class="h-2 rounded-full bg-blue-600 transition-all duration-300"
          :style="{ width: `${(learnedCount / 48) * 100}%` }"
        />
      </view>
    </view>
  </view>
</template>
