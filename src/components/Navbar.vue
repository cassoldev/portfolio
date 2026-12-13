<script setup>
import { useI18n } from 'vue-i18n'
import { watch, ref } from 'vue'

const { locale } = useI18n()

const selectedLanguage = ref(locale.value)

watch(selectedLanguage, (newLang) => {
    locale.value = newLang
})

function scrollToSection(id) {
    const el = document.getElementById(id)
    if (el) {
        el.scrollIntoView({ behavior: 'smooth' })
    }
}
const base = import.meta.env.BASE_URL
</script>
<template>
    <div class="navigation">
        <nav>
            <a class="nav-link" @click.prevent="scrollToSection('home')">{{ $t('home') }}</a>
            <a class="nav-link" @click.prevent="scrollToSection('about')">{{ $t('about') }}</a>
            <a class="nav-link" @click.prevent="scrollToSection('projects')">{{ $t('project') }}</a>
        </nav>
        <!--
        <select v-model="selectedLanguage">
            <option value="pt-br">Português</option>
            <option value="en">English</option>
        </select>
        -->
        <div class="language-switcher">
            <button class="lang-btn" :class="{ active: selectedLanguage === 'pt-br' }"
                @click="selectedLanguage = 'pt-br'" aria-label="Português">
                <img :src="`${base}flags/br.svg`" alt="Português" />
            </button>

            <button class="lang-btn" :class="{ active: selectedLanguage === 'en' }" @click="selectedLanguage = 'en'"
                aria-label="English">
                <img :src="`${base}flags/us.svg`" alt="English" />
            </button>
        </div>
    </div>
</template>
<style lang="css" scoped>
.navigation {
    display: flex;
    position: sticky;
    justify-content: space-between;
    top: 0;
    z-index: 10;
    background: var(--vt-c-white-soft);
    padding: 0.5rem;
}

.nav-link {
    cursor: pointer;
    text-decoration: none;
}
.language-switcher {
  display: flex;
  gap: 10px;
}

.lang-btn {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: none;
  background: transparent;
  padding: 0;
  cursor: pointer;
  opacity: 0.5;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.lang-btn img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.lang-btn.active {
  opacity: 1;
}

.lang-btn:hover {
  transform: scale(1.1);
  opacity: 1;
}
</style>