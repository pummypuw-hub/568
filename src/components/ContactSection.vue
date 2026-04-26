<template>
  <section id="contact" class="section contact-section">
    <div class="container">
      <h2 class="section-title neon-text">联系我们</h2>
      
      <div class="contact-container">
        <div class="contact-info glass-effect">
          <h3 class="info-title">让我们开始合作</h3>
          <p class="info-description">
            无论您有任何问题或合作意向，我们都很乐意为您提供帮助。请填写表单或通过以下方式联系我们。
          </p>
          
          <div class="contact-details">
            <div class="detail-item">
              <span class="detail-icon">📍</span>
              <div class="detail-content">
                <span class="detail-label">地址</span>
                <span class="detail-value">北京市朝阳区科技园区88号</span>
              </div>
            </div>
            
            <div class="detail-item">
              <span class="detail-icon">📧</span>
              <div class="detail-content">
                <span class="detail-label">邮箱</span>
                <span class="detail-value">contact@shyugj.com</span>
              </div>
            </div>
            
            <div class="detail-item">
              <span class="detail-icon">📞</span>
              <div class="detail-content">
                <span class="detail-label">电话</span>
                <span class="detail-value">+86 400-888-8888</span>
              </div>
            </div>
            
            <div class="detail-item">
              <span class="detail-icon">⏰</span>
              <div class="detail-content">
                <span class="detail-label">工作时间</span>
                <span class="detail-value">周一至周五 9:00 - 18:00</span>
              </div>
            </div>
          </div>
          
          <div class="social-links">
            <span class="social-label">关注我们</span>
            <div class="social-icons">
              <a href="#" class="social-icon" target="_blank">
                <span>💼</span>
              </a>
              <a href="#" class="social-icon" target="_blank">
                <span>🐦</span>
              </a>
              <a href="#" class="social-icon" target="_blank">
                <span>📱</span>
              </a>
              <a href="#" class="social-icon" target="_blank">
                <span>📷</span>
              </a>
            </div>
          </div>
        </div>
        
        <div class="contact-form glass-effect">
          <form @submit.prevent="handleSubmit" novalidate>
            <div class="form-row">
              <div class="form-group">
                <label for="name" class="form-label">姓名 *</label>
                <input 
                  type="text" 
                  id="name" 
                  v-model="formData.name"
                  class="form-input"
                  :class="{ 'error': errors.name }"
                  placeholder="请输入您的姓名"
                  @blur="validateField('name')"
                >
                <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
              </div>
              
              <div class="form-group">
                <label for="email" class="form-label">邮箱 *</label>
                <input 
                  type="email" 
                  id="email" 
                  v-model="formData.email"
                  class="form-input"
                  :class="{ 'error': errors.email }"
                  placeholder="请输入您的邮箱"
                  @blur="validateField('email')"
                >
                <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
              </div>
            </div>
            
            <div class="form-group">
              <label for="company" class="form-label">公司</label>
              <input 
                type="text" 
                id="company" 
                v-model="formData.company"
                class="form-input"
                placeholder="请输入公司名称（可选）"
              >
            </div>
            
            <div class="form-group">
              <label for="phone" class="form-label">电话</label>
              <input 
                type="tel" 
                id="phone" 
                v-model="formData.phone"
                class="form-input"
                :class="{ 'error': errors.phone }"
                placeholder="请输入电话号码（可选）"
                @blur="validateField('phone')"
              >
              <span v-if="errors.phone" class="error-message">{{ errors.phone }}</span>
            </div>
            
            <div class="form-group">
              <label for="subject" class="form-label">咨询主题 *</label>
              <select 
                id="subject" 
                v-model="formData.subject"
                class="form-select"
                :class="{ 'error': errors.subject }"
                @change="validateField('subject')"
              >
                <option value="">请选择咨询主题</option>
                <option value="ai">人工智能解决方案</option>
                <option value="blockchain">区块链技术</option>
                <option value="cloud">云端服务</option>
                <option value="data">数据分析</option>
                <option value="security">网络安全</option>
                <option value="mobile">移动应用开发</option>
                <option value="other">其他</option>
              </select>
              <span v-if="errors.subject" class="error-message">{{ errors.subject }}</span>
            </div>
            
            <div class="form-group">
              <label for="message" class="form-label">留言内容 *</label>
              <textarea 
                id="message" 
                v-model="formData.message"
                class="form-textarea"
                :class="{ 'error': errors.message }"
                placeholder="请详细描述您的需求或问题..."
                rows="5"
                @blur="validateField('message')"
              ></textarea>
              <span v-if="errors.message" class="error-message">{{ errors.message }}</span>
              <span class="char-count">{{ formData.message.length }}/500</span>
            </div>
            
            <div class="form-group">
              <label class="checkbox-label">
                <input 
                  type="checkbox" 
                  v-model="formData.agree"
                  class="checkbox-input"
                  @change="validateField('agree')"
                >
                <span class="checkbox-custom"></span>
                <span class="checkbox-text">我同意接收贵公司的产品和服务信息</span>
              </label>
            </div>
            
            <button 
              type="submit" 
              class="submit-btn"
              :disabled="isSubmitting"
            >
              <span v-if="!isSubmitting">发送消息</span>
              <span v-else>发送中...</span>
            </button>
            
            <div v-if="submitSuccess" class="success-message">
              <span class="success-icon">✓</span>
              <span class="success-text">消息发送成功！我们会尽快与您联系。</span>
            </div>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import { gsap } from 'gsap'

