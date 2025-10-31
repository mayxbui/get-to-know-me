<template>
  <div class="container">
    <About/>
    <Experience/>
    <Notes/>
  </div>
</template>

<script>
import About from "./components/About.vue";
import Experience from "./components/Experience.vue";
import Notes from "./components/Notes.vue";

export default{
  name:"Get To Know May Redo",
  components: {
    About,
    Experience,
    Notes,
  }
}
</script>

<style>
.container{
  position: relative;
  margin: 35px;
  padding: 40px;
}
</style>
<!-- 
<script setup>
import About from './About.vue'
import Experience from './Experience.vue'
import Helper from './Helper.vue'
import Notes from './Notes.vue'
</script>

<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">About Me</h1>
    <About />

    <h2 class="text-center mt-5 mb-4">Experience</h2>
    <Experience />

    <h2 class="text-center mt-5 mb-4">Helper</h2>
    <Helper />

    <h2 class="text-center mt-5 mb-4">Notes</h2>
    <Notes />
  </div>
</template> -->
