<template>
  <div class="background-particles" ref="container">
    <canvas ref="canvas"></canvas>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const container = ref<HTMLDivElement | null>(null)
const canvas = ref<HTMLCanvasElement | null>(null)
let animationId: number

interface Particle {
  x: number
  y: number
  size: number
  speedX: number
  speedY: number
  color: string
}

interface Star {
  x: number
  y: number
  size: number
  opacity: number
}

const particles: Particle[] = []
const stars: Star[] = []
const particleColors = ['#00d4ff', '#ff00ff', '#00ff88']

onMounted(() => {
  if (!canvas.value || !container.value) return

  const ctx = canvas.value.getContext('2d')
  if (!ctx) return

  const resizeCanvas = () => {
    if (!canvas.value || !container.value) return
    canvas.value.width = window.innerWidth
    canvas.value.height = window.innerHeight
  }

  const createParticles = () => {
    if (!canvas.value) return
    const particleCount = Math.floor((window.innerWidth * window.innerHeight) / 15000)
    particles.length = 0

    for (let i = 0; i < particleCount; i++) {
      particles.push({
        x: Math.random() * canvas.value.width,
        y: Math.random() * canvas.value.height,
        size: Math.random() * 3 + 1,
        speedX: (Math.random() - 0.5) * 0.5,
        speedY: (Math.random() - 0.5) * 0.5,
        color: particleColors[Math.floor(Math.random() * particleColors.length)]
      })
    }
  }

  const createStars = () => {
    if (!canvas.value) return
    const starCount = 100
    stars.length = 0

    for (let i = 0; i < starCount; i++) {
      stars.push({
        x: Math.random() * canvas.value.width,
        y: Math.random() * canvas.value.height,
        size: Math.random() * 2 + 0.5,
        opacity: Math.random()
      })
    }
  }

  const drawConnections = () => {
    if (!ctx || !canvas.value) return
    const maxDistance = 150

    for (let i = 0; i < particles.length; i++) {
      for (let j = i + 1; j < particles.length; j++) {
        const dx = particles[i].x - particles[j].x
        const dy = particles[i].y - particles[j].y
        const distance = Math.sqrt(dx * dx + dy * dy)

        if (distance < maxDistance) {
          ctx.beginPath()
          ctx.strokeStyle = `rgba(0, 212, 255, ${1 - distance / maxDistance})`
          ctx.lineWidth = 0.5
          ctx.moveTo(particles[i].x, particles[i].y)
          ctx.lineTo(particles[j].x, particles[j].y)
          ctx.stroke()
        }
      }
    }
  }

  const animate = () => {
    if (!ctx || !canvas.value) return
    ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)

    stars.forEach(star => {
      ctx.beginPath()
      ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2)
      ctx.fillStyle = `rgba(255, 255, 255, ${star.opacity})`
      ctx.fill()
      
      star.opacity += (Math.random() - 0.5) * 0.02
      star.opacity = Math.max(0.2, Math.min(1, star.opacity))
    })

    particles.forEach(particle => {
      ctx.beginPath()
      ctx.arc(particle.x, particle.y, particle.size, 0, Math.PI * 2)
      ctx.fillStyle = particle.color
      ctx.fill()

      ctx.shadowBlur = 15
      ctx.shadowColor = particle.color

      particle.x += particle.speedX
      particle.y += particle.speedY

      if (particle.x > canvas.value!.width) particle.x = 0
      if (particle.x < 0) particle.x = canvas.value!.width
      if (particle.y > canvas.value!.height) particle.y = 0
      if (particle.y < 0) particle.y = canvas.value!.height
    })

    ctx.shadowBlur = 0

    drawConnections()
    animationId = requestAnimationFrame(animate)
  }

  resizeCanvas()
  createParticles()
  createStars()
  animate()

  window.addEventListener('resize', () => {
    resizeCanvas()
    createParticles()
    createStars()
  })
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<style scoped>
.background-particles {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  background: linear-gradient(135deg, #0a0e27 0%, #1a1f3a 50%, #0f172a 100%);
}

canvas {
  display: block;
}
</style>
