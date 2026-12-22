<script setup>
import { reactive, ref } from 'vue';

const user = reactive({
    name: "小明",
    age: 25,
    email: "ming@gmail.com"
})
const items = reactive(['蘋果', '香蕉', '橘子'])

user.name = "小美"
user.age = 18
user.email = "may@gmail.com"
items.unshift("西瓜")
</script>

<template>
    <div>
        <h1>{{ items[0] }}</h1>
        <h1>{{ user.name }}</h1>
        <h2>{{ user.age }}</h2>
        <h3>{{ user.email }}</h3>
    </div>
</template>

<style scoped></style>