<!-- 音标详情页面 -->
<route lang="jsonc">
{
  "style": {
    "navigationBarTitleText": "音标详情",
    "navigationBarBackgroundColor": "#3b82f6",
    "navigationBarTextStyle": "white"
  }
}
</route>

<script lang="ts" setup>
defineOptions({
  name: 'PhoneticsDetail',
})

// 页面参数
const symbol = ref('')
const example = ref('')
const chinese = ref('')
const type = ref('')

// 是否已学习
const isLearned = ref(false)

// 音频播放状态
const isPlaying = ref(false)

// 详细信息数据
const detailData = ref({})

// 音标详细数据映射
const phoneticsDetails = {
  '/iː/': {
    pronunciation: '长音i，嘴唇微笑，舌尖抵下齿',
    mouthShape: '嘴角向两边拉开，呈微笑状，舌尖轻触下齿龈',
    rules: ['在重读开音节中发长音', '字母组合ee, ea, ie等常发此音'],
    words: ['see', 'tree', 'free', 'green', 'sleep', 'meet', 'feel', 'keep'],
    tips: '发音时要保持嘴型不变，声音要拉长',
  },
  '/ɪ/': {
    pronunciation: '短音i，嘴型比/iː/稍松',
    mouthShape: '嘴唇稍微张开，舌尖接近下齿，比/iː/松弛',
    rules: ['在重读闭音节中发短音', '字母i在闭音节中常发此音'],
    words: ['sit', 'big', 'fish', 'ship', 'quick', 'think', 'milk', 'win'],
    tips: '发音短促，不要拖长音',
  },
  '/e/': {
    pronunciation: 'e音，舌尖抵下齿，嘴型半开',
    mouthShape: '嘴巴半开，舌尖轻触下齿龈，舌身稍高',
    rules: ['字母e在闭音节中常发此音', 'ea组合有时发此音'],
    words: ['bed', 'red', 'pen', 'ten', 'head', 'bread', 'dead', 'said'],
    tips: '发音清晰，嘴型要稳定',
  },
  '/æ/': {
    pronunciation: 'a音，嘴张大，舌位低',
    mouthShape: '嘴巴张大，下巴下降，舌头平放在口腔底部',
    rules: ['字母a在闭音节中常发此音', '是英语中最开的前元音'],
    words: ['cat', 'bag', 'man', 'hand', 'black', 'happy', 'apple', 'family'],
    tips: '嘴要张得足够大，发音要饱满',
  },
  '/ɜː/': {
    pronunciation: '长音er，舌身中部隆起',
    mouthShape: '嘴唇不圆，舌身中部向硬腭抬起，舌尖不触碰任何部位',
    rules: ['字母组合er, ir, ur等在重读音节中发此音'],
    words: ['bird', 'word', 'work', 'girl', 'turn', 'learn', 'earth', 'heard'],
    tips: '美式发音中舌尖要卷起',
  },
  '/ə/': {
    pronunciation: '弱读音，中性元音',
    mouthShape: '嘴型放松，舌头处于中性位置',
    rules: ['出现在非重读音节中', '是英语中最常见的元音'],
    words: ['about', 'banana', 'sofa', 'China', 'camera', 'doctor', 'teacher', 'mother'],
    tips: '发音要轻松自然，不要用力',
  },
  '/ʌ/': {
    pronunciation: 'a音，嘴型比/æ/小',
    mouthShape: '嘴巴半开，舌头稍微后缩，比/æ/的嘴型小',
    rules: ['字母u, o在闭音节中常发此音', '在重读音节中出现'],
    words: ['cup', 'bus', 'sun', 'run', 'love', 'money', 'country', 'young'],
    tips: '发音要短促有力',
  },
  '/uː/': {
    pronunciation: '长音u，嘴唇圆形突出',
    mouthShape: '嘴唇圆形突出，舌后部高抬',
    rules: ['字母组合oo, ou, ue等发此音', '在重读开音节中'],
    words: ['food', 'moon', 'blue', 'true', 'school', 'cool', 'tooth', 'soup'],
    tips: '嘴唇要圆，发音要拉长',
  },
  '/ʊ/': {
    pronunciation: '短音u，嘴型比/uː/松',
    mouthShape: '嘴唇稍圆，比/uː/松弛，舌后部稍高',
    rules: ['字母组合oo, ou在某些词中发此音'],
    words: ['book', 'look', 'good', 'foot', 'put', 'push', 'full', 'sugar'],
    tips: '发音短促，不要过分圆唇',
  },
  '/ɔː/': {
    pronunciation: '长音o，嘴型圆形',
    mouthShape: '嘴唇圆形，开口度中等，舌后部抬起',
    rules: ['字母组合or, au, aw等发此音'],
    words: ['door', 'more', 'four', 'saw', 'law', 'autumn', 'daughter', 'taught'],
    tips: '嘴型要圆，发音要深沉',
  },
  '/ɒ/': {
    pronunciation: '短音o，嘴张大呈圆形',
    mouthShape: '嘴巴张大呈圆形，舌后部稍低',
    rules: ['字母o在闭音节中发此音（英式发音）'],
    words: ['hot', 'dog', 'box', 'clock', 'shop', 'stop', 'top', 'lot'],
    tips: '美式发音中常读作/ɑː/',
  },
  '/ɑː/': {
    pronunciation: '长音a，嘴张大',
    mouthShape: '嘴巴张大，舌头平放，舌根稍后',
    rules: ['字母组合ar发此音', '字母a在某些词中发此音'],
    words: ['car', 'far', 'park', 'start', 'father', 'class', 'dance', 'answer'],
    tips: '发音要深沉饱满',
  },
  // 双元音
  '/eɪ/': {
    pronunciation: 'ei音，从/e/滑向/ɪ/',
    mouthShape: '先发/e/音的嘴型，然后向/ɪ/音滑动',
    rules: ['字母a在开音节中发此音', '字母组合ai, ay发此音'],
    words: ['day', 'say', 'play', 'rain', 'train', 'name', 'face', 'make'],
    tips: '要有明显的滑动过程',
  },
  '/aɪ/': {
    pronunciation: 'ai音，从/a/滑向/ɪ/',
    mouthShape: '先张大嘴发/a/音，然后向/ɪ/音收拢',
    rules: ['字母i在开音节中发此音', '字母组合igh, y发此音'],
    words: ['my', 'fly', 'high', 'light', 'right', 'time', 'like', 'bike'],
    tips: '起始音要饱满，结束音要轻',
  },
  '/ɔɪ/': {
    pronunciation: 'oi音，从/ɔ/滑向/ɪ/',
    mouthShape: '先发/ɔ/音，嘴型圆，然后向/ɪ/音滑动',
    rules: ['字母组合oi, oy发此音'],
    words: ['boy', 'toy', 'joy', 'oil', 'coin', 'point', 'voice', 'choice'],
    tips: '两个音素要连贯',
  },
  '/aʊ/': {
    pronunciation: 'au音，从/a/滑向/ʊ/',
    mouthShape: '先张大嘴发/a/音，然后嘴唇收圆向/ʊ/滑动',
    rules: ['字母组合ou, ow发此音'],
    words: ['now', 'how', 'house', 'mouse', 'about', 'sound', 'found', 'mountain'],
    tips: '滑动要自然流畅',
  },
  '/əʊ/': {
    pronunciation: 'ou音，从/ə/滑向/ʊ/',
    mouthShape: '先发中性音/ə/，然后嘴唇收圆',
    rules: ['字母o在开音节中发此音', '字母组合ow发此音'],
    words: ['go', 'no', 'home', 'phone', 'show', 'know', 'slow', 'window'],
    tips: '美式发音更接近/oʊ/',
  },
  '/ɪə/': {
    pronunciation: 'ia音，从/ɪ/滑向/ə/',
    mouthShape: '先发/ɪ/音，然后放松到中性音',
    rules: ['字母组合ear, eer发此音'],
    words: ['here', 'near', 'dear', 'clear', 'year', 'beer', 'idea', 'really'],
    tips: '第二个音要轻读',
  },
  '/eə/': {
    pronunciation: 'ea音，从/e/滑向/ə/',
    mouthShape: '先发/e/音，然后放松到中性音',
    rules: ['字母组合air, are发此音'],
    words: ['hair', 'chair', 'care', 'share', 'where', 'there', 'bear', 'wear'],
    tips: '要有明显的音变过程',
  },
  '/ʊə/': {
    pronunciation: 'ua音，从/ʊ/滑向/ə/',
    mouthShape: '先发/ʊ/音，嘴唇稍圆，然后放松',
    rules: ['字母组合ure, oor发此音'],
    words: ['sure', 'pure', 'poor', 'tour', 'cure', 'during', 'curious', 'security'],
    tips: '现代英语中常简化为/ɔː/',
  },
  // 辅音
  '/p/': {
    pronunciation: 'p音，双唇爆破音，清音',
    mouthShape: '双唇紧闭，然后突然张开，气流冲出',
    rules: ['字母p发此音', '在词首时要送气'],
    words: ['pen', 'apple', 'happy', 'stop', 'paper', 'people', 'help', 'cup'],
    tips: '发音时要有明显的爆破感',
  },
  '/b/': {
    pronunciation: 'b音，双唇爆破音，浊音',
    mouthShape: '双唇紧闭，声带振动，然后突然张开',
    rules: ['字母b发此音', '浊音，声带要振动'],
    words: ['bag', 'book', 'baby', 'table', 'about', 'job', 'club', 'web'],
    tips: '声带要振动，比/p/音柔和',
  },
  '/t/': {
    pronunciation: 't音，舌尖齿龈爆破音，清音',
    mouthShape: '舌尖抵住上齿龈，然后突然离开',
    rules: ['字母t发此音', '在词首时要送气'],
    words: ['top', 'table', 'water', 'cat', 'better', 'little', 'sit', 'hot'],
    tips: '舌尖要用力抵住齿龈',
  },
  '/d/': {
    pronunciation: 'd音，舌尖齿龈爆破音，浊音',
    mouthShape: '舌尖抵住上齿龈，声带振动，然后离开',
    rules: ['字母d发此音', '浊音，声带要振动'],
    words: ['dog', 'door', 'good', 'red', 'hand', 'world', 'old', 'bed'],
    tips: '声带振动，比/t/音柔和',
  },
  '/k/': {
    pronunciation: 'k音，舌根软腭爆破音，清音',
    mouthShape: '舌根抵住软腭，然后突然离开',
    rules: ['字母k, c发此音', '在词首时要送气'],
    words: ['cat', 'key', 'book', 'back', 'school', 'black', 'work', 'ask'],
    tips: '舌根要用力抵住软腭',
  },
  '/g/': {
    pronunciation: 'g音，舌根软腭爆破音，浊音',
    mouthShape: '舌根抵住软腭，声带振动，然后离开',
    rules: ['字母g发此音', '浊音，声带要振动'],
    words: ['go', 'big', 'dog', 'bag', 'green', 'good', 'leg', 'egg'],
    tips: '声带振动，比/k/音柔和',
  },
  '/f/': {
    pronunciation: 'f音，唇齿摩擦音，清音',
    mouthShape: '上齿轻咬下唇，气流从缝隙中摩擦而出',
    rules: ['字母f, ph发此音', '清音，不振动声带'],
    words: ['fish', 'phone', 'coffee', 'life', 'half', 'laugh', 'enough', 'leaf'],
    tips: '上齿要轻咬下唇，不要咬太紧',
  },
  '/v/': {
    pronunciation: 'v音，唇齿摩擦音，浊音',
    mouthShape: '上齿轻咬下唇，声带振动，气流摩擦而出',
    rules: ['字母v发此音', '浊音，声带要振动'],
    words: ['very', 'love', 'have', 'give', 'voice', 'move', 'live', 'seven'],
    tips: '声带要振动，比/f/音柔和',
  },
  '/θ/': {
    pronunciation: 'th音(清)，舌齿摩擦音',
    mouthShape: '舌尖轻触上下齿之间，气流从舌齿间摩擦而出',
    rules: ['字母组合th发此音', '在清音环境中'],
    words: ['think', 'three', 'thank', 'mouth', 'tooth', 'math', 'both', 'nothing'],
    tips: '舌尖要伸出一点，轻触牙齿',
  },
  '/ð/': {
    pronunciation: 'th音(浊)，舌齿摩擦音',
    mouthShape: '舌尖轻触上下齿之间，声带振动',
    rules: ['字母组合th发此音', '在浊音环境中'],
    words: ['this', 'that', 'they', 'mother', 'father', 'brother', 'weather', 'with'],
    tips: '声带要振动，舌尖位置同/θ/',
  },
  '/s/': {
    pronunciation: 's音，舌尖齿龈摩擦音，清音',
    mouthShape: '舌尖接近上齿龈，气流从舌面摩擦而出',
    rules: ['字母s, c发此音', '清音，不振动声带'],
    words: ['sun', 'see', 'house', 'yes', 'class', 'nice', 'bus', 'kiss'],
    tips: '舌尖要接近但不接触齿龈',
  },
  '/z/': {
    pronunciation: 'z音，舌尖齿龈摩擦音，浊音',
    mouthShape: '舌尖接近上齿龈，声带振动',
    rules: ['字母z, s发此音', '浊音，声带要振动'],
    words: ['zoo', 'zero', 'music', 'nose', 'easy', 'please', 'his', 'dogs'],
    tips: '声带要振动，舌位同/s/',
  },
  '/ʃ/': {
    pronunciation: 'sh音，舌面后齿龈摩擦音，清音',
    mouthShape: '舌面抬起接近硬腭后部，嘴唇稍圆',
    rules: ['字母组合sh, ti, ci发此音'],
    words: ['ship', 'fish', 'wash', 'she', 'nation', 'special', 'sure', 'machine'],
    tips: '嘴唇要稍微突出',
  },
  '/ʒ/': {
    pronunciation: 'zh音，舌面后齿龈摩擦音，浊音',
    mouthShape: '舌面抬起接近硬腭后部，声带振动',
    rules: ['字母组合si, ge发此音', '较少见的音素'],
    words: ['vision', 'measure', 'pleasure', 'television', 'decision', 'garage', 'beige', 'rouge'],
    tips: '声带振动，舌位同/ʃ/',
  },
  '/h/': {
    pronunciation: 'h音，声门摩擦音',
    mouthShape: '声门稍开，气流自由通过',
    rules: ['字母h发此音', '只在元音前出现'],
    words: ['hat', 'house', 'help', 'happy', 'head', 'hand', 'hear', 'hope'],
    tips: '发音很轻，像叹气',
  },
  '/tʃ/': {
    pronunciation: 'ch音，舌面破擦音，清音',
    mouthShape: '先做/t/的动作，然后滑向/ʃ/',
    rules: ['字母组合ch, tch发此音'],
    words: ['chair', 'teacher', 'watch', 'much', 'lunch', 'church', 'kitchen', 'match'],
    tips: '要有爆破到摩擦的过程',
  },
  '/dʒ/': {
    pronunciation: 'j音，舌面破擦音，浊音',
    mouthShape: '先做/d/的动作，然后滑向/ʒ/',
    rules: ['字母j, g, dge发此音'],
    words: ['jump', 'job', 'bridge', 'large', 'orange', 'page', 'age', 'judge'],
    tips: '声带振动，有爆破到摩擦的过程',
  },
  '/tr/': {
    pronunciation: 'tr音，舌尖破擦音',
    mouthShape: '舌尖卷起，先做/t/再滑向/r/',
    rules: ['字母组合tr发此音'],
    words: ['tree', 'train', 'try', 'street', 'country', 'control', 'true', 'travel'],
    tips: '美式发音中舌尖要卷起',
  },
  '/dr/': {
    pronunciation: 'dr音，舌尖破擦音',
    mouthShape: '舌尖卷起，先做/d/再滑向/r/',
    rules: ['字母组合dr发此音'],
    words: ['dream', 'drive', 'drop', 'dress', 'drink', 'dry', 'hundred', 'children'],
    tips: '声带振动，舌尖要卷起',
  },
  '/ts/': {
    pronunciation: 'ts音，舌尖破擦音',
    mouthShape: '先做/t/的动作，然后滑向/s/',
    rules: ['常出现在词尾，复数形式'],
    words: ['cats', 'hats', 'sits', 'gets', 'wants', 'students', 'parents', 'lights'],
    tips: '要连贯发音，不要分开',
  },
  '/dz/': {
    pronunciation: 'dz音，舌尖破擦音',
    mouthShape: '先做/d/的动作，然后滑向/z/',
    rules: ['常出现在词尾，复数形式'],
    words: ['beds', 'dogs', 'bags', 'hands', 'friends', 'words', 'birds', 'cards'],
    tips: '声带振动，要连贯发音',
  },
  '/m/': {
    pronunciation: 'm音，双唇鼻音',
    mouthShape: '双唇紧闭，气流从鼻腔通过',
    rules: ['字母m发此音', '鼻音，声带振动'],
    words: ['man', 'mother', 'home', 'time', 'name', 'come', 'room', 'arm'],
    tips: '嘴唇要完全闭合',
  },
  '/n/': {
    pronunciation: 'n音，舌尖齿龈鼻音',
    mouthShape: '舌尖抵住上齿龈，气流从鼻腔通过',
    rules: ['字母n发此音', '鼻音，声带振动'],
    words: ['no', 'name', 'pen', 'sun', 'can', 'ten', 'open', 'green'],
    tips: '舌尖要抵住齿龈',
  },
  '/ŋ/': {
    pronunciation: 'ng音，舌根软腭鼻音',
    mouthShape: '舌根抵住软腭，气流从鼻腔通过',
    rules: ['字母组合ng, nk发此音'],
    words: ['sing', 'long', 'thing', 'think', 'bank', 'thank', 'young', 'strong'],
    tips: '舌根要抵住软腭，不要发/g/音',
  },
  '/l/': {
    pronunciation: 'l音，舌尖齿龈边音',
    mouthShape: '舌尖抵住上齿龈，气流从舌边通过',
    rules: ['字母l发此音', '有清晰l和模糊l之分'],
    words: ['love', 'like', 'help', 'all', 'people', 'little', 'school', 'well'],
    tips: '词尾的l要发模糊音',
  },
  '/r/': {
    pronunciation: 'r音，舌尖卷舌音',
    mouthShape: '舌尖卷起，不接触口腔任何部位',
    rules: ['字母r发此音', '美式发音要卷舌'],
    words: ['red', 'run', 'car', 'very', 'sorry', 'three', 'tree', 'from'],
    tips: '美式发音中舌尖要明显卷起',
  },
  '/j/': {
    pronunciation: 'y音，舌面半元音',
    mouthShape: '舌面抬起接近硬腭，类似/ɪ/音',
    rules: ['字母y发此音', '只出现在元音前'],
    words: ['yes', 'you', 'year', 'young', 'yellow', 'yesterday', 'yard', 'yet'],
    tips: '发音要轻快，像/ɪ/音',
  },
  '/w/': {
    pronunciation: 'w音，双唇半元音',
    mouthShape: '嘴唇圆形突出，类似/ʊ/音',
    rules: ['字母w发此音', '只出现在元音前'],
    words: ['we', 'water', 'what', 'where', 'white', 'window', 'work', 'world'],
    tips: '嘴唇要圆形突出，像/ʊ/音',
  },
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
  // 其他辅音组合
  '/tr/': 'Consonants_22a.mp3', // 使用r音
  '/dr/': 'Consonants_22a.mp3', // 使用r音
  '/ts/': 'Consonants_13a.mp3', // 使用s音
  '/dz/': 'Consonants_14a.mp3', // 使用z音
}

