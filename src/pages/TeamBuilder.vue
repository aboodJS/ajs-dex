<script setup lang="ts">
import SideBar from "@/components/SideBar.vue";
</script>

<template>
  <main>
    <SideBar></SideBar>
    <div id="sign">
      <h1>ajs-dex</h1>
      <p>Team Builder</p>
    </div>

    <section id="team-slots">
      <div>+</div>
      <div>+</div>
      <div>+</div>
      <div>+</div>
      <div>+</div>
      <div>+</div>
    </section>
  </main>
</template>

<style>
#sign {
  justify-self: center;
  text-align: center;
  height: fit-content;
}

#team-slots {
  justify-content: center;
  justify-self: center;
  align-self: flex-start;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 1fr);
  max-height: 33vh;
  max-width: 95vw;
  gap: 16px;
}

#team-slots > div {
  display: flex;
  justify-content: center;
  align-items: center;
  border-width: 2px;
  border: 1px solid #f5f5f5;
  border-radius: 10%;
  height: 200px;
  width: 170px;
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
