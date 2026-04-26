<template>
  <section id="services" class="section services-section">
    <div class="container">
      <h2 class="section-title neon-text">我们的服务</h2>
      
      <div class="services-grid">
        <div 
          v-for="service in services" 
          :key="service.id" 
          class="service-card glass-effect"
          @mouseenter="onCardHover(service.id)"
          @mouseleave="onCardLeave(service.id)"
        >
          <div class="service-icon" :class="{ 'active': activeCard === service.id }">
            <span class="icon">{{ service.icon }}</span>
          </div>
          
          <h3 class="service-title">{{ service.title }}</h3>
          <p class="service-description">{{ service.description }}</p>
          
          <div class="service-features">
            <div v-for="(feature, index) in service.features" :key="index" class="feature-item">
              <span class="feature-bullet"></span>
              <span class="feature-text">{{ feature }}</span>
            </div>
          </div>
          
          <button class="learn-more-btn" @click="scrollToSection('contact')">
            了解更多
            <span class="arrow">→</span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'

const activeCard = ref<number | null>(null)

const services = [
  {
    id: 1,
    icon: '🤖',
    title: '人工智能解决方案',
    description: '利用先进的AI技术，为企业提供智能化转型方案，提升效率与创新能力。',
    features: ['机器学习模型', '自然语言处理', '计算机视觉', '智能推荐系统']
  },
  {
    id: 2,
    icon: '🔗',
    title: '区块链技术研发',
    description: '构建安全可靠的区块链应用，实现去中心化的数据管理与价值传输。',
    features: ['智能合约开发', '公链/私链部署', 'NFT解决方案', 'DeFi应用开发']
  },
  {
    id: 3,
    icon: '☁️',
    title: '云端服务架构',
    description: '设计并实现高可用、高性能的云端架构，确保业务稳定运行。',
    features: ['微服务架构', '容器化部署', '自动扩展', '灾备方案']
  },
  {
    id: 4,
    icon: '📊',
    title: '智能数据分析',
    description: '深度挖掘数据价值，提供精准的商业洞察，助力数据驱动决策。',
    features: ['数据可视化', '预测分析', '商业智能', '数据挖掘']
  },
  {
    id: 5,
    icon: '🔒',
    title: '网络安全服务',
    description: '全方位的安全防护体系，保护您的数字资产免受威胁。',
    features: ['渗透测试', '安全审计', '威胁检测', '应急响应']
  },
  {
    id: 6,
    icon: '📱',
    title: '移动应用开发',
    description: '打造卓越的移动端体验，跨平台解决方案覆盖iOS与Android。',
    features: ['原生应用开发', '跨平台开发', 'UI/UX设计', '应用性能优化']
  }
]

const onCardHover = (id: number) => {
  activeCard.value = id
}

const onCardLeave = () => {
  activeCard.value = null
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
  gsap.from('.service-card', {
    scrollTrigger: {
      trigger: '.services-grid',
      start: 'top 80%',
    },
    opacity: 0,
    y: 50,
    duration: 0.8,
    stagger: 0.1,
    ease: 'power3.out'
  })
})
</script>

<style scoped>
.services-section {
  position: relative;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-top: 60px;
}

.service-card {
  padding: 40px;
  border-radius: 20px;
  transition: all 0.4s ease;
  position: relative;
  overflow: hidden;
  cursor: pointer;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.1), transparent);
  transition: left 0.6s ease;
}

.service-card:hover::before {
  left: 100%;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 212, 255, 0.2), var(--neon-glow);
}

.service-icon {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(255, 0, 255, 0.1));
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 25px;
  transition: all 0.4s ease;
}

.service-icon.active {
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  box-shadow: var(--neon-glow);
  transform: scale(1.1) rotate(10deg);
}

.service-icon .icon {
  font-size: 2.5rem;
}

.service-title {
  font-size: 1.5rem;
  margin-bottom: 15px;
  color: var(--text-primary);
  transition: color 0.3s ease;
}

.service-card:hover .service-title {
  color: var(--accent-color);
}

.service-description {
  color: var(--text-secondary);
  margin-bottom: 25px;
  line-height: 1.7;
}

.service-features {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 25px;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 10px;
}

.feature-bullet {
  width: 8px;
  height: 8px;
  background: var(--accent-color);
  border-radius: 50%;
  box-shadow: 0 0 5px var(--accent-color);
}

.feature-text {
  color: var(--text-primary);
  font-size: 0.95rem;
}

.learn-more-btn {
  background: transparent;
  border: none;
  color: var(--accent-color);
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 0;
  transition: all 0.3s ease;
}

.learn-more-btn:hover {
  color: var(--neon-pink);
  gap: 15px;
}

.learn-more-btn .arrow {
  transition: transform 0.3s ease;
}

.learn-more-btn:hover .arrow {
  transform: translateX(5px);
}

@media (max-width: 768px) {
  .services-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .service-card {
    padding: 30px 20px;
  }

  .service-icon {
    width: 60px;
    height: 60px;
  }

  .service-icon .icon {
    font-size: 2rem;
  }

  .service-title {
    font-size: 1.3rem;
  }
}
</style>
