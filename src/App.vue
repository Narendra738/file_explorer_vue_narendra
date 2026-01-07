<script setup>
import {ref} from 'vue'
import Tree from './Tree.vue'
const files = ref([
  {
    id: 1,
    name:'root',
    type:'folder',
    children: [
      {
        id: 2,
        name:'public',
        type:'folder',
        children: [
          { id: 3, name:'images', type:'folder', children: [] },
          {id: 4, name:'public_file.txt', type:'file' }
        ]
      },
      {id: 5, name:'src', type:'folder', children: []},
      {id: 6, name:'package.json', type:'file'},
    ]
  }
])
</script>


<template>
  <h1>File Explorer</h1>
  <Tree :items="files" />

</template>


<style>

</style>