// 页面加载时获取参数
onLoad((options) => {
  symbol.value = decodeURIComponent(options.symbol || '')
  example.value = options.example || ''
  chinese.value = options.chinese || ''
  type.value = options.type || ''

  // 获取详细信息
  detailData.value = phoneticsDetails[symbol.value] || {}

  // 检查是否已学习
  const progress = uni.getStorageSync('phonetics_progress') || []
  isLearned.value = progress.includes(symbol.value)

  console.log('音标详情页加载:', symbol.value)
})

// 播放音标发音
function playPronunciation() {
  if (isPlaying.value)
    return

  isPlaying.value = true

  const audioFile = phoneticAudioMap[symbol.value]
  if (!audioFile) {
    uni.showToast({
      title: '音频文件未找到',
      icon: 'none',
      duration: 1500,
    })
    isPlaying.value = false
    return
  }

  try {
    const audioUrl = `/static/music/${audioFile}`
    const audio = uni.createInnerAudioContext()
    audio.src = audioUrl
    audio.autoplay = true

    audio.onPlay(() => {
      console.log('开始播放音标发音:', symbol.value)
      uni.showToast({
        title: `播放音标 ${symbol.value}`,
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
      isPlaying.value = false
    })

    audio.onEnded(() => {
      isPlaying.value = false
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
    isPlaying.value = false
  }
}

// 播放示例单词发音
function playWordPronunciation() {
  const word = example.value
  const audioUrl = `https://dict.youdao.com/dictvoice?audio=${word}&type=0` // type=0为美式发音

  // 创建音频对象
  const audio = uni.createInnerAudioContext()
  audio.src = audioUrl
  audio.autoplay = true

  audio.onPlay(() => {
    console.log('开始播放示例单词发音:', word)
    uni.showToast({
      title: `播放单词 ${word}`,
      icon: 'none',
      duration: 1000,
    })
  })

  audio.onError((res) => {
    console.error('单词音频播放失败:', res)
    uni.showToast({
      title: '单词发音播放失败',
      icon: 'none',
      duration: 1500,
    })
  })

  audio.onEnded(() => {
    audio.destroy()
  })
}

// 标记为已学习
function markAsLearned() {
  const progress = uni.getStorageSync('phonetics_progress') || []

  if (!isLearned.value) {
    progress.push(symbol.value)
    uni.setStorageSync('phonetics_progress', progress)
    isLearned.value = true

    uni.showToast({
      title: '已标记为学会',
      icon: 'success',
    })
  }
  else {
    const index = progress.indexOf(symbol.value)
    if (index > -1) {
      progress.splice(index, 1)
      uni.setStorageSync('phonetics_progress', progress)
      isLearned.value = false

      uni.showToast({
        title: '已取消学会标记',
        icon: 'none',
      })
    }
  }
}

// 练习单词
function practiceWord(word) {
  uni.showToast({
    title: `练习单词: ${word}`,
    icon: 'none',
  })
  // 这里可以添加单词练习功能
}

// 获取嘴型图片
function getMouthShapeImage() {
  // 音标到图片文件名的映射
  const imageMap = {
    '/iː/': '/static/images/mouth-shapes/mouth-i.svg',
    '/ɪ/': '/static/images/mouth-shapes/mouth-i.svg',
    '/æ/': '/static/images/mouth-shapes/mouth-a.svg',
    '/ɑː/': '/static/images/mouth-shapes/mouth-a.svg',
    '/uː/': '/static/images/mouth-shapes/mouth-u.svg',
    '/ʊ/': '/static/images/mouth-shapes/mouth-u.svg',
    '/ɔː/': '/static/images/mouth-shapes/mouth-u.svg',
  }

  return imageMap[symbol.value] || null
}
</script>

<template>
  <view class="min-h-screen bg-gray-50">
    <!-- 音标展示卡片 -->
    <view class="mx-4 mt-4 rounded-2xl bg-white p-6 shadow-sm">
      <view class="text-center">
        <!-- 音标符号 -->
        <view class="mb-2 text-6xl text-blue-600 font-bold">
          {{ symbol }}
        </view>

        <!-- 中文说明 -->
        <view class="mb-4 text-lg text-gray-600">
          {{ chinese }}
        </view>

        <!-- 示例单词 -->
        <view class="mb-4 text-xl text-gray-800 font-semibold">
          示例: {{ example }}
        </view>

        <!-- 操作按钮 -->
        <view class="mb-4 flex justify-center space-x-4">
          <sar-button type="default" :loading="isPlaying" @click="playPronunciation">
            {{ isPlaying ? '播放中...' : '🔊 音标发音' }}
          </sar-button>

          <sar-button type="default" @click="playWordPronunciation">
            🔊 单词发音
          </sar-button>
        </view>

        <!-- 学习状态按钮 -->
        <view class="flex justify-center">
          <sar-button :type="isLearned ? 'default' : 'default'" @click="markAsLearned">
            {{ isLearned ? '✓ 已学会' : '标记学会' }}
          </sar-button>
        </view>
      </view>
    </view>

    <!-- 嘴型图片卡片 -->
    <view class="mx-4 mt-4 rounded-2xl bg-white p-6 shadow-sm">
      <view class="mb-4 text-lg text-gray-800 font-semibold">
        👄 嘴型示范
      </view>

      <!-- 嘴型图片 -->
      <view class="mb-4 h-48 flex items-center justify-center rounded-xl bg-gray-100">
        <image
          v-if="getMouthShapeImage()" :src="getMouthShapeImage()" class="h-full w-full rounded-xl object-contain"
          mode="aspectFit"
        />
        <view v-else class="text-center">
          <view class="mb-2 text-4xl">
            👄
          </view>
          <view class="text-gray-500">
            嘴型图片
          </view>
          <view class="mt-1 text-sm text-gray-400">
            {{ symbol }} 发音嘴型
          </view>
        </view>
      </view>

      <!-- 嘴型说明 -->
      <view class="rounded-xl bg-blue-50 p-4">
        <view class="text-sm text-blue-800">
          {{ detailData.mouthShape || '嘴型说明暂无' }}
        </view>
      </view>
    </view>

    <!-- 发音技巧卡片 -->
    <view class="mx-4 mt-4 rounded-2xl bg-white p-6 shadow-sm">
      <view class="mb-4 text-lg text-gray-800 font-semibold">
        📖 发音技巧
      </view>

      <view class="space-y-4">
        <!-- 发音方法 -->
        <view class="rounded-xl bg-green-50 p-4">
          <view class="mb-2 text-sm text-green-800 font-medium">
            发音方法
          </view>
          <view class="text-sm text-green-700">
            {{ detailData.pronunciation || '发音方法暂无' }}
          </view>
        </view>

        <!-- 发音规则 -->
        <view class="rounded-xl bg-purple-50 p-4">
          <view class="mb-2 text-sm text-purple-800 font-medium">
            发音规则
          </view>
          <view class="space-y-1">
            <view v-for="(rule, index) in detailData.rules || []" :key="index" class="text-sm text-purple-700">
              • {{ rule }}
            </view>
          </view>
        </view>

        <!-- 学习提示 -->
        <view class="rounded-xl bg-orange-50 p-4">
          <view class="mb-2 text-sm text-orange-800 font-medium">
            学习提示
          </view>
          <view class="text-sm text-orange-700">
            {{ detailData.tips || '学习提示暂无' }}
          </view>
        </view>
      </view>
    </view>

    <!-- 相关单词卡片 -->
    <view class="mx-4 mb-4 mt-4 rounded-2xl bg-white p-6 shadow-sm">
      <view class="mb-4 text-lg text-gray-800 font-semibold">
        📝 相关单词
      </view>

      <view class="grid grid-cols-2 gap-3">
        <view
          v-for="(word, index) in detailData.words || []" :key="index"
          class="border-2 border-gray-200 rounded-xl bg-gray-50 p-3 text-center transition-all duration-200 hover:border-blue-300"
          @click="practiceWord(word)"
        >
          <view class="text-base text-gray-800 font-medium">
            {{ word }}
          </view>
          <view class="mt-1 text-xs text-gray-500">
            点击练习
          </view>
        </view>
      </view>

      <view class="mt-4 text-center">
        <view class="text-sm text-gray-500">
          通过练习这些单词来加深对 {{ symbol }} 音标的记忆
        </view>
      </view>
    </view>
  </view>
</template>

<style scoped>
.space-x-4 > * + * {
  margin-left: 1rem;
}

.space-y-1 > * + * {
  margin-top: 0.25rem;
}

.space-y-4 > * + * {
  margin-top: 1rem;
}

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
