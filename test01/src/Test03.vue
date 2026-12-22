<script setup>
const message = 'Hello Vue!'
const isActive = false

const showText1 = ()=>{
    return "啟用"
}

function showText2(){
    return "停用"
}
</script>
<template>
    <!-- 文字插值只能放在標籤和結束標籤當中，不能放在屬性 -->
    <div>
        <h1>{{ message }}</h1>
        <h2>{{ message.toUpperCase() }}</h2>
        <h1>{{ showText1() }}</h1>
        <h1>{{ showText2() }}</h1>
        <h1>{{ 1+1 }}</h1>
        <!-- <h1>{{ (判斷式)?條件成立:條件不成立 }}</h1> -->
        <h1>{{ isActive ? "啟用":"停用" }}</h1>
        <h2>{{ isActive ? showText1():showText2() }}</h2>
    </div>
</template>
<style scoped></style>