interface FormData {
  name: string
  email: string
  company: string
  phone: string
  subject: string
  message: string
  agree: boolean
}

interface Errors {
  name?: string
  email?: string
  phone?: string
  subject?: string
  message?: string
  agree?: string
}

const formData = reactive<FormData>({
  name: '',
  email: '',
  company: '',
  phone: '',
  subject: '',
  message: '',
  agree: false
})

const errors = reactive<Errors>({})
const isSubmitting = ref(false)
const submitSuccess = ref(false)

const validateField = (field: keyof FormData): boolean => {
  errors[field] = undefined
  
  switch (field) {
    case 'name':
      if (!formData.name.trim()) {
        errors.name = '请输入您的姓名'
      } else if (formData.name.trim().length < 2) {
        errors.name = '姓名至少需要2个字符'
      }
      break
      
    case 'email':
      if (!formData.email.trim()) {
        errors.email = '请输入您的邮箱'
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
        errors.email = '请输入有效的邮箱地址'
      }
      break
      
    case 'phone':
      if (formData.phone && !/^1[3-9]\d{9}$/.test(formData.phone.replace(/\s/g, ''))) {
        errors.phone = '请输入有效的电话号码'
      }
      break
      
    case 'subject':
      if (!formData.subject) {
        errors.subject = '请选择咨询主题'
      }
      break
      
    case 'message':
      if (!formData.message.trim()) {
        errors.message = '请输入留言内容'
      } else if (formData.message.trim().length < 10) {
        errors.message = '留言内容至少需要10个字符'
      } else if (formData.message.length > 500) {
        errors.message = '留言内容不能超过500个字符'
      }
      break
  }
  
  return !errors[field]
}

const validateAll = (): boolean => {
  let isValid = true
  
  const requiredFields: (keyof FormData)[] = ['name', 'email', 'subject', 'message']
  requiredFields.forEach(field => {
    if (!validateField(field)) {
      isValid = false
    }
  })
  
  if (formData.phone && !validateField('phone')) {
    isValid = false
  }
  
  return isValid
}

const handleSubmit = async () => {
  if (!validateAll()) {
    return
  }
  
  isSubmitting.value = true
  submitSuccess.value = false
  
  try {
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    submitSuccess.value = true
    
    formData.name = ''
    formData.email = ''
    formData.company = ''
    formData.phone = ''
    formData.subject = ''
    formData.message = ''
    formData.agree = false
    
    setTimeout(() => {
      submitSuccess.value = false
    }, 5000)
    
  } catch (error) {
    console.error('提交失败:', error)
  } finally {
    isSubmitting.value = false
  }
}

