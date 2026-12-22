<script setup>
import {ref, reactive} from 'vue'

const fruits = ref([
  { id: 1, name: '蘋果' },
  { id: 2, name: '香蕉' },
  { id: 3, name: '橘子' },
])
const newFruit = ref('');

const addFruit = ()=>{
    // console.log(Date.now());
    if(!newFruit.value) return;
    fruits.value.push({ 
        id: Date.now(), 
        name: newFruit.value 
    })
    newFruit.value = ""
}

const profile = reactive({
  姓名: '小明',
  年齡: 25,
  信箱: 'ming@example.com',
  城市: '台北'
});
</script>
<template>
    <div>
        <ul>
            <!-- <li v-for="fruit in fruits" :key="fruit.id">
                {{ fruit.name }}
            </li> -->
            <li v-for="(fruit, index) in fruits" :key="'fruits' + index">
                {{ index + 1 }}. {{ fruit.name }}
                <i class="fa-solid fa-square-minus del-icon" @click="fruits.splice(index, 1)"></i>
            </li>
        </ul>
        <input type="text" v-model.trim="newFruit" @keyup.enter="addFruit">
        <br><br>
        <hr>
        <h1>個人資料</h1>
        <div v-for="(value, key) in profile" :key="key">
            {{ key }}：{{ value }}
        </div>
    </div>
</template>
<style scoped>
ul{
    li{
        display: flex;
        align-items: center;
        &:hover{
            background-color: #f7e2b2;
        }
        .del-icon{
            margin-left: auto;
            cursor: pointer;
        }
    }
}
</style>