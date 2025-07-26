<script lang="ts" setup>
import { computed, onUnmounted, ref } from 'vue'

// 响应式数据
const activeCategory = ref<'vowels' | 'consonants'>('vowels')
const currentIndex = ref<number>(0)
const currentAudio = ref<any>(null) // 当前播放的音标音频
const currentWordAudio = ref<any>(null) // 当前播放的单词音频
const touchStartX = ref<number>(0)
const touchEndX = ref<number>(0)

// 音标数据类型定义
interface PhoneticItem {
  symbol: string
  type: string
  description: string
  examples: string[]
  contrasts?: string[]
  image: string
}

// 音标数据 - 根据MD文件修正图片路径和描述
const phoneticData: {
  vowels: PhoneticItem[]
  consonants: PhoneticItem[]
} = {
  // 元音（包含单元音和双元音）
  vowels: [
    {
      symbol: '/iː/',
      type: '长元音',
      description: '口型：咧嘴，微笑。舌位：舌尖抵下齿，舌头中前部向上颚抬起。',
      examples: ['tea', 'eat', 'sea', 'we', 'see', 'tree'],
      contrasts: ['/ɪ/ - /iː/', 'bit - beat'],
      image: '/static/images/clip_image001-20250726215647-y78bxss.jpg',
    },
    {
      symbol: '/ɪ/',
      type: '短元音',
      description: '口型：放松，半个手指。舌位：舌尖抵下齿，舌两侧抵上齿两侧，舌前部抬高。',
      examples: ['it', 'is', 'big', 'sit', 'ship', 'fish'],
      contrasts: ['/iː/ - /ɪ/', 'sheep - ship'],
      image: '/static/images/clip_image002-20250726215647-fr8g82s.jpg',
    },
    {
      symbol: '/uː/',
      type: '长元音',
      description: '口型：嘟起，收紧。舌位：舌后部抬起，舌位比/ʊ/高。',
      examples: ['two', 'to', 'do', 'food', 'moon', 'blue'],
      contrasts: ['/ʊ/ - /uː/', 'book - boot'],
      image: '/static/images/clip_image006-20250726215647-1edjy8w.jpg',
    },
    {
      symbol: '/ʊ/',
      type: '短元音',
      description: '口型：微张，稍向前突出。舌位：舌尖离开下齿，舌身后缩，舌后部抬起。',
      examples: ['book', 'good', 'put', 'foot', 'look', 'could'],
      contrasts: ['/uː/ - /ʊ/', 'fool - full'],
      image: '/static/images/clip_image004-20250726215647-u57hy71.jpg',
    },
    {
      symbol: '/ɑː/',
      type: '长元音',
      description: '口型：张大，齿间2-3个手指。舌位：舌尖放在下齿龈床下面，舌后部稍抬起。',
      examples: ['are', 'far', 'art', 'bar', 'ask', 'class'],
      contrasts: ['/ʌ/ - /ɑː/', 'cut - cart'],
      image: '/static/images/clip_image008-20250726215647-ow47yh1.jpg',
    },
    {
      symbol: '/ʌ/',
      type: '短元音',
      description: '口型：稍扁，开口度比/ɑː/小。舌位：舌尖轻触下齿，舌后部抬起。',
      examples: ['come', 'us', 'love', 'luck', 'son', 'up'],
      contrasts: ['/ɑː/ - /ʌ/', 'calm - come'],
      image: '/static/images/clip_image010-20250726215647-kbz6e1x.jpg',
    },
    {
      symbol: '/ə/',
      type: '中性元音',
      description: '口型：微张，扁平。舌位：舌身平放，舌中部抬起。松弛的元音，经常出现在词尾。',
      examples: ['the', 'of', 'about', 'butter', 'banana', 'sofa'],
      contrasts: ['重读 - 弱读', 'can - can\'t'],
      image: '/static/images/clip_image012-20250726215647-19vqr2h.jpg',
    },
    {
      symbol: '/ɜː/',
      type: '长元音',
      description: '口型：微张，扁平。舌位：舌身平放，舌中部抬起。比较紧致的音，往往是单词的主元音。',
      examples: ['bird', 'sir', 'dirty', 'fur', 'her', 'hurt'],
      contrasts: ['/ə/ - /ɜː/', 'about - bird'],
      image: '/static/images/clip_image013-20250726215647-8b6sof0.jpg',
    },
    {
      symbol: '/ɒ/',
      type: '短元音',
      description: '口型：嘟起，呈椭圆形，齿间1个手指距离。舌位：舌身降低，并后缩。',
      examples: ['what', 'sock', 'off', 'shop', 'hot', 'dog'],
      contrasts: ['/ɔː/ - /ɒ/', 'saw - sock'],
      image: '/static/images/clip_image013-20250726215647-8b6sof0.jpg',
    },
    {
      symbol: '/ɔː/',
      type: '长元音',
      description: '口型：更圆更小，并向前突出。舌位：后缩，舌后部抬得比/ɒ/略高。',
      examples: ['law', 'war', 'all', 'door', 'four', 'more'],
      contrasts: ['/ɒ/ - /ɔː/', 'cot - caught'],
      image: '/static/images/clip_image015-20250726215647-tuobf3y.jpg',
    },
    {
      symbol: '/e/',
      type: '短元音',
      description: '口型：微张，齿间1个食指距离。舌位：舌尖抵下齿，舌前部稍抬起。',
      examples: ['pen', 'pencil', 'when', 'went', 'bed', 'egg'],
      contrasts: ['/ɪ/ - /e/', 'bit - bet'],
      image: '/static/images/clip_image017-20250726215647-y5cqbxb.jpg',
    },
    {
      symbol: '/æ/',
      type: '短元音',
      description: '口型：张大，齿间2-3个手指距离。舌位：舌尖抵下齿，舌前部抬高，舌位比/e/更低。',
      examples: ['apple', 'bad', 'at', 'hat', 'act', 'mad'],
      contrasts: ['/e/ - /æ/', 'pen - pan'],
      image: '/static/images/clip_image018-20250726215647-klg0fy3.jpg',
    },
    // 双元音
    {
      symbol: '/aɪ/',
      type: '双元音',
      description: '口型：从张大到扁平。舌位：舌尖从下齿龈下面到舌尖。',
      examples: ['buy', 'my', 'like', 'idea', 'try', 'sky'],
      contrasts: ['/aɪ/ - /eɪ/', 'buy - bay'],
      image: '/static/images/clip_image020-20250726215647-rx4ncr6.jpg',
    },
    {
      symbol: '/eɪ/',
      type: '双元音',
      description: '口型：半开到合。舌位：舌尖轻触下齿。',
      examples: ['day', 'may', 'say', 'pay', 'late', 'great'],
      contrasts: ['/eɪ/ - /aɪ/', 'day - die'],
      image: '/static/images/clip_image023-20250726215647-kofk474.jpg',
    },
    {
      symbol: '/ɔɪ/',
      type: '双元音',
      description: '口型：嘟起到扁平。舌位：舌尖从下齿龈下面到齿间。',
      examples: ['boy', 'toy', 'joy', 'coin', 'voice', 'point'],
      contrasts: ['/ɔɪ/ - /aɪ/', 'boy - buy'],
      image: '/static/images/clip_image022-20250726215647-ltyevmh.jpg',
    },
    {
      symbol: '/aʊ/',
      type: '双元音',
      description: '口型：由大到小，双唇收圆。舌位：舌尖由低到高。',
      examples: ['now', 'how', 'mouth', 'loud', 'down', 'cloud'],
      contrasts: ['/aʊ/ - /əʊ/', 'now - no'],
      image: '/static/images/clip_image025-20250726215647-lrm2uuv.jpg',
    },
    {
      symbol: '/əʊ/',
      type: '双元音',
      description: '口型：半开到收圆。舌位：舌中部抬起到舌后部抬起舌身后缩。',
      examples: ['so', 'show', 'boat', 'hope', 'know', 'old'],
      contrasts: ['/əʊ/ - /aʊ/', 'so - sow'],
      image: '/static/images/clip_image027-20250726215647-b4dvfoa.jpg',
    },
    {
      symbol: '/ɪə/',
      type: '双元音',
      description: '口型：微张，半开。舌位：舌尖抵下齿。',
      examples: ['ear', 'deer', 'fear', 'idea', 'here', 'near'],
      contrasts: ['/ɪə/ - /eə/', 'ear - air'],
      image: '/static/images/clip_image029-20250726215647-5f3m7ox.jpg',
    },
    {
      symbol: '/eə/',
      type: '双元音',
      description: '口型：微张，半开，比/ɪə/开口略大。舌位：舌尖抵下齿。',
      examples: ['air', 'bear', 'care', 'hair', 'wear', 'share'],
      contrasts: ['/eə/ - /ɪə/', 'bear - beer'],
      image: '/static/images/clip_image031-20250726215647-wm7yrlj.jpg',
    },
    {
      symbol: '/ʊə/',
      type: '双元音',
      description: '口型：收圆到半开。舌位：舌身后缩到舌中部抬起。',
      examples: ['tour', 'sure', 'pure', 'poor', 'cure', 'fewer'],
      contrasts: ['/ʊə/ - /ɔː/', 'poor - paw'],
      image: '/static/images/clip_image033-20250726215647-dat2n0r.jpg',
    },
  ],
  // 辅音
  consonants: [
    {
      symbol: '/p/',
      type: '清辅音',
      description: '口型：双唇紧闭然后突然放开，让口腔内气流冲出，爆破成音。舌位：自然放置，用不到舌头。',
      examples: ['pack', 'pan', 'cap', 'pair', 'put', 'top'],
      contrasts: ['/p/ - /b/', 'pack - back'],
      image: '/static/images/clip_image039-20250726215647-axawll8.jpg',
    },
    {
      symbol: '/b/',
      type: '浊辅音',
      description: '口型：双唇紧闭然后突然放开，声带振动。舌位：自然放置，用不到舌头。',
      examples: ['back', 'ban', 'cab', 'bare', 'big', 'job'],
      contrasts: ['/b/ - /p/', 'back - pack'],
      image: '/static/images/clip_image039-20250726215647-axawll8.jpg',
    },
    {
      symbol: '/t/',
      type: '清辅音',
      description: '口型：微张。舌位：舌尖紧贴上齿龈形成阻碍，然后突然放开让口腔内气流冲出，爆破成音。',
      examples: ['to', 'bet', 'eight', 'town', 'top', 'cat'],
      contrasts: ['/t/ - /d/', 'to - do'],
      image: '/static/images/clip_image035-20250726215647-1yu3k8b.jpg',
    },
    {
      symbol: '/d/',
      type: '浊辅音',
      description: '口型：微张。舌位：舌尖紧贴上齿龈形成阻碍，然后突然放开，声带振动。',
      examples: ['do', 'bed', 'aid', 'down', 'dog', 'bad'],
      contrasts: ['/d/ - /t/', 'do - to'],
      image: '/static/images/clip_image035-20250726215647-1yu3k8b.jpg',
    },
    {
      symbol: '/k/',
      type: '清辅音',
      description: '口型：微张。舌位：舌后部隆起，紧贴软腭形成阻碍，然后突然放开让口腔内气流冲出，爆破成音。',
      examples: ['back', 'came', 'clue', 'pick', 'key', 'cat'],
      contrasts: ['/k/ - /g/', 'came - game'],
      image: '/static/images/clip_image037-20250726215647-7akynvo.jpg',
    },
    {
      symbol: '/g/',
      type: '浊辅音',
      description: '口型：微张。舌位：舌后部隆起，紧贴软腭形成阻碍，然后突然放开，声带振动。',
      examples: ['bag', 'game', 'glue', 'pig', 'go', 'big'],
      contrasts: ['/g/ - /k/', 'game - came'],
      image: '/static/images/clip_image037-20250726215647-7akynvo.jpg',
    },
    {
      symbol: '/f/',
      type: '清辅音',
      description: '口型：上牙贴下嘴唇让口腔内气流从唇齿间通过形成摩擦。舌位：自然放置，用不到舌头。',
      examples: ['leaf', 'face', 'off', 'phone', 'fish', 'if'],
      contrasts: ['/f/ - /v/', 'leaf - leave'],
      image: '/static/images/clip_image041-20250726215647-msygaoe.jpg',
    },
    {
      symbol: '/v/',
      type: '浊辅音',
      description: '口型：上牙贴下嘴唇让口腔内气流从唇齿间通过形成摩擦，声带振动。舌位：自然放置，用不到舌头。',
      examples: ['leave', 'voice', 'love', 'very', 'have', 'give'],
      contrasts: ['/v/ - /f/', 'voice - face'],
      image: '/static/images/clip_image041-20250726215647-msygaoe.jpg',
    },
    {
      symbol: '/θ/',
      type: '清辅音',
      description: '口型：微微张开。舌位：舌尖轻触上齿，气流由舌齿间送出舌头与发生摩擦。',
      examples: ['thank', 'math', 'teeth', 'thumb', 'think', 'three'],
      contrasts: ['/θ/ - /ð/', 'thank - than'],
      image: '/static/images/clip_image041-20250726215647-msygaoe.jpg',
    },
    {
      symbol: '/ð/',
      type: '浊辅音',
      description: '口型：微微张开。舌位：舌尖轻触上齿，气流由舌齿间送出舌头与发生摩擦，声带振动。',
      examples: ['this', 'that', 'they', 'mother', 'the', 'with'],
      contrasts: ['/ð/ - /θ/', 'this - think'],
      image: '/static/images/clip_image041-20250726215647-msygaoe.jpg',
    },
    {
      symbol: '/s/',
      type: '清辅音',
      description: '口型：稍微咧开一点。舌位：舌尖靠近上齿龈不要接触，气流由舌尖齿龈间送出。',
      examples: ['bus', 'place', 'rice', 'course', 'see', 'yes'],
      contrasts: ['/s/ - /z/', 'bus - buzz'],
      image: '/static/images/clip_image040-20250726215647-2t6eth2.jpg',
    },
    {
      symbol: '/z/',
      type: '浊辅音',
      description: '口型：稍微咧开一点。舌位：舌尖靠近上齿龈不要接触，气流由舌尖齿龈间送出，声带振动。',
      examples: ['buzz', 'plays', 'rise', 'cause', 'zoo', 'his'],
      contrasts: ['/z/ - /s/', 'buzz - bus'],
      image: '/static/images/clip_image040-20250726215647-2t6eth2.jpg',
    },
    {
      symbol: '/ʃ/',
      type: '清辅音',
      description: '口型：微张，嘟起。舌位：舌前端靠近上齿龈后部，舌身抬起靠近上颚，气流从舌面与上颚缝隙中穿过。',
      examples: ['fish', 'show', 'shy', 'cash', 'ship', 'wash'],
      contrasts: ['/ʃ/ - /ʒ/', 'wash - rouge'],
      image: '/static/images/clip_image048-20250726215647-l2vbrai.jpg',
    },
    {
      symbol: '/ʒ/',
      type: '浊辅音',
      description: '口型：微张，嘟起。舌位：舌前端靠近上齿龈后部，舌身抬起靠近上颚，气流从舌面与上颚缝隙中穿过，声带振动。',
      examples: ['pleasure', 'leisure', 'vision', 'measure', 'garage', 'beige'],
      contrasts: ['/ʒ/ - /ʃ/', 'measure - mesh'],
      image: '/static/images/clip_image048-20250726215647-l2vbrai.jpg',
    },
    {
      symbol: '/tʃ/',
      type: '清辅音',
      description: '口型：微张，嘟起。舌位：舌尖贴住上齿龈后部形成阻碍，气流冲破阻碍发声舌身抬起。',
      examples: ['watch', 'teacher', 'each', 'China', 'chair', 'much'],
      contrasts: ['/tʃ/ - /dʒ/', 'chair - jar'],
      image: '/static/images/clip_image050-20250726215647-qspbaba.jpg',
    },
    {
      symbol: '/dʒ/',
      type: '浊辅音',
      description: '口型：微张，嘟起。舌位：舌尖贴住上齿龈后部形成阻碍，气流冲破阻碍发声舌身抬起，声带振动。',
      examples: ['joke', 'large', 'edge', 'danger', 'jar', 'judge'],
      contrasts: ['/dʒ/ - /tʃ/', 'jar - char'],
      image: '/static/images/clip_image050-20250726215647-qspbaba.jpg',
    },
    {
      symbol: '/h/',
      type: '清辅音',
      description: '口型：微张。舌位：自然放置，气流从声门送出。',
      examples: ['hello', 'his', 'hot', 'hear', 'house', 'hand'],
      contrasts: ['/h/ - 无音/', 'hat - at'],
      image: '/static/images/clip_image064-20250726215647-jewv61v.jpg',
    },
    {
      symbol: '/m/',
      type: '鼻音',
      description: '口型：双唇闭拢。舌位：自然放置，让气流从鼻腔送出。',
      examples: ['am', 'my', 'time', 'come', 'may', 'more'],
      contrasts: ['/m/ - /n/', 'man - nan'],
      image: '/static/images/clip_image054-20250726215647-4f99hjh.jpg',
    },
    {
      symbol: '/n/',
      type: '鼻音',
      description: '口型：微微张开。舌位：舌尖抵上齿龈形成阻碍，气流从鼻腔送出。',
      examples: ['nice', 'need', 'son', 'now', 'man', 'season'],
      contrasts: ['/n/ - /ŋ/', 'sin - sing'],
      image: '/static/images/clip_image056-20250726215647-xuji6y7.jpg',
    },
    {
      symbol: '/ŋ/',
      type: '鼻音',
      description: '口型：微微张开。舌位：舌头中后部抵住上颚，气息从鼻子里出来。',
      examples: ['ink', 'bank', 'long', 'song', 'thing', 'think'],
      contrasts: ['/ŋ/ - /n/', 'sing - sin'],
      image: '/static/images/clip_image058-20250726215647-d1i0a4f.jpg',
    },
    {
      symbol: '/l/',
      type: '边音',
      description: '口型：微张。舌位：舌尖抵在上齿与上齿龈交界处，气流从舌边送出。',
      examples: ['like', 'alive', 'lamb', 'live', 'love', 'tell'],
      contrasts: ['/l/ - /r/', 'light - right'],
      image: '/static/images/clip_image045-20250726215647-rxaxcao.jpg',
    },
    {
      symbol: '/r/',
      type: '近音',
      description: '口型：撅起，轻吻的感觉。舌位：舌尖卷起来不要贴住上颚，舌身靠后。',
      examples: ['road', 'rose', 'red', 'right', 'free', 'rain'],
      contrasts: ['/r/ - /l/', 'right - light'],
      image: '/static/images/clip_image047-20250726215647-mz7snm0.jpg',
    },
    {
      symbol: '/j/',
      type: '近音',
      description: '口型：微张，扁平状。舌位：舌前部向上颚抬起。',
      examples: ['yes', 'you', 'use', 'news', 'year', 'yellow'],
      contrasts: ['/j/ - /dʒ/', 'yes - jest'],
      image: '/static/images/clip_image060-20250726215647-fyw1zag.jpg',
    },
    {
      symbol: '/w/',
      type: '近音',
      description: '口型：双唇收小并向前突出，发音时有一个滑动的过程发音短促。舌位：舌后部向软腭抬起，舌位高。',
      examples: ['one', 'wait', 'week', 'want', 'we', 'war'],
      contrasts: ['/w/ - /v/', 'we - vee'],
      image: '/static/images/clip_image062-20250726215647-fy7itfi.jpg',
    },
  ],
}

