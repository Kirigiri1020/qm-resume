<script setup lang="ts">
</script>

<template>
  <div class="title-section">
    <div class="text-content">
      <h1 class="main-title">Finish!<br>
        Upload your resume
      </h1>
      <p class="description">
        Upload your resume, the platform will help you parse and optimize, you can also skip this step
      </p>
    </div>
    <div class="image-container">
      <img src="../components/img/logo.png" alt="Logo" class="logo-image" />
    </div>
  </div>
</template>

<style scoped>
.title-section {
  flex: 1;
  position: relative;
  background-color: #f5f5f5; /* 与外部背景颜色一致 */
  border: none; /* 隐藏边框 */
  height: 100vh;
  overflow: hidden;
}

.text-content {
  text-align: left;
  max-width: 350px;
  position: absolute;
  top: 2rem;
  left: 2rem;
  z-index: 1;
  height: calc(50vh - 2rem);
}

.main-title {
  font-size: 2.5rem;
  font-weight: 500;
  color: black;
  margin: 0 0 0.8rem 0;
}

.description {
  font-size: 0.9rem;
  color: #999;
  line-height: 1.4;
  margin: 0;
  max-width: 280px;
}

.image-container {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 50vh;
  display: flex;
  align-items: flex-end;
  justify-content: flex-start;
}

.logo-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: left bottom;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .title-section {
    height: auto;
  }

  .text-content {
    position: relative;
    top: auto;
    left: auto;
    height: auto;
    padding: 1.5rem;
  }

  .main-title {
    font-size: 2rem;
    margin-bottom: 0.5rem;
  }

  .description {
    font-size: 0.8rem;
    max-width: 250px;
  }

  .image-container {
    height: 40vh;
    position: relative;
    margin-top: 1rem;
  }
}
</style>
