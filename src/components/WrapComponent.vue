<template>
  <div id="wrap">
    <header-component />
    <main-component />
    <footer-component />
    <modal-component />
  </div>
</template>

<script>
import FooterComponent from './wrap/FooterComponent.vue'
import HeaderComponent from './wrap/HeaderComponent.vue'
import MainComponent from './wrap/MainComponent.vue'
import ModalComponent from './wrap/ModalComponent.vue';
export default {
  components: { 
    HeaderComponent,
    MainComponent,
    FooterComponent,
    ModalComponent 
  },
    name: 'WrapComponent'
}
</script>

<style lang="scss" scoped>
  #wrap {
    width:100%;
    height:950px;
    padding-left: 200px;
    padding-bottom: 100px;
    position: relative;   
  }
</style>