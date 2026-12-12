<script setup lang="ts">
import SideBar from "@/components/SideBar.vue";
import TeamMemberBox from "@/components/TeamMemberBox.vue";
import { onMounted, ref } from "vue";

const data = ref([]);

const members: Array = ref([]);

async function getSpecies() {
  const request = await fetch("https://pokeapi.co/api/v2/pokemon/");

  if (request.ok) {
    const json = await request.json();

    data.value = json.results;

    return 0;
  }
  return 1;
}

function addPokemon(data: object) {
  if (members.value.length < 6) {
    members.value.push(data);
  }
}

onMounted(async () => {
  await getSpecies();
});
</script>

<template>
  <main>
    <SideBar></SideBar>
    <div id="top">
      <h1>ajs-dex</h1>
      <p>Team Builder</p>
      <section id="team-slots">
        <TeamMemberBox :team-members="members"></TeamMemberBox>
      </section>
    </div>

    <div id="pokemon-list">
      <div
        :key="pokemon.name"
        @click="() => addPokemon({ name: pokemon.name, url: pokemon.url })"
        v-for="pokemon in data"
      >
        {{ pokemon.name }}
      </div>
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
  gap: 6px;
  overflow-y: scroll;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

#pokemon-list > div {
  display: grid;
  justify-content: center;
  align-content: center;
  height: 120px;
  border-radius: 8px;
  width: 120px;
  cursor: pointer;
  border: 1px solid #f5f5f5;
}
</style>
