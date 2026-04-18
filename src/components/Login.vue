<template>
  <v-container>
    <v-card max-width="400" class="mx-auto">
      <v-card-title>Вход в систему</v-card-title>
      <v-card-text>
        <v-form @submit.prevent="login">
          <v-text-field v-model="username" label="Имя пользователя" required></v-text-field>
          <v-text-field v-model="password" label="Пароль" type="password" required></v-text-field>
        </v-form>
      </v-card-text>
      <v-card-actions>
        <v-btn color="primary" @click="login">Войти</v-btn>
        <v-btn text @click="$emit('switch-to-register')">Создать пользователя</v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'

const username = ref('')
const password = ref('')
const loading = ref(false)
const error = ref('')

const emit = defineEmits(['login-success'])

const login = async () => {
  // Сброс состояния
  error.value = ''
  loading.value = true

  try {
    // Данные для отправки
    const loginData = {
      userName: username.value,
      userPass: password.value
    }

    // Отправка запроса на сервер
    const response = await fetch('http://localhost:8080/api/users/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(loginData)
    })

    if (!response.ok) {
      const errorData = await response.text()
      throw new Error(errorData || 'Login failed')
    }

    // Успешный ответ
    const userData = await response.json()

    console.log('Login successful:', userData)

    // Сохраняем токен или данные пользователя в localStorage (если есть токен)
    // localStorage.setItem('user', JSON.stringify(userData))

    // Эмит события успеха с данными пользователя
    emit('login-success', userData)

  } catch (err) {
    console.error('Login error:', err)
    error.value = err.message || 'An error occurred during login'
  } finally {
    loading.value = false
  }
}
</script>