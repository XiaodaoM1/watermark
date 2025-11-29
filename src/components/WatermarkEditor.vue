<template>
  <div class="watermark-editor">
    <div class="container">
      <!-- 标题区域 -->
      <header class="header">
        <div class="title-wrapper">
          <div class="icon-wrapper">
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                    d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
          </div>
          <div>
            <h1 class="title">图片水印工具</h1>
            <p class="subtitle">轻松为您的图片添加专业水印</p>
          </div>
        </div>
      </header>

      <div class="main-content">
        <!-- 左侧控制面板 -->
        <div class="control-panel">
          <!-- 上传区域 -->
          <section class="card upload-card">
            <h2 class="section-title">
              <span class="title-icon">📤</span>
              上传图片
            </h2>
            <div 
              class="upload-area" 
              :class="{ 'dragover': isDragging }"
              @click="triggerFileInput"
              @dragover.prevent="isDragging = true"
              @dragleave="isDragging = false"
              @drop.prevent="handleDrop"
            >
              <input 
                ref="imageInput" 
                type="file" 
                accept="image/*" 
                @change="handleImageUpload"
                hidden
              />
              <div class="upload-content">
                <div class="upload-icon">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                          d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12" />
                  </svg>
                </div>
                <p class="upload-text">点击或拖拽上传图片</p>
                <small class="upload-hint">支持 JPG、PNG、GIF 等格式</small>
              </div>
            </div>
          </section>

          <!-- 水印设置 -->
          <section class="card settings-card">
            <h2 class="section-title">
              <span class="title-icon">⚙️</span>
              水印设置
            </h2>

            <!-- 水印类型 -->
            <div class="form-group">
              <label class="form-label">水印类型</label>
              <div class="radio-group">
                <label class="radio-option" :class="{ active: watermarkType === 'text' }">
                  <input type="radio" v-model="watermarkType" value="text" hidden />
                  <span class="radio-icon">✏️</span>
                  <span>文字水印</span>
                </label>
                <label class="radio-option" :class="{ active: watermarkType === 'image' }">
                  <input type="radio" v-model="watermarkType" value="image" hidden />
                  <span class="radio-icon">🖼️</span>
                  <span>图片水印</span>
                </label>
              </div>
            </div>

            <!-- 文字水印设置 -->
            <transition name="fade">
              <div v-if="watermarkType === 'text'" class="settings-group">
                <div class="form-group">
                  <label class="form-label">水印文字</label>
                  <input 
                    type="text" 
                    v-model="watermarkText" 
                    class="text-input"
                    placeholder="请输入水印文字"
                  />
                </div>

                <div class="form-group">
                  <label class="form-label">
                    字体大小
                    <span class="value-badge">{{ fontSize }}px</span>
                  </label>
                  <input 
                    type="range" 
                    v-model.number="fontSize" 
                    min="12" 
                    max="200" 
                    class="slider"
                  />
                </div>

                <div class="form-group">
                  <label class="form-label">字体颜色</label>
                  <div class="color-picker-wrapper">
                    <input 
                      type="color" 
                      v-model="fontColor" 
                      class="color-input"
                    />
                    <span class="color-value">{{ fontColor }}</span>
                  </div>
                </div>
              </div>
            </transition>

            <!-- 图片水印设置 -->
            <transition name="fade">
              <div v-if="watermarkType === 'image'" class="settings-group">
                <div class="form-group">
                  <label class="form-label">水印图片</label>
                  <input 
                    type="file" 
                    @change="handleWatermarkImageUpload"
                    accept="image/*"
                    class="file-input"
                  />
                </div>

                <div class="form-group">
                  <label class="form-label">
                    水印大小
                    <span class="value-badge">{{ watermarkScale }}%</span>
                  </label>
                  <input 
                    type="range" 
                    v-model.number="watermarkScale" 
                    min="10" 
                    max="100" 
                    class="slider"
                  />
                </div>
              </div>
            </transition>

            <!-- 通用设置 -->
            <div class="form-group">
              <label class="form-label">
                透明度
                <span class="value-badge">{{ opacity }}</span>
              </label>
              <input 
                type="range" 
                v-model.number="opacity" 
                min="0" 
                max="1" 
                step="0.1" 
                class="slider"
              />
            </div>

            <!-- 位置选择 -->
            <div class="form-group">
              <label class="form-label">水印位置</label>
              <div class="position-grid">
                <button 
                  v-for="pos in positions" 
                  :key="pos.value"
                  class="position-btn"
                  :class="{ active: position === pos.value }"
                  @click="position = pos.value"
                  :title="pos.label"
                >
                  {{ pos.icon }}
                </button>
              </div>
            </div>

            <!-- 平铺模式 -->
            <div class="form-group">
              <label class="checkbox-label">
                <input type="checkbox" v-model="tileMode" class="checkbox" />
                <span class="checkbox-text">
                  <span class="checkbox-icon">🔲</span>
                  平铺模式
                </span>
              </label>
            </div>

            <!-- 操作按钮 -->
            <div class="button-group">
              <button 
                class="btn btn-primary" 
                @click="applyWatermark"
                :disabled="!originalImage"
              >
                <span>✨</span>
                应用水印
              </button>
              <button 
                class="btn btn-secondary" 
                @click="resetCanvas"
                :disabled="!originalImage"
              >
                <span>🔄</span>
                重置
              </button>
            </div>
          </section>
        </div>

        <!-- 右侧预览区域 -->
        <div class="preview-panel">
          <div class="card preview-card">
            <h2 class="section-title">
              <span class="title-icon">👁️</span>
              预览
            </h2>
            <div class="canvas-wrapper">
              <canvas ref="canvas" class="canvas" :class="{ visible: originalImage }"></canvas>
              <div v-if="!originalImage" class="placeholder">
                <div class="placeholder-icon">📷</div>
                <p class="placeholder-text">请先上传图片</p>
              </div>
            </div>
            <div class="download-section">
              <button 
                class="btn btn-success" 
                @click="downloadImage"
                :disabled="!originalImage"
              >
                <span>💾</span>
                下载图片
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 响应式数据
const canvas = ref(null)
const imageInput = ref(null)
const originalImage = ref(null)
const watermarkImage = ref(null)
const isDragging = ref(false)

