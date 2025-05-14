<template>
  <main id="main">
    <section1-component />
    <section2-component />
    <section3-component />
  </main>
</template>

<script>
import Section1Component from './main/Section1Component.vue'
import Section2Component from './main/Section2Component.vue'
import Section3Component from './main/Section3Component.vue'
export default {
  components: { 
    Section1Component,
    Section2Component,
    Section3Component
  },
    name: 'MainComponent'
}
</script>

<style lang="scss" scoped>
  #main {
    width:100%;
    position: relative;
    z-index: 1;
  }
</style>