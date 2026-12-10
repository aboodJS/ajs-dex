<script lang="ts" setup>
const props = defineProps(["teamMembers"]);

function changeSelectState(elem) {
  const boxes = document.querySelectorAll(".box");
  boxes.forEach((e) => {
    e.classList.remove("selected");
  });
  elem.classList.add("selected");
}
</script>

<template>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[0] !== undefined ? props.teamMembers[0].name : "+" }}
  </div>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[1] !== undefined ? props.teamMembers[1].name : "+" }}
  </div>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[2] !== undefined ? props.teamMembers[2].name : "+" }}
  </div>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[3] !== undefined ? props.teamMembers[3].name : "+" }}
  </div>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[4] !== undefined ? props.teamMembers[4].name : "+" }}
  </div>
  <div @click="(event) => changeSelectState(event.target)" class="box">
    {{ props.teamMembers[5] !== undefined ? props.teamMembers[5].name : "+" }}
  </div>
</template>

<style>
.box {
  display: flex;
  justify-content: center;
  align-items: center;
  border-width: 2px;
  border: 1px solid #f5f5f5;
  border-radius: 10%;
  height: 200px;
  width: 170px;
}

.selected {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(107, 124, 255, 0.45);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.28);
}

.box:hover {
  cursor: pointer;
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(107, 124, 255, 0.45);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.28);
}
</style>
