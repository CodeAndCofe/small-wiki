<script setup lang="ts">
    import Hero  from "./components/hero.vue"
    import Header from "./components/header.vue"
    import { ref } from "vue";

    const   position = ref(0);

    const   sections = (val : any) => position.value = val;
</script>

<template>
    <Header @section="sections"/>
    <Hero :index="position"/>
</template>

<style scoped>
</style>