<template>
  <section id="timeline" class="section timeline-section">
    <div class="container">
      <h2 class="section-title neon-text">发展历程</h2>
      
      <div class="timeline">
        <div class="timeline-line">
          <div class="timeline-progress" :style="{ height: progressHeight }"></div>
        </div>
        
        <div 
          v-for="(item, index) in timelineItems" 
          :key="item.id"
          class="timeline-item"
          :class="{ 'left': index % 2 === 0, 'right': index % 2 !== 0, 'visible': isItemVisible(index) }"
        >
          <div class="timeline-dot">
            <span class="dot-icon">{{ item.icon }}</span>
          </div>
          
          <div class="timeline-content glass-effect">
            <div class="timeline-date">
              <span class="year">{{ item.year }}</span>
              <span class="month">{{ item.month }}</span>
            </div>
            
            <h3 class="timeline-title">{{ item.title }}</h3>
            <p class="timeline-description">{{ item.description }}</p>
            
            <div class="timeline-milestones">
              <div v-for="(milestone, mIndex) in item.milestones" :key="mIndex" class="milestone-item">
                <span class="milestone-bullet"></span>
                <span class="milestone-text">{{ milestone }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const visibleItems = ref<Set<number>>(new Set())
const progressHeight = ref('0%')

const timelineItems = [
  {
    id: 1,
    icon: '🚀',
    year: '2018',
    month: '06',
    title: '公司成立',
    description: 'Shyugj Technology正式成立，专注于人工智能和区块链技术研发。',
    milestones: ['核心团队组建完成', '获得首轮天使投资', '成立首个研发中心']
  },
  {
    id: 2,
    icon: '💡',
    year: '2019',
    month: '03',
    title: '首款产品发布',
    description: '推出首个AI分析平台，为企业提供智能化数据分析解决方案。',
    milestones: ['AI平台Beta版发布', '获得首批企业客户', '通过ISO 9001认证']
  },
  {
    id: 3,
    icon: '🌍',
    year: '2020',
    month: '08',
    title: '全球化扩展',
    description: '业务拓展至亚太和欧洲市场，建立国际化研发团队。',
    milestones: ['新加坡分公司成立', '欧洲研发中心启动', '客户覆盖15+国家']
  },
  {
    id: 4,
    icon: '🏆',
    year: '2021',
    month: '11',
    title: '行业领先',
    description: '成为行业领先的科技解决方案提供商，获得多项行业大奖。',
    milestones: ['获得行业最佳创新奖', '完成A轮融资', '员工规模突破200人']
  },
  {
    id: 5,
    icon: '🔬',
    year: '2022',
    month: '05',
    title: '技术突破',
    description: '在大语言模型和Web3.0领域取得重大技术突破。',
    milestones: ['自研LLM模型发布', 'Web3.0解决方案上线', '获得多项技术专利']
  },
  {
    id: 6,
    icon: '🌟',
    year: '2023',
    month: '12',
    title: '未来展望',
    description: '持续创新，引领行业发展，为客户创造更大价值。',
    milestones: ['战略规划发布', '全球合作伙伴拓展', '下一代技术研发启动']
  }
]

const isItemVisible = (index: number) => {
  return visibleItems.value.has(index)
}

const handleScroll = () => {
  const timeline = document.querySelector('.timeline')
  if (!timeline) return
  
  const timelineRect = timeline.getBoundingClientRect()
  const windowHeight = window.innerHeight
  
  const progress = Math.min(
    Math.max(
      ((windowHeight - timelineRect.top) / (windowHeight + timelineRect.height)) * 100,
      0
    ),
    100
  )
  
  progressHeight.value = `${progress}%`
  
  timelineItems.forEach((_, index) => {
    const item = document.querySelectorAll('.timeline-item')[index]
    if (item) {
      const itemRect = item.getBoundingClientRect()
      if (itemRect.top < windowHeight * 0.8) {
        visibleItems.value.add(index)
      }
    }
  })
}

onMounted(() => {
  gsap.from('.timeline-item', {
    scrollTrigger: {
      trigger: '.timeline',
      start: 'top 80%',
    },
    opacity: 0,
    y: 50,
    duration: 0.8,
    stagger: 0.2,
    ease: 'power3.out'
  })

  window.addEventListener('scroll', handleScroll)
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.timeline-section {
  position: relative;
}

.timeline {
  position: relative;
  max-width: 1000px;
  margin: 60px auto 0;
  padding: 20px 0;
}

.timeline-line {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 4px;
  background: var(--glass-border);
  transform: translateX(-50%);
  border-radius: 2px;
  overflow: hidden;
}

.timeline-progress {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  background: linear-gradient(to bottom, var(--accent-color), var(--neon-pink));
  box-shadow: var(--neon-glow);
  transition: height 0.3s ease;
}

.timeline-item {
  display: flex;
  justify-content: flex-end;
  padding: 20px 0;
  position: relative;
  width: 50%;
  opacity: 0;
  transform: translateX(-50px);
  transition: all 0.6s ease;
}

.timeline-item.right {
  align-self: flex-end;
  margin-left: 50%;
  justify-content: flex-start;
  transform: translateX(50px);
}

.timeline-item.visible {
  opacity: 1;
  transform: translateX(0);
}

.timeline-dot {
  position: absolute;
  right: -20px;
  top: 40px;
  width: 40px;
  height: 40px;
  background: var(--primary-color);
  border: 3px solid var(--accent-color);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10;
  box-shadow: var(--neon-glow);
  transition: all 0.3s ease;
}

.timeline-item.right .timeline-dot {
  left: -20px;
  right: auto;
}

.timeline-dot:hover {
  transform: scale(1.2);
  background: var(--accent-color);
}

.dot-icon {
  font-size: 1.2rem;
}

.timeline-content {
  width: 85%;
  padding: 30px;
  border-radius: 20px;
  position: relative;
  transition: all 0.4s ease;
}

.timeline-content::after {
  content: '';
  position: absolute;
  right: -15px;
  top: 45px;
  width: 0;
  height: 0;
  border-top: 15px solid transparent;
  border-bottom: 15px solid transparent;
  border-left: 15px solid var(--glass-border);
}

.timeline-item.right .timeline-content::after {
  left: -15px;
  right: auto;
  border-left: none;
  border-right: 15px solid var(--glass-border);
}

.timeline-content:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 212, 255, 0.2);
}

.timeline-date {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-bottom: 15px;
}

.year {
  font-size: 2rem;
  font-weight: bold;
  color: var(--accent-color);
  text-shadow: var(--neon-glow);
}

.month {
  font-size: 1rem;
  color: var(--text-secondary);
}

.timeline-title {
  font-size: 1.4rem;
  margin-bottom: 10px;
  color: var(--text-primary);
}

.timeline-description {
  color: var(--text-secondary);
  margin-bottom: 20px;
  line-height: 1.6;
}

.timeline-milestones {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.milestone-item {
  display: flex;
  align-items: center;
  gap: 10px;
}

.milestone-bullet {
  width: 6px;
  height: 6px;
  background: var(--neon-pink);
  border-radius: 50%;
  box-shadow: 0 0 5px var(--neon-pink);
}

.milestone-text {
  color: var(--text-primary);
  font-size: 0.95rem;
}

@media (max-width: 768px) {
  .timeline-line {
    left: 30px;
  }
  
  .timeline-item,
  .timeline-item.right {
    width: 100%;
    margin-left: 0;
    justify-content: flex-start;
    padding-left: 60px;
    transform: translateX(-30px);
  }
  
  .timeline-item.visible {
    transform: translateX(0);
  }
  
  .timeline-dot,
  .timeline-item.right .timeline-dot {
    left: 10px;
    right: auto;
    width: 35px;
    height: 35px;
  }
  
  .timeline-content {
    width: 100%;
    padding: 20px;
  }
  
  .timeline-content::after,
  .timeline-item.right .timeline-content::after {
    left: -15px;
    right: auto;
    border-left: none;
    border-right: 15px solid var(--glass-border);
  }
  
  .year {
    font-size: 1.6rem;
  }
  
  .timeline-title {
    font-size: 1.2rem;
  }
}
</style>
