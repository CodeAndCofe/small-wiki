<script setup lang="ts">
    import AllForOne from './characters/AllForOne.vue';
import AllMight from './characters/AllMight.vue';
import Midoriya from './characters/Midoriya.vue';
    import { ref, watch } from 'vue';

    const prop = defineProps({
        index : {
            type : Number,
            required : true,
            default : 1,
        }
    });

    const  type = ref(prop.index);

    watch(prop, (newValue, oldvalue)=>{type.value = newValue.index;})

</script>



<template>
    <Midoriya v-if="type === 0"/>
    <AllForOne v-if="type === 1"/>
    <AllMight v-if="type === 2"/>

</template>
