<script setup>
import { koffeImages } from '@/assets/images/koffe'
import { animePickerImages } from '@/assets/images/animePicker'
import { kanaBlitzImages } from '@/assets/images/kanablitz'

const projects = [
  {
    name: "Kana Blitz",
    url: "https://kanablitzoficial.vercel.app/",
    description: "projects.kanaBlitz.description",
    cover: kanaBlitzImages.cover,
    gallery: kanaBlitzImages.gallery 
  },
  {
    name: "K-offe",
    description: "projects.koffe.description",
    cover: koffeImages.cover,
    gallery: koffeImages.gallery
  },
  {
    name: "Anime Picker",
    url: "https://educassol.github.io/anime-picker/",
    description: "projects.animePicker.description",
    cover: animePickerImages.cover,
    gallery: animePickerImages.gallery
  },
]

import { ref } from 'vue'

const activeProject = ref(null)
const activeImageIndex = ref(0)

function openProject(project) {
  activeProject.value = project
  activeImageIndex.value = 0
  document.body.classList.add('modal-open')
}

function closeProject() {
  activeProject.value = null
  document.body.classList.remove('modal-open')
}

function setImage(index) {
  activeImageIndex.value = index
}

let startX = 0

function onTouchStart(e) {
  startX = e.touches[0].clientX
}

function onTouchEnd(e) {
  const endX = e.changedTouches[0].clientX
  const diff = startX - endX

  if (Math.abs(diff) > 50) {
    if (diff > 0 && activeImageIndex.value < activeProject.value.gallery.length - 1) {
      activeImageIndex.value++
    } else if (diff < 0 && activeImageIndex.value > 0) {
      activeImageIndex.value--
    }
  }
}
</script>


<template>
  <section class="projects-section" id="projects">
    <article v-for="(project, index) in projects" :key="index" class="project" :class="{ alt: index % 2 === 1 }">
      <!-- IMAGEM PRINCIPAL -->
      <div class="project-image">
        <img :src="project.cover" :alt="project.name" />
      </div>

      <!-- TEXTO -->
      <div class="project-content">
        <h2 class="project-title">
          {{ project.name }}

          <a v-if="project.url" :href="project.url" target="_blank" rel="noopener" class="external-link">
             ↗
          </a>
        </h2>
        <p>{{ $t(project.description) }}</p>

        <button class="project-button" @click="openProject(project)">
          {{ $t('seeMore') }}
        </button>
      </div>
    </article>

    <!-- MODAL -->
    <div v-if="activeProject" class="project-modal">
      <div class="modal-backdrop" @click="closeProject"></div>

      <div class="modal-content">
        <button class="close" @click="closeProject">✕</button>
        <!-- HERO / ACTIVE IMAGE -->
        <div class="hero-image" @touchstart="onTouchStart" @touchend="onTouchEnd">
          <transition name="fade-slide" mode="out-in">
            <img :key="activeImageIndex" :src="activeProject.gallery[activeImageIndex]" :alt="activeProject.name" />
          </transition>
          <div class="image-indicator">
            {{ activeImageIndex + 1 }} / {{ activeProject.gallery.length }}
          </div>
        </div>

        <!-- THUMB FLOW (DESKTOP) -->
        <div class="thumb-flow">
          <button v-for="(img, i) in activeProject.gallery" :key="i" class="thumb"
            :class="{ active: i === activeImageIndex }" @click="setImage(i)">
            <img :src="img" />
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects-section {
  width: 100%;
}

.project {
  min-height: 100vh;
  display: flex;
  align-items: center;
  gap: 80px;
  padding: 100px 10%;
  background: var(--vt-c-white);
  white-space: pre-line;
  scroll-snap-align: start;
  scroll-snap-stop: normal;
}

.project.alt {
  flex-direction: row-reverse;
  background: var(--vt-c-white-soft);
}


.project-title {
  font-size: 3rem;
  display: flex;
  align-items: center;
  gap: 12px;
}

.external-link {
  width: 48px;
  height: 48px;

  display: inline-flex;
  align-items: center;
  justify-content: center;

  border-radius: 50%;
  background-color: transparent;

  text-decoration: none;
  color: #2563EB;

  line-height: 1; 

  transition: background-color 0.2s ease, transform 0.2s ease;
}
.external-link:hover {
  transform: translate(4px, -4px);
}

.project-image {
  flex: 1;
  display: flex;
  justify-content: center;
}

.project-image img {
  width: 100%;
  max-width: 520px;
  max-height: 70vh;
  object-fit: contain;
  border-radius: 20px;
}

.project-content {
  flex: 1;
  max-width: 520px;
}

.project-content h2 {
  font-size: 3rem;
  margin-bottom: 20px;
}

.project-content p {
  font-size: 1.15rem;
  line-height: 1.6;
  margin-bottom: 30px;
}

.project-button {
  padding: 12px 26px;
  border-radius: 30px;
  border: none;
  background: #000;
  color: #fff;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.project-button:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

.project-modal {
  position: fixed;
  inset: 0;
  z-index: 1000;
}

.modal-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.65);
  backdrop-filter: blur(6px);
}

.modal-content {
  position: relative;
  background: #fff;
  width: 95%;
  max-width: 1200px;
  max-height: 92vh;
  margin: 4vh auto;
  padding: 32px;
  border-radius: 24px;
  overflow-y: auto;
}

.modal-header {
  max-width: 720px;
  margin-bottom: 20px;
}

:global(body.modal-open) {
  overflow: hidden;
  touch-action: none;
}

.close {
  position: absolute;
  top: 20px;
  right: 20px;
  font-size: 1.6rem;
  background: none;
  border: none;
  cursor: pointer;
}

.hero-image {
  width: 100%;
  height: 65vh;
  max-height: 600px;
  min-height: 420px;
  border-radius: 20px;
  overflow: hidden;
  margin-bottom: 24px;
}

.hero-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.35s ease, transform 0.35s ease;
}

.fade-slide-enter-from {
  opacity: 0;
  transform: translateX(20px);
}

.fade-slide-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}

.thumb-flow {
  display: flex;
  justify-content: center;
  gap: 14px;
  overflow-x: auto;
  padding: 10px 0 6px;
}

.thumb-flow::before,
.thumb-flow::after {
  content: "";
  flex: 0 0 20px;
}

.thumb {
  flex: 0 0 auto;
  background: none;
  border: none;
  padding: 0;
  opacity: 0.5;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.2s;
}

.thumb.active {
  opacity: 1;
  transform: scale(1.05);
}

.thumb img {
  height: 80px;
  border-radius: 2px;
  object-fit: cover;
}

.image-indicator {
  position: absolute;
  bottom: 16px;
  right: 18px;

  background: rgba(0, 0, 0, 0.55);
  backdrop-filter: blur(6px);

  color: #fff;
  font-size: 13px;
  font-weight: 500;

  padding: 6px 12px;
  border-radius: 999px;

  user-select: none;
  pointer-events: none;
}

@media (max-width: 768px) {
  .thumb-flow {
    display: none;
  }

  .modal-content {
    padding: 20px;
  }

  .hero-image {
    height: 60vh;
  }

  .image-indicator {
    bottom: 12px;
    right: 12px;
    font-size: 12px;
    padding: 5px 10px;
  }
}
</style>