// 音标音频映射关系（确保所有音标都有对应的音频路径）

const phoneticAudioMap: Record<string, string> = {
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

// 计算属性
const currentData = computed(() => {
  if (activeCategory.value === 'vowels') {
    return phoneticData.vowels
  }
  else {
    return phoneticData.consonants
  }
})

// 方法定义
function switchCategory(category: 'vowels' | 'consonants') {
  activeCategory.value = category
  currentIndex.value = 0 // 切换分类时重置到第一个
}

function onTouchStart(e: any) {
  touchStartX.value = e.touches[0].clientX
}

function onTouchEnd(e: any) {
  touchEndX.value = e.changedTouches[0].clientX
  const diff = touchStartX.value - touchEndX.value

  if (Math.abs(diff) > 50) { // 滑动距离大于50px才触发
    if (diff > 0 && currentIndex.value < currentData.value.length - 1) {
      // 向左滑动，下一个
      nextCard()
    }
    else if (diff < 0 && currentIndex.value > 0) {
      // 向右滑动，上一个
      prevCard()
    }
  }
}

function prevCard() {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
}

function nextCard() {
  if (currentIndex.value < currentData.value.length - 1) {
    currentIndex.value++
  }
}
function playPhonetic(phonetic: string) {
  const audioPath = phoneticAudioMap[phonetic]
  if (audioPath) {
    // 销毁之前的音频上下文
    if (currentAudio.value) {
      currentAudio.value.destroy()
    }

    const audio = uni.createInnerAudioContext()
    currentAudio.value = audio
    audio.src = `/static/music/${audioPath}`
    audio.play()

    audio.onError((res: any) => {
      console.error('音频播放失败:', res)
      uni.showToast({
        title: '音频播放失败',
        icon: 'none',
        duration: 2000,
      })
    })

    audio.onEnded(() => {
      audio.destroy()
      currentAudio.value = null
    })
  }
  else {
    console.warn('未找到音标对应的音频文件:', phonetic)
    uni.showToast({
      title: '音频文件不存在',
      icon: 'none',
      duration: 2000,
    })
  }
}
function playWord(word: string) {
  // 销毁之前的音频上下文
  if (currentWordAudio.value) {
    currentWordAudio.value.destroy()
  }

  const audio = uni.createInnerAudioContext()
  currentWordAudio.value = audio
  audio.src = `https://dict.youdao.com/dictvoice?audio=${word}&type=1`
  audio.play()

  audio.onError((res: any) => {
    console.error('单词发音播放失败:', res)
    uni.showToast({
      title: '单词发音播放失败',
      icon: 'none',
      duration: 2000,
    })
  })

  audio.onEnded(() => {
    audio.destroy()
    currentWordAudio.value = null
  })
}

// 生命周期钩子
onUnmounted(() => {
  // 页面销毁时清理音频资源
  if (currentAudio.value) {
    currentAudio.value.destroy()
    currentAudio.value = null
  }
  if (currentWordAudio.value) {
    currentWordAudio.value.destroy()
    currentWordAudio.value = null
  }
})
</script>

<template>
  <view class="container">
    <!-- 分类导航 -->
    <view class="category-nav">
      <view class="nav-item" :class="{ active: activeCategory === 'vowels' }" @click="switchCategory('vowels')">
        元音
      </view>
      <view class="nav-item" :class="{ active: activeCategory === 'consonants' }" @click="switchCategory('consonants')">
        辅音
      </view>
    </view>

    <!-- 进度指示器 -->
    <view class="progress-indicator" :style="{ '--progress': ((currentIndex + 1) / currentData.length * 100) }">
      <text class="current-index">
        {{ currentIndex + 1 }}
      </text>
      <text class="total-count">
        / {{ currentData.length }}
      </text>
      <view class="progress-bar">
        <view class="progress-fill" :style="{ width: `${(currentIndex + 1) / currentData.length * 100}%` }" />
      </view>
    </view>

    <!-- 音标卡片容器 -->
    <view class="phonetic-container">
      <view
        v-for="(item, index) in currentData" :key="index" class="phonetic-card"
        :class="{ active: index === currentIndex }" @touchstart="onTouchStart" @touchend="onTouchEnd"
      >
        <!-- 卡片头部 -->
        <view class="card-header">
          <text class="phonetic-symbol" @click="playPhonetic(item.symbol)">
            {{ item.symbol }}
          </text>
          <view class="phonetic-type">
            {{ item.type }}
          </view>
        </view>

        <!-- 口型图片 -->
        <view class="image-container">
          <image class="mouth-image" :src="item.image" mode="aspectFit" />
        </view>

        <!-- 描述 -->
        <view class="description">
          {{ item.description }}
        </view>

        <!-- 示例单词 -->
        <view class="examples-section">
          <view class="section-title">
            示例单词
          </view>
          <view class="example-words">
            <text v-for="word in item.examples" :key="word" class="word" @click="playWord(word)">
              {{ word }}
            </text>
          </view>
        </view>

        <!-- 对比词汇 -->
        <view v-if="item.contrasts" class="examples-section">
          <view class="section-title">
            对比词汇
          </view>
          <view class="contrasts">
            <text v-for="contrast in item.contrasts" :key="contrast" class="contrast">
              {{ contrast }}
            </text>
          </view>
        </view>
      </view>
    </view>

    <!-- 导航按钮 -->
    <view class="navigation-buttons">
      <button class="nav-btn prev-btn" :disabled="currentIndex === 0" @click="prevCard">
        上一个
      </button>
      <button class="nav-btn next-btn" :disabled="currentIndex === currentData.length - 1" @click="nextCard">
        下一个
      </button>
    </view>
  </view>
</template>

<style scoped>
.container {
  padding: 20rpx;
  background-color: #f8f9fa;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.category-nav {
  display: flex;
  background: white;
  border-radius: 15rpx;
  padding: 10rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.1);
}

