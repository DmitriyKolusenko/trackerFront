<template>
  <v-dialog v-model="show" max-width="600">
    <v-card>
      <v-card-title>{{ task.description }}</v-card-title>
      <v-card-subtitle>{{ currentStageName }}</v-card-subtitle>
      <v-card-text>
        <!-- Комментарии -->
        <div v-for="comment in task.comments" :key="comment.id" class="mb-2">
          <v-chip>{{ comment.author }}</v-chip>
          <span>{{ comment.text }}</span>
        </div>

        <!-- Добавление комментария -->
        <v-text-field
          v-model="newComment"
          label="Добавить комментарий"
          @keydown.enter="addComment"
        ></v-text-field>
        <v-btn color="primary" @click="addComment">Добавить</v-btn>

        <!-- Смена этапа -->
        <v-select
          v-model="selectedStage"
          :items="availableStages"
          item-title="name"
          item-value="id"
          label="Сменить этап"
          class="mt-4"
        ></v-select>
        <v-btn color="success" @click="changeStage">Сменить этап</v-btn>
      </v-card-text>
      <v-card-actions>
        <v-spacer></v-spacer>
        <v-btn color="error" @click="close">Закрыть</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, computed, defineProps, defineEmits } from 'vue'

const props = defineProps({
  task: Object,
  stages: Array,
  show: Boolean
})

const emit = defineEmits(['close', 'update-task'])

const newComment = ref('')
const selectedStage = ref(props.task.stageId)

const currentStageName = computed(() => {
  const stage = props.stages.find(s => s.id === props.task.stageId)
  return stage ? stage.name : 'Неизвестный этап'
})

const availableStages = computed(() => props.stages)

const addComment = () => {
  if (newComment.value.trim()) {
    const comment = {
      id: Date.now(),
      author: 'Текущий пользователь', // Здесь можно подставить реального пользователя
      text: newComment.value
    }
    props.task.comments.push(comment)
    newComment.value = ''
  }
}

const changeStage = () => {
  props.task.stageId = selectedStage.value
  emit('update-task', props.task)
}

const close = () => {
  emit('close')
}
</script>