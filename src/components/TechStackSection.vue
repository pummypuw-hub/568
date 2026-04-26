<template>
  <section id="tech" class="section tech-stack-section">
    <div class="container">
      <h2 class="section-title neon-text">技术栈</h2>
      
      <div class="tech-carousel" ref="carousel">
        <div class="carousel-track" :style="trackStyle">
          <div 
            v-for="(tech, index) in extendedTechStack" 
            :key="`${tech.id}-${index}`"
            class="tech-card glass-effect"
            :class="{ 'active': isCardActive(index) }"
            @click="goToCard(index % techStack.length)"
          >
            <div class="tech-icon">
              <span class="icon">{{ tech.icon }}</span>
            </div>
            <h3 class="tech-name">{{ tech.name }}</h3>
            <p class="tech-category">{{ tech.category }}</p>
            <div class="tech-description">{{ tech.description }}</div>
            <div class="tech-level">
              <span class="level-label">熟练度</span>
              <div class="level-bar">
                <div class="level-fill" :style="{ width: `${tech.level}%` }"></div>
              </div>
              <span class="level-value">{{ tech.level }}%</span>
            </div>
          </div>
        </div>
        
        <div class="carousel-controls">
          <button class="control-btn prev" @click="prevCard">
            <span class="arrow">←</span>
          </button>
          <button class="control-btn next" @click="nextCard">
            <span class="arrow">→</span>
          </button>
        </div>
        
        <div class="carousel-indicators">
          <button 
            v-for="(_, index) in techStack" 
            :key="index"
            class="indicator"
            :class="{ 'active': currentIndex === index }"
            @click="goToCard(index)"
          ></button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const currentIndex = ref(0)
const carousel = ref<HTMLDivElement | null>(null)
let autoPlayInterval: number

const techStack = [
  {
    id: 1,
    icon: '⚛️',
    name: 'React / Vue',
    category: '前端框架',
    description: '现代化前端框架，构建高效、响应式的用户界面',
    level: 95
  },
  {
    id: 2,
    icon: '🟢',
    name: 'Node.js',
    category: '后端开发',
    description: '高性能JavaScript运行时，构建可扩展的网络应用',
    level: 90
  },
  {
    id: 3,
    icon: '🐍',
    name: 'Python',
    category: '数据科学',
    description: 'AI/ML首选语言，强大的数据处理和科学计算能力',
    level: 92
  },
  {
    id: 4,
    icon: '☕',
    name: 'Java',
    category: '企业应用',
    description: '企业级应用开发标准，稳定可靠的平台选择',
    level: 85
  },
  {
    id: 5,
    icon: '🐳',
    name: 'Docker / K8s',
    category: '容器化',
    description: '现代化部署方案，实现应用的快速交付和扩展',
    level: 88
  },
  {
    id: 6,
    icon: '🗄️',
    name: 'PostgreSQL / MongoDB',
    category: '数据库',
    description: '关系型与非关系型数据库，满足各类存储需求',
    level: 90
  },
  {
    id: 7,
    icon: '☁️',
    name: 'AWS / Azure',
    category: '云服务',
    description: '主流云平台服务，提供弹性、安全的云端解决方案',
    level: 87
  },
  {
    id: 8,
    icon: '🔗',
    name: 'Solidity',
    category: '区块链',
    description: '智能合约开发语言，构建去中心化应用',
    level: 82
  }
]

const extendedTechStack = [...techStack, ...techStack]

const trackStyle = computed(() => ({
  transform: `translateX(-${currentIndex.value * (100 / 4)}%)`
}))

const isCardActive = (index: number) => {
  const adjustedIndex = index % techStack.length
  return adjustedIndex === currentIndex.value
}

const nextCard = () => {
  currentIndex.value = (currentIndex.value + 1) % techStack.length
}

const prevCard = () => {
  currentIndex.value = (currentIndex.value - 1 + techStack.length) % techStack.length
}

const goToCard = (index: number) => {
  currentIndex.value = index
}

