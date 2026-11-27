<script setup lang="ts">
import SideBar from "@/components/SideBar.vue";
</script>

<template>
  <main>
    <SideBar></SideBar>
    <h1 id="sign">work in progress!</h1>
  </main>
</template>

<style>
#sign {
  align-self: center;
  justify-self: center;
}

main {
  background: linear-gradient(180deg, #1f1a1a 0%, #151212 100%);
  color: #f5f5f5;
  min-height: 100vh;
  width: 100%;
  max-width: 100%;
  display: grid;
}
</style>
