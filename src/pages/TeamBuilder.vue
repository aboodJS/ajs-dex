<script setup lang="ts">
import SideBar from "@/components/SideBar.vue";
import TeamMemberBox from "@/components/TeamMemberBox.vue";




const mons = JSON.parse(localStorage.getItem("pokedata"));

</script>

<template>
  <main>
    <SideBar></SideBar>
    <div id="top">
      <h1>ajs-dex</h1>
      <p>Team Builder</p>
      <section id="team-slots">
        <TeamMemberBox ></TeamMemberBox>
      </section>
    </div>

    <div id="pokemon-list">
      <div v-for="pokemon in mons">{{ pokemon.name }}</div>
    </div>
  </main>
</template>

<style>
#top {
  justify-self: center;
  text-align: center;
  height: fit-content;
  p {
    margin-bottom: 3rem;
  }
}

#team-slots {

  justify-self: center;
  align-self: flex-start;
  display: flex;

  max-height: 33vh;
  max-width: 95vw;
  gap: 16px;
}

main {
  background: linear-gradient(180deg, #1f1a1a 0%, #151212 100%);
  color: #f5f5f5;
  min-height: 100vh;
  grid-template-rows: repeat(2, 1fr);
  overflow-y: scroll;
  width: 100%;
  max-width: 100%;
  display: grid;
}

#pokemon-list {
  justify-self: flex-end;
    background-color: linear-gradient(180deg, #1f1a1a 0%, #151212 100%);
  width: 40vw;
  height: 50vh;
  overflow-y: scroll;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

#pokemon-list > div {
  height: 120px;
  width: 120px;
}
</style>