onMounted(() => {
  gsap.from('.tech-card', {
    scrollTrigger: {
      trigger: '.tech-carousel',
      start: 'top 80%',
    },
    opacity: 0,
    scale: 0.8,
    duration: 0.8,
    stagger: 0.1,
    ease: 'back.out(1.7)'
  })

  autoPlayInterval = window.setInterval(() => {
    nextCard()
  }, 4000)
})

onUnmounted(() => {
  if (autoPlayInterval) {
    clearInterval(autoPlayInterval)
  }
})
</script>

<style scoped>
.tech-stack-section {
  position: relative;
  overflow: hidden;
}

.tech-carousel {
  position: relative;
  max-width: 100%;
  overflow: hidden;
  padding: 40px 0;
}

.carousel-track {
  display: flex;
  gap: 30px;
  padding: 20px;
  transition: transform 0.5s ease;
  will-change: transform;
}

.tech-card {
  min-width: 280px;
  padding: 30px;
  border-radius: 20px;
  transition: all 0.4s ease;
  position: relative;
  cursor: pointer;
}

.tech-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-radius: 20px;
  border: 2px solid transparent;
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink)) border-box;
  -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
  mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.tech-card:hover::before,
.tech-card.active::before {
  opacity: 1;
}

.tech-card:hover,
.tech-card.active {
  transform: translateY(-10px) scale(1.05);
  box-shadow: 0 20px 40px rgba(0, 212, 255, 0.3);
}

.tech-icon {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.15), rgba(255, 0, 255, 0.15));
  border-radius: 15px;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 20px;
}

.tech-icon .icon {
  font-size: 2.5rem;
}

.tech-name {
  font-size: 1.3rem;
  margin-bottom: 5px;
  color: var(--text-primary);
}

.tech-category {
  font-size: 0.9rem;
  color: var(--accent-color);
  margin-bottom: 15px;
}

.tech-description {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 20px;
}

.tech-level {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.level-label {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.level-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  overflow: hidden;
}

.level-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent-color), var(--neon-pink));
  border-radius: 4px;
  transition: width 1s ease;
  box-shadow: var(--neon-glow);
}

.level-value {
  font-size: 0.85rem;
  color: var(--accent-color);
  font-weight: bold;
  align-self: flex-end;
}

.carousel-controls {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  transform: translateY(-50%);
  display: flex;
  justify-content: space-between;
  pointer-events: none;
  z-index: 10;
}

.control-btn {
  width: 50px;
  height: 50px;
  background: var(--glass-bg);
  backdrop-filter: blur(10px);
  border: 1px solid var(--glass-border);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  pointer-events: auto;
  transition: all 0.3s ease;
  margin: 0 10px;
}

.control-btn:hover {
  background: var(--accent-color);
  box-shadow: var(--neon-glow);
}

.control-btn:hover .arrow {
  color: var(--primary-color);
}

.control-btn .arrow {
  font-size: 1.5rem;
  color: var(--accent-color);
  transition: color 0.3s ease;
}

.carousel-indicators {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-top: 30px;
}

.indicator {
  width: 12px;
  height: 12px;
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid var(--accent-color);
  border-radius: 50%;
  cursor: pointer;
  transition: all 0.3s ease;
}

.indicator:hover {
  background: rgba(0, 212, 255, 0.3);
}

.indicator.active {
  background: var(--accent-color);
  box-shadow: var(--neon-glow);
  transform: scale(1.2);
}

@media (max-width: 1024px) {
  .carousel-track {
    gap: 20px;
  }
  
  .tech-card {
    min-width: 240px;
    padding: 25px 20px;
  }
}

@media (max-width: 768px) {
  .tech-carousel {
    padding: 20px 0;
  }
  
  .carousel-track {
    gap: 15px;
    padding: 10px;
  }
  
  .tech-card {
    min-width: 200px;
    padding: 20px 15px;
  }
  
  .tech-icon {
    width: 50px;
    height: 50px;
    margin-bottom: 15px;
  }
  
  .tech-icon .icon {
    font-size: 2rem;
  }
  
  .tech-name {
    font-size: 1.1rem;
  }
  
  .control-btn {
    width: 40px;
    height: 40px;
  }
  
  .control-btn .arrow {
    font-size: 1.2rem;
  }
}
</style>
