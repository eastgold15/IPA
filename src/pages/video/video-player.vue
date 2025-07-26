<script>
export default {
  data() {
    return {
      currentVideo: null,
      playbackRate: 1,
      showSpeedTip: false,
      isLongPress: false,
      longPressTimer: null,
      speedTipTimer: null,

      // 视频列表数据 - 从服务器获取
      videoList: [],
      // 服务器配置
      serverConfig: {
        baseUrl: 'http://localhost:3000/api', // 本地服务器地址，后端搭建好后自动生效
        videoEndpoint: '/videos', // 视频列表接口
        streamEndpoint: '/stream', // 视频流接口
      },
      // 加载状态
      loading: false,
      error: null,
    }
  },

  methods: {
    // 从服务器获取视频列表
    async fetchVideoList() {
      this.loading = true
      this.error = null

      try {
        const response = await uni.request({
          url: `${this.serverConfig.baseUrl}${this.serverConfig.videoEndpoint}`,
          method: 'GET',
          header: {
            'Content-Type': 'application/json',
          },
          timeout: 5000, // 5秒超时
        })

        if (response.statusCode === 200 && response.data.success) {
          this.videoList = response.data.data.map(video => ({
            ...video,
            // 构建视频流URL
            url: `${this.serverConfig.baseUrl}${this.serverConfig.streamEndpoint}/${video.id}`,
            // 构建缩略图URL
            poster: video.poster ? `${this.serverConfig.baseUrl}/images/${video.poster}` : '/static/images/default-video-poster.jpg',
          }))

          // 默认选择第一个视频
          if (this.videoList.length > 0) {
            this.currentVideo = this.videoList[0]
          }
        }
        else {
          throw new Error(response.data.message || '获取视频列表失败')
        }
      }
      catch (error) {
        console.log('服务器暂未搭建，显示空状态:', error.message)
        // 服务器未搭建时，直接显示空状态，不显示错误信息
        this.videoList = []
        this.currentVideo = null
        this.error = null // 不显示错误，保持空状态
      }
      finally {
        this.loading = false
      }
    },

    // 选择视频播放
    selectVideo(video) {
      this.currentVideo = video
      this.$nextTick(() => {
        // 重置播放速度
        this.playbackRate = 1
        this.setPlaybackRate(1)
      })
    },

    // 触摸开始事件 - 长按检测
    onTouchStart() {
      this.isLongPress = false
      this.longPressTimer = setTimeout(() => {
        this.isLongPress = true
        this.setPlaybackRate(2) // 设置2倍速
        this.showSpeedIndicator()
      }, 500) // 500ms后触发长按
    },

    // 触摸结束事件
    onTouchEnd() {
      if (this.longPressTimer) {
        clearTimeout(this.longPressTimer)
        this.longPressTimer = null
      }

      if (this.isLongPress) {
        this.setPlaybackRate(1) // 恢复正常速度
        this.showSpeedIndicator()
        this.isLongPress = false
      }
    },

    // 设置播放速度
    setPlaybackRate(rate) {
      this.playbackRate = rate
      const videoContext = uni.createVideoContext('videoPlayer', this)
      if (videoContext && videoContext.playbackRate) {
        videoContext.playbackRate(rate)
      }
    },

    // 显示速度提示
    showSpeedIndicator() {
      this.showSpeedTip = true
      if (this.speedTipTimer) {
        clearTimeout(this.speedTipTimer)
      }
      this.speedTipTimer = setTimeout(() => {
        this.showSpeedTip = false
      }, 1500)
    },

    // 格式化时长显示
    formatDuration(seconds) {
      const minutes = Math.floor(seconds / 60)
      const remainingSeconds = seconds % 60
      return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`
    },

    // 视频播放事件
    onVideoPlay() {
      console.log('视频开始播放')
    },

    // 视频暂停事件
    onVideoPause() {
      console.log('视频暂停')
    },

    // 视频播放结束事件
    onVideoEnded() {
      console.log('视频播放结束')
      // 自动播放下一个视频
      this.playNextVideo()
    },

    // 视频错误事件
    onVideoError(e) {
      console.error('视频播放错误:', e)
      uni.showToast({
        title: '视频播放失败',
        icon: 'none',
      })
    },

    // 全屏状态改变事件
    onFullscreenChange(e) {
      console.log('全屏状态改变:', e.detail.fullScreen)
    },

    // 播放下一个视频
    playNextVideo() {
      if (!this.currentVideo)
        return

      const currentIndex = this.videoList.findIndex(v => v.id === this.currentVideo.id)
      const nextIndex = (currentIndex + 1) % this.videoList.length
      this.selectVideo(this.videoList[nextIndex])
    },

    // 播放上一个视频
    playPreviousVideo() {
      if (!this.currentVideo)
        return

      const currentIndex = this.videoList.findIndex(v => v.id === this.currentVideo.id)
      const prevIndex = currentIndex === 0 ? this.videoList.length - 1 : currentIndex - 1
      this.selectVideo(this.videoList[prevIndex])
    },
  },

  onLoad() {
    // 从服务器获取视频列表
    this.fetchVideoList()
    console.log('视频播放页面加载完成')
  },

  onUnload() {
    // 清理定时器
    if (this.longPressTimer) {
      clearTimeout(this.longPressTimer)
    }
    if (this.speedTipTimer) {
      clearTimeout(this.speedTipTimer)
    }
  },
}
</script>

<template>
  <view class="video-player">
    <!-- 导航栏 -->
    <view class="navbar">
      <text class="title">
        视频学习
      </text>
      <text class="subtitle">
        点击播放，长按2倍速
      </text>
    </view>

    <!-- 视频播放器 -->
    <view v-if="currentVideo" class="video-container">
      <video
        ref="videoPlayer"
        :src="currentVideo.url"
        :poster="currentVideo.poster"
        class="video-player-element"
        :controls="true"
        :autoplay="false"
        :loop="false"
        :muted="false"
        :show-fullscreen-btn="true"
        :show-play-btn="true"
        :show-center-play-btn="true"
        :enable-progress-gesture="true"
        object-fit="contain"
        @play="onVideoPlay"
        @pause="onVideoPause"
        @ended="onVideoEnded"
        @error="onVideoError"
        @fullscreenchange="onFullscreenChange"
        @touchstart="onTouchStart"
        @touchend="onTouchEnd"
      />

      <!-- 播放速度提示 -->
      <view v-if="showSpeedTip" class="speed-tip">
        <text>{{ playbackRate }}x 播放速度</text>
      </view>

      <!-- 视频信息 -->
      <view class="video-info">
        <text class="video-title">
          {{ currentVideo.title }}
        </text>
        <text class="video-desc">
          {{ currentVideo.description }}
        </text>
      </view>
    </view>

    <!-- 视频列表 -->
    <view class="video-list">
      <view class="list-header">
        <text class="list-title">
          视频列表
        </text>
        <text v-if="!loading" class="list-count">
          共 {{ videoList.length }} 个视频
        </text>
      </view>

      <!-- 加载状态 -->
      <view v-if="loading" class="loading-container">
        <view class="loading-spinner" />
        <text class="loading-text">
          正在加载视频列表...
        </text>
      </view>

      <!-- 错误状态 -->
      <view v-else-if="error" class="error-container">
        <text class="error-icon">
          ⚠️
        </text>
        <text class="error-text">
          {{ error }}
        </text>
        <button class="retry-btn" @click="fetchVideoList">
          重试
        </button>
      </view>

      <!-- 视频列表内容 -->
      <scroll-view v-else class="list-container" scroll-y="true">
        <view
          v-for="(video, index) in videoList"
          :key="video.id"
          class="video-item"
          :class="{ active: currentVideo && currentVideo.id === video.id }"
          @click="selectVideo(video)"
        >
          <!-- 视频缩略图 -->
          <view class="video-thumbnail">
            <image
              :src="video.poster"
              class="thumbnail-image"
              mode="aspectFill"
            />
            <view class="play-icon">
              <text class="icon">
                ▶
              </text>
            </view>
            <view class="duration">
              <text>{{ formatDuration(video.duration) }}</text>
            </view>
          </view>

          <!-- 视频信息 -->
          <view class="item-info">
            <text class="item-title">
              {{ video.title }}
            </text>
            <text class="item-desc">
              {{ video.description }}
            </text>
            <view class="item-meta">
              <text class="meta-text">
                时长: {{ formatDuration(video.duration) }}
              </text>
              <text class="meta-text">
                大小: {{ video.size }}
              </text>
            </view>
          </view>
        </view>

        <!-- 空状态 -->
        <view v-if="videoList.length === 0" class="empty-container">
          <text class="empty-icon">
            🚀
          </text>
          <text class="empty-text">
            服务器准备中...
          </text>
          <text class="empty-desc">
            后端搭建完成后，视频列表将自动显示
          </text>
        </view>
      </scroll-view>
    </view>
  </view>
</template>

<style scoped>
.video-player {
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

.video-container {
  margin: 20px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  position: relative;
}

.video-player-element {
  width: 100%;
  height: 200px;
  background: #000;
}

.speed-tip {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 8px 12px;
  border-radius: 20px;
  font-size: 12px;
  z-index: 100;
  animation: fadeInOut 1.5s ease-in-out;
}

@keyframes fadeInOut {
  0% {
    opacity: 0;
    transform: scale(0.8);
  }
  50% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(0.8);
  }
}

.video-info {
  padding: 15px 20px;
}

.video-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  display: block;
  margin-bottom: 8px;
}

.video-desc {
  font-size: 14px;
  color: #666;
  line-height: 1.5;
  display: block;
}

.video-list {
  margin: 20px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.list-header {
  padding: 20px;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.list-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
}

.list-count {
  font-size: 14px;
  color: #666;
}

/* 加载状态样式 */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  color: #666;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #f3f3f3;
  border-top: 3px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 16px;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.loading-text {
  font-size: 14px;
  color: #666;
}

/* 错误状态样式 */
.error-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  color: #666;
}

.error-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.error-text {
  font-size: 14px;
  color: #e74c3c;
  text-align: center;
  margin-bottom: 20px;
  line-height: 1.5;
}

.retry-btn {
  background: #667eea;
  color: white;
  border: none;
  border-radius: 20px;
  padding: 8px 24px;
  font-size: 14px;
  cursor: pointer;
}

.retry-btn:hover {
  background: #5a6fd8;
}

/* 空状态样式 */
.empty-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  color: #999;
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
  opacity: 0.6;
}

.empty-text {
  font-size: 16px;
  color: #666;
  margin-bottom: 8px;
  font-weight: 500;
}

.empty-desc {
  font-size: 13px;
  color: #999;
  text-align: center;
  line-height: 1.4;
}

.list-container {
  max-height: 400px;
}

.video-item {
  display: flex;
  padding: 15px 20px;
  border-bottom: 1px solid #f5f5f5;
  transition: all 0.3s ease;
  cursor: pointer;
}

.video-item:hover {
  background: #f8f9fa;
}

.video-item.active {
  background: linear-gradient(135deg, #e3f2fd 0%, #f3e5f5 100%);
  border-left: 4px solid #667eea;
}

.video-item:last-child {
  border-bottom: none;
}

.video-thumbnail {
  width: 120px;
  height: 80px;
  border-radius: 8px;
  overflow: hidden;
  position: relative;
  margin-right: 15px;
  flex-shrink: 0;
}

.thumbnail-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.play-icon {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 30px;
  height: 30px;
  background: rgba(0, 0, 0, 0.7);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.play-icon .icon {
  color: white;
  font-size: 12px;
  margin-left: 2px;
}

.duration {
  position: absolute;
  bottom: 5px;
  right: 5px;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 10px;
}

.item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.item-title {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
  line-height: 1.3;
}

.item-desc {
  font-size: 13px;
  color: #666;
  line-height: 1.4;
  margin-bottom: 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}

.item-meta {
  display: flex;
  gap: 15px;
}

.meta-text {
  font-size: 12px;
  color: #999;
}

/* 响应式设计 */
@media (max-width: 750px) {
  .video-player-element {
    height: 180px;
  }

  .video-thumbnail {
    width: 100px;
    height: 65px;
  }

  .item-title {
    font-size: 14px;
  }

  .item-desc {
    font-size: 12px;
  }
}
</style>
