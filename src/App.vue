<template>
  <v-app>
    <v-main>
      <Login
        v-if="currentView === 'login'"
        @login-success="onLoginSuccess"
        @switch-to-register="switchToRegister"
      />
      <Register
        v-else-if="currentView === 'register'"
        @register-success="onRegisterSuccess"
        @switch-to-login="switchToLogin"
      />
      <ProcessList
        v-else
        :user="currentUser"
      />
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'
import Login from './components/Login.vue'
import Register from './components/Register.vue'
import ProcessList from './components/ProcessList.vue'

const currentView = ref('login')
const currentUser = ref(null)

const onLoginSuccess = () => {
  currentView.value = 'processes'
}

const switchToRegister = () => {
  currentView.value = 'register'
}

const onRegisterSuccess = () => {
  currentView.value = 'login'
}

const switchToLogin = () => {
  currentView.value = 'login'
}
</script>
