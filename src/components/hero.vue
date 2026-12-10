<script setup>
    import { ref, watch } from 'vue';
    const prop = defineProps({
        index : {
            type : Number
        }
    });
    console.log(prop.index)
    const  type = ref(prop.index);
    watch(prop, (newValue, oldvalue)=>
    {
        console.log("watch triggered : ", newValue.index);
        type.value = newValue.index;
    })

</script>



<template>

<div class="sm:container pt-5">
    <img src="/hero.png" alt="Izuku Midoriya Deku" class="w-50 float-end user-select-none">

    <p>
        <span class="fs-2xl fw-bold">From Quirkless Dreamer to the World's Greatest Hero</span><br/>
        In a world where almost everyone is born with extraordinary powers known as Quirks,
        Izuku Midoriya was one of the few who had none. Despite being quirkless, he never
        abandoned his childhood dream of becoming a hero like his greatest inspiration,
        All Might. While others doubted him and considered his dream impossible, Izuku
        continued studying heroes, analyzing their abilities, and imagining a future where
        he could save people with a smile. His life changed when he encountered All Might,
        who recognized the courage hidden inside this young boy and chose him as the successor
        to One For All, a legendary power passed down through generations.
    </p>
</div>

<div class="sm:container">

    <p>
        <span class="fs-2xl fw-bold">One For All: The Journey Beyond His Limits</span><br/>

        Receiving One For All was only the beginning of Izuku's journey. The power was
        far greater than his body could initially handle, and every attempt to use it
        came with enormous consequences. He had to train relentlessly, strengthen his
        body, understand his abilities, and learn that becoming a hero required much
        more than possessing incredible strength. At U.A. High School, he met classmates
        who would become his friends, rivals, and partners in countless battles.

        As time passed, Izuku discovered that One For All carried more than raw power.
        It contained the abilities and wills of its previous users, allowing him to
        unlock new Quirks such as Blackwhip, Float, Danger Sense, Smokescreen, and
        Fa Jin. Each new ability brought greater responsibility and forced him to
        rethink how he approached combat and rescue operations.

        His path was never easy. He faced powerful enemies, witnessed the suffering
        caused by a broken society, and learned that even heroes could struggle with
        fear, exhaustion, and difficult decisions. His greatest enemy, Tomura Shigaraki,
        represented a threat that could not simply be defeated through strength alone.
        Izuku began to understand that saving someone sometimes meant looking beyond
        their actions and recognizing the pain that had shaped them.

        Despite everything, he continued moving forward. His determination to protect
        others never disappeared, even when the world seemed to turn against him.
        His friends stood beside him, reminding him that he did not have to carry
        every burden alone. Together, they challenged the idea that heroes must always
        sacrifice themselves in silence.

        Izuku Midoriya's story is ultimately about courage, compassion, friendship,
        and the belief that anyone can make a difference. He started as a boy without
        a Quirk, someone who was told he could never become a hero. Yet through hard
        work, determination, and an unwavering desire to save others, he proved that
        being a hero is not simply about having the strongest power. It is about
        choosing to help people, even when you are afraid, and never giving up on
        the possibility of a better world.
    </p>
</div>

</template>