.nav-item {
  flex: 1;
  text-align: center;
  padding: 20rpx;
  border-radius: 10rpx;
  font-size: 28rpx;
  font-weight: 500;
  transition: all 0.3s ease;
}

.nav-item.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4rpx 15rpx rgba(102, 126, 234, 0.4);
}

.nav-item:not(.active) {
  color: #666;
}

.progress-indicator {
  text-align: center;
  margin-bottom: 30rpx;
  padding: 20rpx;
  background: white;
  border-radius: 15rpx;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.1);
  position: relative;
}

.progress-indicator::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: calc(var(--progress) * 1%);
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15rpx;
  opacity: 0.1;
  transition: width 0.3s ease;
}

.current-index {
  color: #667eea;
  font-weight: bold;
  font-size: 36rpx;
  position: relative;
  z-index: 1;
}

.total-count {
  color: #999;
  font-size: 28rpx;
  position: relative;
  z-index: 1;
}

.progress-bar {
  width: 100%;
  height: 8rpx;
  background: #f0f0f0;
  border-radius: 4rpx;
  margin-top: 15rpx;
  overflow: hidden;
  position: relative;
  z-index: 1;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 4rpx;
  transition: width 0.3s ease;
  box-shadow: 0 2rpx 8rpx rgba(102, 126, 234, 0.3);
}

