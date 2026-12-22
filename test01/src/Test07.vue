<script setup>
import { ref } from 'vue';


const userID = ref("")
const userPassword = ref("")

const handleSubmit = (e)=>{
    // 傳統事件參數阻止表單送出
    // e.preventDefault();
}

const handleInput = ()=>{
    console.log(userID.value);
}

</script>

<template>
    <!-- 雙向綁定就是可以動態顯示變數內容，也可以把內容寫回變數存放 -->
  <form @submit.prevent="handleSubmit" @keyup.enter="handleSubmit">
    <div class="row">
      <label>id</label>
      <input type="text" v-model="userID" @input="handleInput">
    </div>
    <div class="row">
      <label>password</label>
      <input type="password" v-model="userPassword">
    </div>
    <div class="ctrl">
      <button>送出</button>
    </div>
  </form>
</template>


<style scoped>
.row{
  display: flex;
  input{
    flex: 1;
  }
}
.ctrl{
  display: flex;
  justify-content: flex-end;
}
</style>