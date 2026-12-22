<script setup>
import {ref} from 'vue'

const imageUrl = 'https://images.pexels.com/photos/16197273/pexels-photo-16197273.jpeg'
const link = 'https://images.pexels.com/photos/41049134/pexels-photo-41049134.jpeg'
const className = "circle"
const isLoading = ref(true)
const textColor = "pink"
const fontSizeNum = 24
</script>
<template>
    <div>
        <img :src="imageUrl"><br>
        <a :href="link" target="_blank">超連結</a><br>
        <div :class="className"></div>
        <button :disabled="isLoading">送出</button><br><br>
        <button class="btn disable">寫入</button><br><br>
        <!-- 靜態與動態樣式分開寫 -->
        <button 
            class="btn" 
            :class="{disable: isLoading}" 
            :disabled="isLoading">
            {{ isLoading ? "載入中" : "寫入2" }}
        </button>
        <br><br>
        <!-- 靜態與動態樣式放一起寫 -->
        <button 
            :class="['btn', {disable: isLoading}]" 
            :disabled="isLoading">
            {{ isLoading ? "載入中" : "寫入3" }}
        </button>
        <br><br>
        <div style="color: blue;">文字行內樣式</div>
        <div :style="{color: textColor, fontSize: fontSizeNum+'px'}">文字行內樣式</div>
    </div>
</template>
<style scoped>
img{
    width: 300px;
}
.circle{
    background-color: #f5e50c;
    width: 100px;
    height: 100px;
    border-radius: 50%;
}
.btn{
    padding: 4px;
    padding-left: 12px;
    padding-right: 12px;
    font-size: 24px;
    background-color: #0488fb;
    color: #ffffff;
    border: 0;
    border-radius: 8px;
    cursor: pointer;
    user-select: none;
    &:hover{
        background-color: #06569b;
    }
    &.disable{
        background-color: #bcbcbc;
        cursor: not-allowed;
    }
}
/* .btn:hover{} */
</style>