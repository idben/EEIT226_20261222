<script setup>
import { ref } from 'vue';


const score = ref(75)
</script>

<template>
    <div>
        <!-- v-if 條件不成立元素不會生成 -->
        <div class="big">{{ score }}</div>
        <!-- <div v-if="score>=90">優等</div>
        <div v-else-if="score>=80">甲等</div>
        <div v-else-if="score>=70">乙等</div>
        <div v-else>不及格</div> -->

        <!-- v-show 條件不成立元素會生成，會用 js 隱藏起來 -->
        <div v-show="score>=90">優等</div>
        <div v-show="score>=80 && score < 90">甲等</div>
        <div v-show="score>=70  && score < 80">乙等</div>
        <div v-show="score < 70">不及格</div>

        <input type="number" v-model.number="score">
    </div>
</template>

<style scoped>
.big{
    font-size: 120px;
    user-select: none;
}
</style>