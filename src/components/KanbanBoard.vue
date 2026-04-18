<template>
  <div>
    <h2>{{ process.name }}</h2>
    <v-btn @click="$emit('create-task')">Создать задачу</v-btn>
    <v-row>
      <v-col v-for="stage in process.stages" :key="stage.id" cols="4">
        <v-card>
          <v-card-title>{{ stage.name }}</v-card-title>
          <v-card-text>
            <div v-for="task in getTasksByStage(stage.id)" :key="task.id">
              <v-card @click="openTaskDetails(task)">
                <v-card-text>{{ task.title }}</v-card-text>
              </v-card>
            </div>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps(['process'])

const getTasksByStage = (stageId) => {
  return props.process.tasks.filter(task => task.stageId === stageId)
}

const openTaskDetails = (task) => {
  $emit('open-task-details', task)
}
</script>