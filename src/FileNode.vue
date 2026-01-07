<script setup>
import {ref} from 'vue'
import Tree from './Tree.vue'
const props = defineProps({
  node : Object
})

const isOpen = ref(true)
const isEditing = ref(false)
const newName = ref(props.node.name)

function toggle(){
  if(props.node.type === 'folder'){
    isOpen.value = !isOpen.value
  }
}
function renameExisting(){
  props.node.name = newName.value
  isEditing.value = false
}
function addFile(){
  props.node.children.push({
    id:Date.now(),
    name:"new_file.txt",
    type:'file',
    new:true
  })
  isOpen.value = true
}
function addFolder(){
  props.node.children.push({
    id:Date.now(),
    name:"new_folder",
    type:'folder',
    children:[],
    new:true
  })
  isOpen.value = true
}
function remove(){
  alert('Deletion logic is handled at parent level')
}
function finishNewItem(){
  props.node.new = false
}
</script>

<template>
  <li>
    <div>
      <span @click="toggle">
        {{props.node.type === "folder"?'📁' : '📄'}}
      </span>
      <span v-if="!isEditing && !props.node.new">{{props.node.name}}</span>
      <input v-else-if="props.node.new" v-model="props.node.name" @keyup.enter="finishNewItem()"/>
      <input v-else v-model="newName" @keyup.enter="renameExisting">
      <button @click="isEditing = true">✏️</button>
      <button v-if="props.node.type === 'folder'" @click="addFile">📄+</button>
      <button v-if="props.node.type === 'folder'" @click="addFolder">📁+</button>
    </div>
    <Tree v-if="props.node.children && isOpen" :items="props.node.children"/>
  </li>
</template>

<style scoped>

</style>