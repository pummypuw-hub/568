<template>
  <div class="app">
    <BackgroundParticles />
    <Navigation />
    <HeroSection />
    <ServicesSection />
    <TechStackSection />
    <TimelineSection />
    <TeamSection />
    <ContactSection />
    <Footer />
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { ScrollToPlugin } from 'gsap/ScrollToPlugin'
import Navigation from './components/Navigation.vue'
import HeroSection from './components/HeroSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import TechStackSection from './components/TechStackSection.vue'
import TimelineSection from './components/TimelineSection.vue'
import TeamSection from './components/TeamSection.vue'
import ContactSection from './components/ContactSection.vue'
import Footer from './components/Footer.vue'
import BackgroundParticles from './components/BackgroundParticles.vue'

gsap.registerPlugin(ScrollTrigger, ScrollToPlugin)

onMounted(() => {
  gsap.from('.section', {
    scrollTrigger: {
      trigger: '.section',
      start: 'top 80%',
    },
    opacity: 0,
    y: 50,
    duration: 1,
    stagger: 0.2,
  })
})
</script>

<style scoped>
.app {
  position: relative;
  min-height: 100vh;
  overflow-x: hidden;
}
</style>