const watermarkType = ref('text')
const watermarkText = ref('Sample Watermark')
const fontSize = ref(40)
const fontColor = ref('#ffffff')
const opacity = ref(0.5)
const watermarkScale = ref(30)
const position = ref('center')
const tileMode = ref(false)

// 位置选项
const positions = [
  { value: 'top-left', icon: '↖', label: '左上' },
  { value: 'top-center', icon: '↑', label: '中上' },
  { value: 'top-right', icon: '↗', label: '右上' },
  { value: 'center-left', icon: '←', label: '左中' },
  { value: 'center', icon: '✦', label: '居中' },
  { value: 'center-right', icon: '→', label: '右中' },
  { value: 'bottom-left', icon: '↙', label: '左下' },
  { value: 'bottom-center', icon: '↓', label: '中下' },
  { value: 'bottom-right', icon: '↘', label: '右下' }
]

let ctx = null

onMounted(() => {
  ctx = canvas.value.getContext('2d')
})

// 触发文件选择
const triggerFileInput = () => {
  imageInput.value.click()
}

// 处理拖拽放下
const handleDrop = (e) => {
  isDragging.value = false
  const file = e.dataTransfer.files[0]
  if (file && file.type.startsWith('image/')) {
    loadImage(file)
  }
}

// 处理图片上传
const handleImageUpload = (e) => {
  const file = e.target.files[0]
  if (file) {
    loadImage(file)
  }
}

// 加载图片
const loadImage = (file) => {
  const reader = new FileReader()
  reader.onload = (e) => {
    const img = new Image()
    img.onload = () => {
      originalImage.value = img
      displayImage()
    }
    img.src = e.target.result
  }
  reader.readAsDataURL(file)
}

