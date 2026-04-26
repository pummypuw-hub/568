<template>
  <section id="hero" class="hero-section">
    <div class="hero-content">
      <div class="hero-text glass-effect">
        <h1 class="hero-title">
          <span class="title-line">引领科技未来</span>
          <span class="title-line neon-text">Shyugj Technology</span>
        </h1>
        
        <div class="typing-container">
          <span class="typing-text">{{ displayText }}</span>
          <span class="typing-cursor" :class="{ 'blinking': isTyping }">|</span>
        </div>
        
        <p class="hero-description">
          我们致力于打造最前沿的科技解决方案，用创新驱动未来，用技术改变世界。
        </p>
        
        <div class="hero-buttons">
          <button class="btn-primary" @click="scrollToSection('services')">
            了解更多
          </button>
          <button class="btn-secondary" @click="scrollToSection('contact')">
            联系我们
          </button>
        </div>
      </div>
      
      <div class="hero-visual">
        <div class="3d-cube">
          <div class="cube-face front"></div>
          <div class="cube-face back"></div>
          <div class="cube-face right"></div>
          <div class="cube-face left"></div>
          <div class="cube-face top"></div>
          <div class="cube-face bottom"></div>
        </div>
      </div>
    </div>
    
    <div class="scroll-indicator" @click="scrollToSection('services')">
      <span class="scroll-text">向下滚动</span>
      <div class="scroll-arrow"></div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const displayText = ref('')
const isTyping = ref(true)
const typingTexts = [
  '人工智能解决方案',
  '区块链技术研发',
  '云端服务架构',
  '智能数据分析'
]
let currentTextIndex = 0
let currentCharIndex = 0
let isDeleting = false
let typingTimer: number

const typeText = () => {
  const currentText = typingTexts[currentTextIndex]
  
  if (isDeleting) {
    displayText.value = currentText.substring(0, currentCharIndex - 1)
    currentCharIndex--
  } else {
    displayText.value = currentText.substring(0, currentCharIndex + 1)
    currentCharIndex++
  }

  let typeSpeed = isDeleting ? 50 : 100

  if (!isDeleting && currentCharIndex === currentText.length) {
    isTyping.value = false
    typeSpeed = 2000
    isDeleting = true
  } else if (isDeleting && currentCharIndex === 0) {
    isDeleting = false
    currentTextIndex = (currentTextIndex + 1) % typingTexts.length
    typeSpeed = 500
  }

  isTyping.value = true
  typingTimer = window.setTimeout(typeText, typeSpeed)
}

const scrollToSection = (section: string) => {
  const element = document.getElementById(section)
  if (element) {
    gsap.to(window, {
      duration: 1,
      scrollTo: { y: element, offsetY: 80 },
      ease: 'power3.inOut'
    })
  }
}

onMounted(() => {
  typeText()
  
  gsap.from('.hero-text', {
    opacity: 0,
    x: -100,
    duration: 1.5,
    ease: 'power3.out'
  })
  
  gsap.from('.hero-visual', {
    opacity: 0,
    x: 100,
    duration: 1.5,
    delay: 0.3,
    ease: 'power3.out'
  })
})

onUnmounted(() => {
  if (typingTimer) {
    clearTimeout(typingTimer)
  }
})
</script>

<style scoped>
.hero-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 100px 20px 60px;
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.hero-text {
  padding: 40px;
  border-radius: 20px;
}

.hero-title {
  font-size: 3.5rem;
  margin-bottom: 20px;
  line-height: 1.2;
}

.title-line {
  display: block;
}

.typing-container {
  margin: 20px 0;
  min-height: 40px;
}

.typing-text {
  font-size: 1.8rem;
  color: var(--neon-pink);
  text-shadow: var(--neon-pink-glow);
}

.typing-cursor {
  font-size: 1.8rem;
  color: var(--accent-color);
}

.typing-cursor.blinking {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.hero-description {
  font-size: 1.2rem;
  color: var(--text-secondary);
  margin-bottom: 30px;
  line-height: 1.8;
}

.hero-buttons {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.hero-visual {
  display: flex;
  justify-content: center;
  align-items: center;
  perspective: 1000px;
}

.3d-cube {
  width: 250px;
  height: 250px;
  position: relative;
  transform-style: preserve-3d;
  animation: rotateCube 20s infinite linear;
}

@keyframes rotateCube {
  from { transform: rotateX(0deg) rotateY(0deg); }
  to { transform: rotateX(360deg) rotateY(360deg); }
}

.cube-face {
  position: absolute;
  width: 250px;
  height: 250px;
  border: 2px solid var(--accent-color);
  background: rgba(0, 212, 255, 0.1);
  box-shadow: var(--neon-glow), inset 0 0 30px rgba(0, 212, 255, 0.3);
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 3rem;
  font-weight: bold;
  color: var(--accent-color);
  opacity: 0.8;
}

.front { transform: translateZ(125px); }
.back { transform: rotateY(180deg) translateZ(125px); }
.right { transform: rotateY(90deg) translateZ(125px); }
.left { transform: rotateY(-90deg) translateZ(125px); }
.top { transform: rotateX(90deg) translateZ(125px); }
.bottom { transform: rotateX(-90deg) translateZ(125px); }

.scroll-indicator {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  animation: float 3s infinite ease-in-out;
}

@keyframes float {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(-10px); }
}

.scroll-text {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.scroll-arrow {
  width: 30px;
  height: 30px;
  border-right: 2px solid var(--accent-color);
  border-bottom: 2px solid var(--accent-color);
  transform: rotate(45deg);
  animation: pulse 2s infinite;
}

@media (max-width: 1024px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero-title {
    font-size: 2.8rem;
  }

  .typing-text {
    font-size: 1.5rem;
  }

  .3d-cube {
    width: 200px;
    height: 200px;
  }

  .cube-face {
    width: 200px;
    height: 200px;
  }

  .front { transform: translateZ(100px); }
  .back { transform: rotateY(180deg) translateZ(100px); }
  .right { transform: rotateY(90deg) translateZ(100px); }
  .left { transform: rotateY(-90deg) translateZ(100px); }
  .top { transform: rotateX(90deg) translateZ(100px); }
  .bottom { transform: rotateX(-90deg) translateZ(100px); }
}

@media (max-width: 768px) {
  .hero-section {
    padding: 80px 15px 40px;
  }

  .hero-text {
    padding: 30px 20px;
  }

  .hero-title {
    font-size: 2.2rem;
  }

  .typing-text {
    font-size: 1.3rem;
  }

  .hero-description {
    font-size: 1rem;
  }

  .hero-buttons {
    flex-direction: column;
  }

  .3d-cube {
    width: 150px;
    height: 150px;
  }

  .cube-face {
    width: 150px;
    height: 150px;
    font-size: 2rem;
  }

  .front { transform: translateZ(75px); }
  .back { transform: rotateY(180deg) translateZ(75px); }
  .right { transform: rotateY(90deg) translateZ(75px); }
  .left { transform: rotateY(-90deg) translateZ(75px); }
  .top { transform: rotateX(90deg) translateZ(75px); }
  .bottom { transform: rotateX(-90deg) translateZ(75px); }
}
</style>
