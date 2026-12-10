<script setup lang="ts">
    import { ref } from 'vue';
    const   characters = ["Midoriya", "All Might", "All for one"];
    const  pos  = ref(0);
    const changePose = (index : number, e : any) =>
    {
        pos.value = index;
        emit('section', pos.value);
    }

    const   emit = defineEmits(['section']);


</script>


<template>
        <header class="sm:container bg-dark text-white d-flex flex-row justify-content-between align-items-center py-3 px-11 position-relative bg-subtle-primary user-select-none">
        <h3 class="mb-0 fg-primary">My Hero Wiki</h3>

        <nav>
            <ul class="d-flex gap-4 align-items-center mb-0 list-unstyled Segoe UI">
                <li v-for="(person, index) in characters" :class="['cursor-pointer', 'p-2', 'rounded-1', 'fg-primary', pos ===index ? 'selected' : '']" :key="index" @click="changePose(index)" >{{ person }}</li>
            </ul>
        </nav>
    </header>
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