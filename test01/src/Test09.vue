<script setup>
import {ref} from 'vue'

const fruits = ref([
  { id: 1, name: '蘋果' },
  { id: 2, name: '香蕉' },
  { id: 3, name: '橘子' },
])
const newFruit = ref('');

</script>
<template>
    <div>
        <ul>
            <!-- <li v-for="fruit in fruits" :key="fruit.id">
                {{ fruit.name }}
            </li> -->
            <li v-for="(fruit, index) in fruits" :key="'fruits' + index">
                {{ index + 1 }}. {{ fruit.name }}
            </li>
        </ul>
    </div>
</template>
<style scoped></style>