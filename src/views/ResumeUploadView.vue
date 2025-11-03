<script setup lang="ts">
import { ref } from 'vue'
import TitleSection from '../components/TitleSection.vue'
import { UploadFilled } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'

const currentStep = ref(0) // 当前步骤，从0开始计数，初始在第一个
const totalSteps = 3
const uploadedFiles = ref<UploadFile[]>([])

interface UploadFile {
  name: string
  url?: string
  [key: string]: unknown
}

const handleFileChange = (file: UploadFile) => {
  console.log('上传文件:', file)
  if (file && file.name) {
    uploadedFiles.value.push(file)
  }
  return false // 阻止自动上传
}

const handleExceed = () => {
  ElMessage.error('文件数量超出限制')
}

const handleRemove = (file: UploadFile) => {
  const index = uploadedFiles.value.findIndex(f => f.name === file.name)
  if (index > -1) {
    uploadedFiles.value.splice(index, 1)
  }
}

const goToLastStep = () => {
  if (currentStep.value > 0) {
    currentStep.value--
  }
}

const goToNextStep = () => {
  if (currentStep.value < totalSteps - 1) {
    currentStep.value++
  }
}

const finish = () => {
  console.log('完成上传流程')
  if (uploadedFiles.value.length > 0) {
    ElMessage.success(`文件上传成功！共上传了 ${uploadedFiles.value.length} 个文件`)
  } else {
    ElMessage.error('请选择文件')
  }
  // 这里可以添加其他完成后的逻辑
}
</script>

<template>
  <div class="resume-upload-container">
    <!-- 左侧标题区域 - 使用封装的组件 -->
    <TitleSection />

    <!-- 右侧功能区域 -->
    <div class="function-section">
      <div class="upload-card">
        <h2 class="upload-title">Upload file</h2>

        <div class="upload-area">
          <el-upload
            class="upload-demo"
            drag
            :auto-upload="false"
            :on-change="handleFileChange"
            :on-exceed="handleExceed"
            :on-remove="handleRemove"
            :file-list="uploadedFiles"
            accept=".pdf,.doc,.docx"
            :limit="5"
          >
            <el-icon class="el-icon--upload"><upload-filled /></el-icon>
            <div class="el-upload__text">
              Drag your resume file to this area, or click on the area to select the appropriate file to upload
            </div>
            <template #tip>
              <div class="el-upload__tip">
                PDF/DOC/DOCX files with a size less than 10MB
              </div>
            </template>
          </el-upload>
        </div>
      </div>

      <!-- 底部步骤指示器和按钮 -->
      <div class="bottom-section">
        <div class="step-indicator">
          <div
            v-for="step in totalSteps"
            :key="step"
            :class="['step-dot', { active: step - 1 === currentStep }]"
          ></div>
        </div>
        <div class="button-group">
          <button
            class="btn"
            :class="currentStep > 0 ? 'btn-primary' : 'btn-secondary'"
            @click="goToLastStep"
            :disabled="currentStep === 0"
          >
            Last step
          </button>
          <button
            class="btn btn-primary"
            @click="currentStep === totalSteps - 1 ? finish() : goToNextStep()"
          >
            {{ currentStep === totalSteps - 1 ? 'Finish' : 'Next' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.resume-upload-container {
  display: flex;
  height: 100vh;
  background-color: #f5f5f5; /* 外部背景颜色稍暗 */
  overflow: hidden;
}

.function-section {
  flex: 1; /* 只占屏幕1/2 */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 1.5rem;
  background-color: #ffffff; /* 更白的背景颜色 */
  border: none; /* 移除蓝色边框 */
  border-radius: 12px;
  margin: 1.5rem;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1); /* 灰色阴影 */
}

.upload-card {
  width: 100%;
  max-width: 500px;
  text-align: center;
}

.upload-title {
  font-size: 1.8rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 1.5rem;
}

.upload-area {
  margin-bottom: 2rem;
  width: 100%;
}

/* Element Plus 上传组件样式调整 */
.upload-demo {
  width: 100%;
}

/* 上传区域虚线框背景色 */
.upload-demo :deep(.el-upload-dragger) {
  background-color: #eff2f7 !important;
  border-color: #dcdfe6;
}

.upload-demo :deep(.el-upload-dragger:hover) {
  border-color: #409eff;
  background-color: #f0f7ff !important;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .resume-upload-container {
    flex-direction: column;
  }

  .function-section {
    margin: 1rem;
    padding: 1.5rem;
  }
}

.bottom-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.step-indicator {
  display: flex;
  gap: 0.5rem;
}

.step-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: #ddd;
  transition: background-color 0.3s ease;
}

.step-dot.active {
  background-color: #007bff;
}

.button-group {
  display: flex;
  gap: 1.5rem;
}

.btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 120px;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover {
  background-color: #0056b3;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #545b62;
}
</style>