.phonetic-container {
  position: relative;
  flex: 1;
  height: calc(100vh - 200rpx);
  min-height: 600rpx;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.phonetic-card {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 90%;
  max-width: 600rpx;
  background: white;
  border-radius: 20rpx;
  padding: 40rpx;
  box-shadow: 0 8rpx 30rpx rgba(0, 0, 0, 0.1);
  text-align: center;
  opacity: 0;
  transform: translate(-50%, -50%) translateX(100%);
  transition: all 0.3s ease;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.phonetic-card.active {
  opacity: 1;
  transform: translate(-50%, -50%) translateX(0);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 30rpx;
  padding-bottom: 20rpx;
  border-bottom: 2rpx solid #f0f0f0;
}

.phonetic-symbol {
  font-size: 80rpx;
  font-weight: bold;
  color: #667eea;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 20rpx;
  border-radius: 15rpx;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
  border: 2rpx solid transparent;
  position: relative;
  overflow: hidden;
}

.phonetic-symbol::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  background: rgba(102, 126, 234, 0.2);
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: all 0.3s ease;
}

.phonetic-symbol:active::before {
  width: 200%;
  height: 200%;
}

.phonetic-symbol:active {
  transform: scale(0.95);
  border-color: #667eea;
  box-shadow: 0 4rpx 15rpx rgba(102, 126, 234, 0.3);
}

.phonetic-symbol:active {
  transform: scale(1.1);
  color: #764ba2;
}

.phonetic-type {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 10rpx 20rpx;
  border-radius: 25rpx;
  font-size: 26rpx;
  font-weight: 500;
}

.image-container {
  margin-bottom: 30rpx;
}

.mouth-image {
  width: 300rpx;
  height: 250rpx;
  border-radius: 15rpx;
  margin: 0 auto;
  box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.1);
}

