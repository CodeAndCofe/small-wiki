<script setup lang="ts">
    import Hero  from "./components/hero.vue"
    import Header from "./components/header.vue"
    import { ref } from "vue";

    const   position = ref(0);

    const   sections = (val : any) => position.value = val;
</script>







<template>
    <Header @section="sections"/>
    <Hero v-bind:index="position"/>

</template>









<style>

@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@100..900&display=swap');

body
{
    font-family:  "Noto Sans Arabic", sans-serif;
}

.cursor-pointer {
  cursor: pointer;
}

.selected
{
    transition: background-color 0.8s ease;
    background-color: yellow;   
}

</style>