onMounted(() => {
  gsap.from('.contact-info, .contact-form', {
    scrollTrigger: {
      trigger: '.contact-container',
      start: 'top 80%',
    },
    opacity: 0,
    y: 50,
    duration: 0.8,
    stagger: 0.2,
    ease: 'power3.out'
  })
})
</script>

<style scoped>
.contact-section {
  position: relative;
}

.contact-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  margin-top: 60px;
}

.contact-info,
.contact-form {
  padding: 40px;
  border-radius: 20px;
}

.info-title {
  font-size: 1.8rem;
  margin-bottom: 15px;
  color: var(--text-primary);
}

.info-description {
  color: var(--text-secondary);
  line-height: 1.7;
  margin-bottom: 30px;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 30px;
}

.detail-item {
  display: flex;
  align-items: flex-start;
  gap: 15px;
}

.detail-icon {
  font-size: 1.5rem;
  width: 40px;
  height: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(255, 0, 255, 0.1));
  border-radius: 10px;
}

.detail-content {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.detail-label {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.detail-value {
  font-size: 1rem;
  color: var(--text-primary);
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.social-label {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.social-icons {
  display: flex;
  gap: 15px;
}

.social-icon {
  width: 45px;
  height: 45px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50%;
  text-decoration: none;
  transition: all 0.3s ease;
}

.social-icon:hover {
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  transform: translateY(-3px);
  box-shadow: var(--neon-glow);
}

.social-icon span {
  font-size: 1.3rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  margin-bottom: 20px;
  position: relative;
}

.form-label {
  display: block;
  font-size: 0.9rem;
  color: var(--text-primary);
  margin-bottom: 8px;
  font-weight: 500;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 12px 15px;
  background: rgba(255, 255, 255, 0.05);
  border: 2px solid var(--glass-border);
  border-radius: 10px;
  color: var(--text-primary);
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: var(--text-secondary);
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color: var(--accent-color);
  box-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
}

.form-input.error,
.form-select.error,
.form-textarea.error {
  border-color: #ff4444;
  box-shadow: 0 0 10px rgba(255, 68, 68, 0.3);
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: linear-gradient(45deg, transparent 50%, var(--accent-color) 50%),
                    linear-gradient(135deg, var(--accent-color) 50%, transparent 50%);
  background-position: calc(100% - 20px) calc(1em + 2px),
                       calc(100% - 15px) calc(1em + 2px);
  background-size: 5px 5px,
                   5px 5px;
  background-repeat: no-repeat;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.char-count {
  position: absolute;
  bottom: -20px;
  right: 5px;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.error-message {
  display: block;
  font-size: 0.8rem;
  color: #ff4444;
  margin-top: 5px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  position: relative;
}

.checkbox-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.checkbox-custom {
  width: 20px;
  height: 20px;
  border: 2px solid var(--glass-border);
  border-radius: 5px;
  background: transparent;
  position: relative;
  transition: all 0.3s ease;
}

.checkbox-input:checked + .checkbox-custom {
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  border-color: var(--accent-color);
}

.checkbox-input:checked + .checkbox-custom::after {
  content: '✓';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: var(--primary-color);
  font-size: 0.9rem;
  font-weight: bold;
}

.checkbox-text {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.submit-btn {
  width: 100%;
  padding: 15px 30px;
  background: linear-gradient(135deg, var(--accent-color), var(--neon-pink));
  border: none;
  border-radius: 10px;
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 212, 255, 0.4);
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 212, 255, 0.6);
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success-message {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
  padding: 15px;
  background: rgba(0, 255, 136, 0.1);
  border: 1px solid rgba(0, 255, 136, 0.3);
  border-radius: 10px;
}

.success-icon {
  width: 25px;
  height: 25px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #00ff88;
  color: var(--primary-color);
  border-radius: 50%;
  font-weight: bold;
}

.success-text {
  color: #00ff88;
  font-size: 0.95rem;
}

@media (max-width: 1024px) {
  .contact-container {
    grid-template-columns: 1fr;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .contact-info,
  .contact-form {
    padding: 30px 20px;
  }
  
  .info-title {
    font-size: 1.5rem;
  }
  
  .detail-value {
    font-size: 0.9rem;
  }
}
</style>