.description {
  color: #666;
  font-size: 30rpx;
  line-height: 1.6;
  margin-bottom: 30rpx;
  background: #f8f9fa;
  padding: 25rpx;
  border-radius: 15rpx;
  border-left: 4rpx solid #667eea;
  text-align: left;
}

.examples-section {
  margin-bottom: 25rpx;
  text-align: left;
}

.section-title {
  font-size: 28rpx;
  color: #888;
  margin-bottom: 15rpx;
  font-weight: 500;
  padding-left: 15rpx;
  border-left: 4rpx solid #667eea;
}

.example-words {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
  justify-content: flex-start;
}

.word {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  color: #495057;
  padding: 18rpx 30rpx;
  border-radius: 25rpx;
  font-size: 28rpx;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
  border: 2rpx solid transparent;
  position: relative;
  overflow: hidden;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
}

.word::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.word:active::before {
  left: 100%;
}

.word:active {
  transform: scale(0.95);
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: #667eea;
  box-shadow: 0 4rpx 15rpx rgba(102, 126, 234, 0.4);
}

.word:hover {
  transform: translateY(-2rpx);
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.15);
}

.contrasts {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
  justify-content: flex-start;
}

.contrast {
  background: #fff3cd;
  color: #856404;
  padding: 10rpx 20rpx;
  border-radius: 25rpx;
  font-size: 26rpx;
  border: 1rpx solid #ffeaa7;
}