// 显示图片
const displayImage = () => {
  if (!originalImage.value) return
  
  const img = originalImage.value
  const maxWidth = 800
  const maxHeight = 600
  let width = img.width
  let height = img.height
  
  if (width > maxWidth) {
    height = (maxWidth / width) * height
    width = maxWidth
  }
  if (height > maxHeight) {
    width = (maxHeight / height) * width
    height = maxHeight
  }
  
  canvas.value.width = width
  canvas.value.height = height
  
  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)
  ctx.drawImage(img, 0, 0, width, height)
}

// 处理水印图片上传
const handleWatermarkImageUpload = (e) => {
  const file = e.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (event) => {
      const img = new Image()
      img.onload = () => {
        watermarkImage.value = img
      }
      img.src = event.target.result
    }
    reader.readAsDataURL(file)
  }
}

// 应用水印
const applyWatermark = () => {
  if (!originalImage.value) {
    alert('请先上传图片！')
    return
  }
  
  if (watermarkType.value === 'text') {
    applyTextWatermark()
  } else {
    applyImageWatermark()
  }
}

// 应用文字水印
const applyTextWatermark = () => {
  const text = watermarkText.value.trim()
  if (!text) {
    alert('请输入水印文字！')
    return
  }
  
  displayImage()
  
  ctx.font = `bold ${fontSize.value}px Arial`
  ctx.fillStyle = fontColor.value
  ctx.globalAlpha = opacity.value
  
  if (tileMode.value) {
    drawTiledTextWatermark(text, fontSize.value)
  } else {
    const pos = calculatePosition(ctx.measureText(text).width, fontSize.value)
    ctx.fillText(text, pos.x, pos.y)
  }
  
  ctx.globalAlpha = 1.0
}

// 平铺文字水印
const drawTiledTextWatermark = (text, size) => {
  const textWidth = ctx.measureText(text).width
  const spacing = 100
  
  ctx.save()
  ctx.translate(canvas.value.width / 2, canvas.value.height / 2)
  ctx.rotate(-30 * Math.PI / 180)
  
  const rows = Math.ceil(canvas.value.height / (size + spacing)) + 2
  const cols = Math.ceil(canvas.value.width / (textWidth + spacing)) + 2
  
  for (let i = -rows; i < rows; i++) {
    for (let j = -cols; j < cols; j++) {
      ctx.fillText(text, j * (textWidth + spacing), i * (size + spacing))
    }
  }
  
  ctx.restore()
}

// 应用图片水印
const applyImageWatermark = () => {
  if (!watermarkImage.value) {
    alert('请先上传水印图片！')
    return
  }
  
  displayImage()
  
  const scale = watermarkScale.value / 100
  const wmWidth = watermarkImage.value.width * scale
  const wmHeight = watermarkImage.value.height * scale
  
  ctx.globalAlpha = opacity.value
  
  if (tileMode.value) {
    drawTiledImageWatermark(wmWidth, wmHeight)
  } else {
    const pos = calculatePosition(wmWidth, wmHeight)
    ctx.drawImage(watermarkImage.value, pos.x, pos.y, wmWidth, wmHeight)
  }
  
  ctx.globalAlpha = 1.0
}

// 平铺图片水印
const drawTiledImageWatermark = (wmWidth, wmHeight) => {
  const spacing = 50
  const rows = Math.ceil(canvas.value.height / (wmHeight + spacing)) + 1
  const cols = Math.ceil(canvas.value.width / (wmWidth + spacing)) + 1
  
  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < cols; j++) {
      const x = j * (wmWidth + spacing)
      const y = i * (wmHeight + spacing)
      ctx.drawImage(watermarkImage.value, x, y, wmWidth, wmHeight)
    }
  }
}

// 计算水印位置
const calculatePosition = (width, height) => {
  const padding = 20
  let x = 0, y = 0
  
  switch (position.value) {
    case 'top-left':
      x = padding
      y = height + padding
      break
    case 'top-center':
      x = (canvas.value.width - width) / 2
      y = height + padding
      break
    case 'top-right':
      x = canvas.value.width - width - padding
      y = height + padding
      break
    case 'center-left':
      x = padding
      y = (canvas.value.height + height) / 2
      break
    case 'center':
      x = (canvas.value.width - width) / 2
      y = (canvas.value.height + height) / 2
      break
    case 'center-right':
      x = canvas.value.width - width - padding
      y = (canvas.value.height + height) / 2
      break
    case 'bottom-left':
      x = padding
      y = canvas.value.height - padding
      break
    case 'bottom-center':
      x = (canvas.value.width - width) / 2
      y = canvas.value.height - padding
      break
    case 'bottom-right':
      x = canvas.value.width - width - padding
      y = canvas.value.height - padding
      break
  }
  
  return { x, y }
}

