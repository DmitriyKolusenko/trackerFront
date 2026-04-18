<template>
  <v-container>
    <v-row>
      <v-col cols="3">
        <v-list>
          <v-list-item v-for="process in processes" :key="process.id" @click="selectProcess(process)">
            <v-list-item-title>{{ process.name }}</v-list-item-title>
          </v-list-item>
          <v-divider></v-divider>
          <v-list-item @click="showCreateProcess = true">
            <v-list-item-title>Создать процесс</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-col>
      <v-col cols="9">
        <CreateProcess v-if="showCreateProcess" @process-created="handleProcessCreated" />
        <KanbanBoard v-else-if="selectedProcess" :process="selectedProcess" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import CreateProcess from './CreateProcess.vue'
import KanbanBoard from './KanbanBoard.vue'

const processes = fetch('http://localhost:8080/api/processes', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json'
      }
    })

const selectedProcess = ref(null)
const showCreateProcess = ref(false)

const selectProcess = (process) => {
  selectedProcess.value = process
  showCreateProcess.value = false
}

const handleProcessCreated = (newProcess) => {
  processes.value.push(newProcess)
  showCreateProcess.value = false
  selectProcess(newProcess)
}
</script>