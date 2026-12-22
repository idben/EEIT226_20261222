<script setup>

const handleSubmit = (e)=>{
    // 傳統事件參數阻止表單送出
    // e.preventDefault();
    
}

</script>

<template>
    <!-- 在 @事件後加事件修飾(符)詞是 vue 專屬寫法 -->
  <form @submit.prevent="handleSubmit" @keyup.enter="handleSubmit">
    <div class="row">
      <label>id</label>
      <input type="text">
    </div>
    <div class="row">
      <label>password</label>
      <input type="password">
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