// 下载图片
const downloadImage = () => {
  if (!originalImage.value) return
  
  const link = document.createElement('a')
  link.download = 'watermarked-image.png'
  link.href = canvas.value.toDataURL('image/png')
  link.click()
}

// 重置画布
const resetCanvas = () => {
  if (originalImage.value) {
    displayImage()
  }
}
</script>

<style scoped>
.watermark-editor {
  width: 100%;
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
}

/* 标题区域 */
.header {
  margin-bottom: 30px;
  animation: fadeInDown 0.6s ease;
}

.title-wrapper {
  display: flex;
  align-items: center;
  gap: 20px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(20px);
  padding: 25px 35px;
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.icon-wrapper {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.icon-wrapper .icon {
  width: 35px;
  height: 35px;
  color: white;
}

.title {
  font-size: 2.2em;
  color: white;
  margin: 0;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.subtitle {
  color: rgba(255, 255, 255, 0.9);
  margin: 5px 0 0 0;
  font-size: 1.05em;
}

/* 主内容区 */
.main-content {
  display: grid;
  grid-template-columns: 420px 1fr;
  gap: 25px;
  align-items: start;
}

/* 卡片样式 */
.card {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 25px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.5);
  animation: fadeInUp 0.6s ease;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3em;
  color: #333;
  margin: 0 0 20px 0;
  padding-bottom: 15px;
  border-bottom: 2px solid #f0f0f0;
}

.title-icon {
  font-size: 1.2em;
}

/* 上传区域 */
.upload-card {
  margin-bottom: 20px;
}

.upload-area {
  border: 3px dashed #667eea;
  border-radius: 12px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background: linear-gradient(135deg, #f8f9ff 0%, #f0f2ff 100%);
}

.upload-area:hover {
  border-color: #764ba2;
  background: linear-gradient(135deg, #f0f2ff 0%, #e8ebff 100%);
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.upload-area.dragover {
  border-color: #764ba2;
  background: linear-gradient(135deg, #e8ebff 0%, #dde0ff 100%);
  transform: scale(1.02);
}

.upload-content {
  pointer-events: none;
}

.upload-icon {
  width: 60px;
  height: 60px;
  margin: 0 auto 15px;
  color: #667eea;
  animation: float 3s ease-in-out infinite;
}

.upload-icon svg {
  width: 100%;
  height: 100%;
}

.upload-text {
  font-size: 1.1em;
  color: #333;
  margin: 0 0 8px 0;
  font-weight: 600;
}

.upload-hint {
  color: #666;
  font-size: 0.9em;
}

/* 表单元素 */
.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
  color: #333;
  font-weight: 600;
  font-size: 0.95em;
}

.value-badge {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 3px 12px;
  border-radius: 20px;
  font-size: 0.9em;
  font-weight: 600;
}

.text-input {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1em;
  transition: all 0.3s ease;
  background: white;
}

.text-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.slider {
  width: 100%;
  height: 8px;
  background: linear-gradient(90deg, #e0e0e0 0%, #667eea 100%);
  border-radius: 4px;
  outline: none;
  -webkit-appearance: none;
  cursor: pointer;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  cursor: pointer;
  border-radius: 50%;
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.4);
  transition: transform 0.2s ease;
}

.slider::-webkit-slider-thumb:hover {
  transform: scale(1.2);
}

.slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  cursor: pointer;
  border-radius: 50%;
  border: none;
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.4);
}

.color-picker-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
}

.color-input {
  width: 60px;
  height: 45px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.color-input:hover {
  border-color: #667eea;
  transform: scale(1.05);
}

.color-value {
  font-family: 'Courier New', monospace;
  color: #666;
  font-weight: 600;
}

.file-input {
  width: 100%;
  padding: 10px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: white;
}

.file-input:hover {
  border-color: #667eea;
}

/* 单选按钮组 */
.radio-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.radio-option {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  border: 2px solid #e0e0e0;
  background: white;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.radio-option:hover {
  border-color: #667eea;
  background: #f8f9ff;
  transform: translateY(-2px);
}

.radio-option.active {
  border-color: #667eea;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.radio-icon {
  font-size: 1.2em;
}

/* 位置网格 */
.position-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.position-btn {
  padding: 14px 8px;
  border: 2px solid #e0e0e0;
  background: white;
  border-radius: 10px;
  cursor: pointer;
  font-size: 1.2em;
  transition: all 0.3s ease;
}

.position-btn:hover {
  border-color: #667eea;
  background: #f8f9ff;
  transform: translateY(-2px);
}

.position-btn.active {
  border-color: #667eea;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

/* 复选框 */
.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  padding: 12px 16px;
  background: #f8f9ff;
  border-radius: 10px;
  transition: all 0.3s ease;
}

.checkbox-label:hover {
  background: #f0f2ff;
}

.checkbox {
  margin-right: 12px;
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.checkbox-text {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: #333;
}

.checkbox-icon {
  font-size: 1.1em;
}

/* 按钮 */
.button-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 25px;
}

.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 14px 24px;
  border: none;
  border-radius: 12px;
  font-size: 1em;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn span {
  font-size: 1.2em;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-secondary {
  background: linear-gradient(135deg, #e0e0e0 0%, #d0d0d0 100%);
  color: #333;
}

.btn-secondary:hover:not(:disabled) {
  background: linear-gradient(135deg, #d0d0d0 0%, #c0c0c0 100%);
  transform: translateY(-2px);
}

.btn-success {
  background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
  color: white;
  width: 100%;
  box-shadow: 0 4px 15px rgba(72, 187, 120, 0.3);
}

.btn-success:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(72, 187, 120, 0.4);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none !important;
}

/* 预览面板 */
.preview-card {
  min-height: 700px;
  display: flex;
  flex-direction: column;
}

.canvas-wrapper {
  position: relative;
  background: linear-gradient(135deg, #f5f5f5 0%, #e8e8e8 100%);
  border-radius: 12px;
  min-height: 550px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-bottom: 20px;
  flex: 1;
}

.canvas {
  max-width: 100%;
  max-height: 550px;
  border-radius: 8px;
  display: none;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.canvas.visible {
  display: block;
  animation: zoomIn 0.4s ease;
}

.placeholder {
  text-align: center;
  animation: pulse 2s ease-in-out infinite;
}

.placeholder-icon {
  font-size: 5em;
  margin-bottom: 15px;
  opacity: 0.3;
}

.placeholder-text {
  color: #999;
  font-size: 1.3em;
  margin: 0;
}

.download-section {
  text-align: center;
}

/* 动画 */
@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

@keyframes zoomIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes pulse {
  0%, 100% {
    opacity: 0.3;
  }
  50% {
    opacity: 0.5;
  }
}

.fade-enter-active, .fade-leave-active {
  transition: all 0.3s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .main-content {
    grid-template-columns: 1fr;
  }

  .title {
    font-size: 1.8em;
  }
}

@media (max-width: 768px) {
  .watermark-editor {
    padding: 15px;
  }

  .title-wrapper {
    padding: 20px;
  }

  .icon-wrapper {
    width: 50px;
    height: 50px;
  }

  .icon-wrapper .icon {
    width: 28px;
    height: 28px;
  }

  .title {
    font-size: 1.5em;
  }

  .subtitle {
    font-size: 0.95em;
  }

  .button-group {
    grid-template-columns: 1fr;
  }

  .radio-group {
    grid-template-columns: 1fr;
  }

  .position-grid {
    gap: 5px;
  }

  .position-btn {
    font-size: 1em;
    padding: 10px 5px;
  }
}
</style>
