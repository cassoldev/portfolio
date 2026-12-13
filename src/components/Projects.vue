<script setup>
import ProjectItem from './ProjectItem.vue'
</script>

<template>
  <h1 class="projects">{{ $t('project') }}</h1>
  <ProjectItem>
    <template #heading>AnimePicker</template>
    <p v-html="$t('project1')"></p>
  </ProjectItem>
  <ProjectItem>
    <template #heading>KanaBlitz</template>
    <p v-html="$t('project2')"></p>
  </ProjectItem>
  <ProjectItem>
    <template #heading>K-offe</template>
    <p v-html="$t('project3')"></p>
  </ProjectItem>
  
</template>

<style>
.projects{
  display: flex;
  flex: 1;
  position: relative;
  margin-left: 1rem;
  font-weight: lighter;
  
}
</style>