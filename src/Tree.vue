<script setup>
import {ref} from 'vue'
import FileNode from './FileNode.vue'

defineProps({
  items: Array
})
function addItem(item) {

}
</script>

<template>
  <ul>
    <FileNode v-for="item in items" :key="item.id" :node='item'></FileNode>
  </ul>
</template>

<style scoped>

</style>