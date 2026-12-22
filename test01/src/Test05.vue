<script setup>
import { ref } from 'vue';

const count = ref(0)
// let count = 0

const handleClick1 = function(){
    count.value++;
    // count++;
    // console.log(count); 
}

const handleClick2 = (num)=>{
    count.value+=num;
}

</script>

<template>
    <div>
        <div class="big">{{ count }}</div>
        <button @click="handleClick1">點擊</button>
        <button @click="count++">直接加</button>
        <button @click="handleClick2(3)">傳參數</button>
    </div>
</template>

<style scoped>
.big{
    font-size: 60px;
}
</style>