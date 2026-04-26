<template>
  <section id="team" class="section team-section">
    <div class="container">
      <h2 class="section-title neon-text">核心团队</h2>
      
      <div class="team-grid">
        <div 
          v-for="member in teamMembers" 
          :key="member.id"
          class="team-card glass-effect"
          @mouseenter="onMemberHover(member.id)"
          @mouseleave="onMemberLeave(member.id)"
        >
          <div class="member-avatar">
            <div class="avatar-ring"></div>
            <div class="avatar-placeholder">
              <span class="avatar-icon">{{ member.avatar }}</span>
            </div>
          </div>
          
          <div class="member-info">
            <h3 class="member-name">{{ member.name }}</h3>
            <p class="member-role">{{ member.role }}</p>
            <p class="member-bio">{{ member.bio }}</p>
          </div>
          
          <div class="member-social">
            <a 
              v-for="social in member.socials" 
              :key="social.name"
              class="social-link"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
            >
              <span class="social-icon">{{ social.icon }}</span>
            </a>
          </div>
          
          <div class="member-skills" :class="{ 'visible': activeMember === member.id }">
            <div class="skills-title">技术专长</div>
            <div class="skills-tags">
              <span v-for="(skill, index) in member.skills" :key="index" class="skill-tag">
                {{ skill }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'

const activeMember = ref<number | null>(null)

const teamMembers = [
  {
    id: 1,
    name: '张明远',
    role: 'CEO & 创始人',
    avatar: '👨‍💼',
    bio: '15年科技行业经验，前阿里巴巴技术总监，专注于AI与区块链技术研究。',
    skills: ['战略规划', 'AI架构', '团队管理', '技术创新'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'Twitter', icon: '🐦', url: '#' },
      { name: 'GitHub', icon: '🐙', url: '#' }
    ]
  },
  {
    id: 2,
    name: '李晓华',
    role: 'CTO',
    avatar: '👨‍🔬',
    bio: '斯坦福大学计算机科学博士，专注于分布式系统和机器学习算法研究。',
    skills: ['分布式系统', '机器学习', '算法设计', '系统架构'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'GitHub', icon: '🐙', url: '#' },
      { name: 'Stack Overflow', icon: '📚', url: '#' }
    ]
  },
  {
    id: 3,
    name: '王思琪',
    role: '产品总监',
    avatar: '👩‍💻',
    bio: '产品设计与用户体验专家，曾主导多款百万级用户产品的设计与开发。',
    skills: ['产品设计', '用户体验', '产品管理', '市场分析'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'Dribbble', icon: '🏀', url: '#' },
      { name: 'Behance', icon: '🎨', url: '#' }
    ]
  },
  {
    id: 4,
    name: '陈浩然',
    role: '区块链负责人',
    avatar: '👨‍💻',
    bio: '区块链技术专家，参与多个知名公链项目开发，专注于DeFi和NFT领域。',
    skills: ['Solidity', '智能合约', 'Web3', 'DeFi协议'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'GitHub', icon: '🐙', url: '#' },
      { name: 'Discord', icon: '💬', url: '#' }
    ]
  },
  {
    id: 5,
    name: '林美琪',
    role: 'AI研发主管',
    avatar: '👩‍🔬',
    bio: '人工智能领域专家，在自然语言处理和计算机视觉领域发表多篇论文。',
    skills: ['NLP', '计算机视觉', '深度学习', 'TensorFlow'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'GitHub', icon: '🐙', url: '#' },
      { name: 'Kaggle', icon: '📊', url: '#' }
    ]
  },
  {
    id: 6,
    name: '赵建峰',
    role: '前端架构师',
    avatar: '👨‍🎨',
    bio: '前端技术专家，React/Vue核心贡献者，专注于高性能Web应用开发。',
    skills: ['React', 'Vue', 'TypeScript', '性能优化'],
    socials: [
      { name: 'LinkedIn', icon: '💼', url: '#' },
      { name: 'GitHub', icon: '🐙', url: '#' },
      { name: 'Medium', icon: '📝', url: '#' }
    ]
  }
]

const onMemberHover = (id: number) => {
  activeMember.value = id
}

const onMemberLeave = () => {
  activeMember.value = null
}

onMounted(() => {
  gsap.from('.team-card', {
    scrollTrigger: {
      trigger: '.team-grid',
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
.team-section {
  position: relative;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
  margin-top: 60px;
}

.team-card {
  padding: 40px 30px;
  border-radius: 20px;
  text-align: center;
  position: relative;
  overflow: hidden;
  transition: all 0.4s ease;
  cursor: pointer;
}

.team-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--accent-color), var(--neon-pink));
  opacity: 0;
  transition: opacity 0.3s ease;
}

.team-card:hover::before {
  opacity: 1;
}

.team-card:hover {
  transform: translateY(-15px);
  box-shadow: 0 25px 50px rgba(0, 212, 255, 0.3);
}

.member-avatar {
  position: relative;
  width: 120px;
  height: 120px;
  margin: 0 auto 25px;
}

.avatar-ring {
  position: absolute;
  top: -5px;
  left: -5px;
  right: -5px;
  bottom: -5px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  opacity: 0;
  transition: opacity 0.3s ease;
  animation: rotateRing 3s infinite linear;
}

.team-card:hover .avatar-ring {
  opacity: 1;
}

@keyframes rotateRing {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.avatar-placeholder {
  position: relative;
  width: 120px;
  height: 120px;
  background: linear-gradient(135deg, var(--secondary-color), var(--primary-color));
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 3px solid var(--glass-border);
  z-index: 1;
}

.avatar-icon {
  font-size: 3rem;
}

.member-name {
  font-size: 1.5rem;
  margin-bottom: 5px;
  color: var(--text-primary);
  transition: color 0.3s ease;
}

.team-card:hover .member-name {
  color: var(--accent-color);
}

.member-role {
  font-size: 1rem;
  color: var(--neon-pink);
  margin-bottom: 15px;
}

.member-bio {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 20px;
}

.member-social {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 20px;
}

.social-link {
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  text-decoration: none;
  transition: all 0.3s ease;
}

.social-link:hover {
  background: var(--accent-color);
  transform: translateY(-3px);
  box-shadow: var(--neon-glow);
}

.social-icon {
  font-size: 1.2rem;
}

.member-skills {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--glass-bg);
  backdrop-filter: blur(20px);
  padding: 20px;
  transform: translateY(100%);
  transition: transform 0.4s ease;
  border-top: 1px solid var(--glass-border);
}

.member-skills.visible {
  transform: translateY(0);
}

.skills-title {
  font-size: 0.9rem;
  color: var(--accent-color);
  margin-bottom: 10px;
  font-weight: 600;
}

.skills-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tag {
  background: rgba(0, 212, 255, 0.1);
  color: var(--accent-color);
  padding: 5px 12px;
  border-radius: 15px;
  font-size: 0.85rem;
  border: 1px solid var(--glass-border);
  transition: all 0.3s ease;
}

.skill-tag:hover {
  background: var(--accent-color);
  color: var(--primary-color);
}

@media (max-width: 768px) {
  .team-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .team-card {
    padding: 30px 20px;
  }
  
  .member-avatar {
    width: 100px;
    height: 100px;
  }
  
  .avatar-placeholder {
    width: 100px;
    height: 100px;
  }
  
  .avatar-icon {
    font-size: 2.5rem;
  }
  
  .member-name {
    font-size: 1.3rem;
  }
}
</style>
