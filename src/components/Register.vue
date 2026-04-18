<template>
  <v-container>
    <v-card max-width="400" class="mx-auto">
      <v-card-title>Регистрация</v-card-title>
      <v-card-text>
        <v-form @submit.prevent="register">
          <v-text-field v-model="username" label="Имя пользователя" required></v-text-field>
          <v-text-field v-model="password" label="Пароль" type="password" required></v-text-field>
        </v-form>
      </v-card-text>
      <v-card-actions>
        <v-btn color="primary" @click="register">Зарегистрироваться</v-btn>
        <v-btn text @click="$emit('switch-to-login')">Назад к входу</v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'

const username = ref('')
const password = ref('')

const emit = defineEmits(['register-success'])

const register = async () => {
  // Логика регистрации через API
  try {
    // Данные для отправки
    const registryData = {
      userName: username.value,
      userPass: password.value
    }

    // Отправка запроса на сервер
    const response = await fetch('http://localhost:8080/api/users', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(registryData)
    })

    if (!response.ok) {
      const errorData = await response.text()
      throw new Error(errorData || 'Register failed')
    }

    // Успешный ответ
    const userData = await response.json()

    console.log('Register successful:', userData)

    // Эмит события успеха с данными пользователя
    emit('register-success', userData)

  } catch (err) {
    console.error('Login error:', err)
    error.value = err.message || 'An error occurred during register'
  } finally {
    loading.value = false
  }
}

</script>