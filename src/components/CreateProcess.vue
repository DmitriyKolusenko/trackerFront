<template>
  <v-card>
    <v-card-title>Создать новый процесс</v-card-title>
    <v-card-text>
      <v-text-field v-model="processName" label="Название процесса" required></v-text-field>
      <v-btn @click="addTaskStage">Добавить этап</v-btn>
      <div v-for="(stage, index) in taskStages" :key="index">
        <v-text-field v-model="stage.taskName" :label="`Этап ${index + 1}`"></v-text-field>
        <v-text-field v-model="stage.taskDescription" :label="`Описание`"></v-text-field>
      </div>
    </v-card-text>
    <v-card-actions>
      <v-btn color="primary" @click="createProcess">Создать</v-btn>
      <v-btn text @click="$emit('cancel')">Отмена</v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup>
import { ref } from 'vue'

const processName = ref('')
const taskStages = ref([])

const emit = defineEmits(['register-success'])

const addTaskStage = () => {
  taskStages.value.push({ taskName: '', taskDescription: '' })
}

const createProcess  = async () => {
  const newProcess = {
    processName: processName.value,
    stages: taskStages.value,
  }

  const response = await fetch('http://localhost:8080/api/processes', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(newProcess)
    })

    if (!response.ok) {
      const errorData = await response.text()
      throw new Error(errorData || 'Register failed')
    }

  emit('process-created', newProcess)
}
</script>