.navigation-buttons {
  display: flex;
  justify-content: space-between;
  padding: 20rpx 40rpx;
  background-color: #fff;
  margin-top: 20rpx;
  border-radius: 15rpx;
  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.1);
  gap: 20rpx;
}

.nav-btn {
  flex: 1;
  padding: 30rpx 40rpx;
  border: none;
  border-radius: 20rpx;
  font-size: 30rpx;
  font-weight: 600;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  box-shadow: 0 4rpx 15rpx rgba(0, 0, 0, 0.1);
}

.nav-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.nav-btn:not(:disabled):active::before {
  left: 100%;
}

.prev-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.next-btn {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.nav-btn:disabled {
  background: #f5f5f5;
  color: #bbb;
  cursor: not-allowed;
  box-shadow: none;
}

.nav-btn:not(:disabled):active {
  transform: scale(0.95);
  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.2);
}

.nav-btn:not(:disabled):hover {
  transform: translateY(-2rpx);
  box-shadow: 0 6rpx 20rpx rgba(0, 0, 0, 0.15);
}

/* 响应式设计 */
@media (max-width: 750rpx) {
  .phonetic-card {
    padding: 30rpx;
  }

  .phonetic-symbol {
    font-size: 60rpx;
  }

  .mouth-image {
    width: 250rpx;
    height: 200rpx;
  }
}
</style>
