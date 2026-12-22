<script setup>
    import {ref} from 'vue'
    const message = ref("Hello Vue!!")
    const count = ref(0)
    const isVisible = ref(true)
    const items = ref(['蘋果', '香蕉', '橘子'])
    // 響應式資料在 template 中可以直接使用
    // 在 script 中要多 .value 才能讀取與修改
    count.value +=1
    items.value.unshift("葡萄")
    items.value[1] = "西瓜"
</script>
<template>
    <div>
        <h1>{{ message }}</h1>
        <h1>{{ count }}</h1>
        <h1>{{ isVisible }}</h1>
        <h1>{{ items[count] }}</h1>
    </div>
</template>
<style scoped>
h1{
    font-weight: bold;
    color: #09da56;
}
</style>