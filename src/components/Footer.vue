<template>
  <footer class="footer glass-effect">
    <div class="container">
      <div class="footer-content">
        <div class="footer-brand">
          <div class="logo">
            <span class="logo-text">Shyugj</span>
            <span class="logo-accent">Tech</span>
          </div>
          <p class="brand-description">
            引领科技未来，用创新驱动发展，用技术改变世界。我们致力于为企业提供最前沿的科技解决方案。
          </p>
          <div class="footer-social">
            <a href="#" class="social-link" target="_blank">
              <span class="icon">💼</span>
            </a>
            <a href="#" class="social-link" target="_blank">
              <span class="icon">🐦</span>
            </a>
            <a href="#" class="social-link" target="_blank">
              <span class="icon">🐙</span>
            </a>
            <a href="#" class="social-link" target="_blank">
              <span class="icon">📱</span>
            </a>
          </div>
        </div>
        
        <div class="footer-links">
          <div class="links-column">
            <h4 class="column-title">快速链接</h4>
            <ul class="links-list">
              <li><a href="#" @click.prevent="scrollToSection('hero')">首页</a></li>
              <li><a href="#" @click.prevent="scrollToSection('services')">服务</a></li>
              <li><a href="#" @click.prevent="scrollToSection('tech')">技术</a></li>
              <li><a href="#" @click.prevent="scrollToSection('team')">团队</a></li>
            </ul>
          </div>
          
          <div class="links-column">
            <h4 class="column-title">服务项目</h4>
            <ul class="links-list">
              <li><a href="#">人工智能</a></li>
              <li><a href="#">区块链</a></li>
              <li><a href="#">云端服务</a></li>
              <li><a href="#">数据分析</a></li>
            </ul>
          </div>
          
          <div class="links-column">
            <h4 class="column-title">联系我们</h4>
            <ul class="links-list">
              <li><a href="mailto:contact@shyugj.com">contact@shyugj.com</a></li>
              <li><a href="tel:+864008888888">+86 400-888-8888</a></li>
              <li><a href="#">北京市朝阳区</a></li>
              <li><a href="#">科技园区88号</a></li>
            </ul>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <div class="bottom-content">
          <p class="copyright">
            © 2024 Shyugj Technology. All rights reserved.
          </p>
          <div class="legal-links">
            <a href="#">隐私政策</a>
            <span class="divider">|</span>
            <a href="#">服务条款</a>
            <span class="divider">|</span>
            <a href="#">Cookie 设置</a>
          </div>
        </div>
      </div>
    </div>
    
    <div class="neon-line"></div>
  </footer>
</template>

<script setup lang="ts">
import { gsap } from 'gsap'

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
</script>

<style scoped>
.footer {
  position: relative;
  margin-top: 100px;
  padding: 60px 0 0;
  border-top: 1px solid var(--glass-border);
}

.neon-line {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--accent-color), var(--neon-pink), transparent);
  box-shadow: var(--neon-glow);
}

.footer-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
  margin-bottom: 40px;
}

.footer-brand {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.logo {
  font-size: 2rem;
  font-weight: bold;
  display: flex;
  gap: 5px;
}

.logo-text {
  color: var(--text-primary);
}

.logo-accent {
  color: var(--accent-color);
  text-shadow: var(--neon-glow);
}

.brand-description {
  color: var(--text-secondary);
  line-height: 1.7;
  font-size: 0.95rem;
}

.footer-social {
  display: flex;
  gap: 15px;
}

.social-link {
  width: 40px;
  height: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  text-decoration: none;
  transition: all 0.3s ease;
}

.social-link:hover {
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  transform: translateY(-3px);
  box-shadow: var(--neon-glow);
}

.social-link .icon {
  font-size: 1.2rem;
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
}

.links-column {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.column-title {
  font-size: 1.1rem;
  color: var(--text-primary);
  margin-bottom: 10px;
  position: relative;
}

.column-title::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  width: 40px;
  height: 2px;
  background: linear-gradient(90deg, var(--accent-color), var(--neon-pink));
}

.links-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.links-list a {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  position: relative;
  padding-left: 0;
}

.links-list a::before {
  content: '›';
  position: absolute;
  left: -15px;
  color: var(--accent-color);
  opacity: 0;
  transition: all 0.3s ease;
}

.links-list a:hover {
  color: var(--accent-color);
  padding-left: 15px;
}

.links-list a:hover::before {
  opacity: 1;
  left: 0;
}

.footer-bottom {
  padding: 25px 0;
  border-top: 1px solid var(--glass-border);
}

.bottom-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.copyright {
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.legal-links {
  display: flex;
  align-items: center;
  gap: 15px;
}

.legal-links a {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 0.85rem;
  transition: color 0.3s ease;
}

.legal-links a:hover {
  color: var(--accent-color);
}

.divider {
  color: var(--text-secondary);
  opacity: 0.5;
}

@media (max-width: 1024px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .footer-links {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .footer {
    padding: 40px 0 0;
    margin-top: 60px;
  }
  
  .footer-links {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .bottom-content {
    flex-direction: column;
    text-align: center;
  }
  
  .legal-links {
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .logo {
    font-size: 1.6rem;
  }
}
</style>
