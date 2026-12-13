<script setup>
import Introduce from './components/Introduce.vue'
import Projects from './components/Projects.vue'
import Navbar from './components/Navbar.vue'
import AboutSection from './components/AboutSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
</script>

<template>
  <div>
    <Navbar />
    <section class="home-section" id="home">
      <header>
        <div class="wrapper">
          <Introduce msg="EDUARDO CASSOL" />
        </div>
      </header>

      <main>
        <div>
          <Projects />
        </div>

      </main>
    </section>

    <AboutSection />
    <ProjectsSection />
    
  </div>
</template>

<style scoped>
.home-section {
  display: flex;
  flex-direction: row;
  place-items: center;
  height: 100vh;
  width: 100%; 
  padding:8%;
  scroll-snap-align: start;
  scroll-snap-stop: normal;
}

header {
  line-height: 1.5;
  width: 60%;
}
main{
  width: 40%;
}

@media (min-width: 1024px) {

  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}

@media (max-width: 768px) {
  .home-section,
  .about-section {
    height: auto;
    min-height: 100vh;
  }
}
</style>
