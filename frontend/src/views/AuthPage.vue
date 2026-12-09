<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../auth'
import { api } from '../api'

const router = useRouter()
const authStore = useAuthStore()

const registering = ref(false)
const errorMessage = ref('')
const loading = ref(false)

const formBody = ref({
  email: '',
  password: '',
  confirmPassword: ''
})

const resetForm = () => {
  errorMessage.value = ''
  formBody.value.email = ''
  formBody.value.password = ''
  formBody.value.confirmPassword = ''
}

const toggleMode = () => {
  registering.value = !registering.value
  resetForm()
}

const handleSubmit = async () => {
  errorMessage.value = ''

  if (!formBody.value.email || !formBody.value.password) {
    errorMessage.value = 'Preencha o e-mail e a senha para continuar.'
    return
  }

  if (registering.value) {
    if (formBody.value.password.length < 6) {
      errorMessage.value = 'A senha precisa ter pelo menos 6 caracteres.'
      return
    }
    if (formBody.value.password !== formBody.value.confirmPassword) {
      errorMessage.value = 'As senhas não coincidem. Verifique e tente novamente.'
      return
    }
  }

  loading.value = true

  try {
    const endpoint = registering.value ? '/api/register' : '/api/login'
    const payload = {
      email: formBody.value.email,
      password: formBody.value.password
    }

    const response = await api.post(endpoint, payload)
    const { token, user } = response.data

    authStore.setAuth(user, token)
    router.push('/dashboard')
  } catch (error: any) {
    errorMessage.value = error.response?.data?.error || 'Não foi possível conectar ao servidor. Tente novamente mais tarde.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="flex min-h-screen flex-col items-center justify-center bg-surface text-on-surface p-4 font-body transition-colors duration-200">
    <div class="mb-4 w-full max-w-md">
      <button
        type="button"
        @click="router.push('/')"
        class="inline-flex items-center gap-1.5 rounded py-1 text-xs text-on-surface-variant hover:text-primary transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
      >
        <span>&larr; Voltar para as ofertas de jogos</span>
      </button>
    </div>

    <div class="w-full max-w-md rounded-md border border-outline-variant bg-surface-card p-6 sm:p-8">
      <div class="mb-6 text-center">
        <div class="mb-3 inline-flex size-12 items-center justify-center rounded border border-primary-container/40 bg-primary-container/15 text-2xl" aria-hidden="true">
          🎮
        </div>
        <h1 class="font-headline text-xl font-bold text-on-surface sm:text-2xl">
          {{ registering ? 'Criar sua conta' : 'Entrar na sua conta' }}
        </h1>
        <p class="mt-1 text-xs text-on-surface-variant sm:text-sm">
          {{ registering ? 'Leva menos de um minuto e libera seu espaço no sistema.' : 'Digite suas credenciais para acessar seu painel.' }}
        </p>
      </div>

      <div
        v-if="errorMessage"
        role="alert"
        class="mb-4 rounded border border-error-container bg-error-container/40 p-3 text-xs text-on-error-container"
      >
        {{ errorMessage }}
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-4">
        <div>
          <label for="auth-email" class="mb-1.5 block text-xs font-semibold text-on-surface-variant">
            E-mail
          </label>
          <input
            id="auth-email"
            type="email"
            required
            autocomplete="email"
            placeholder="exemplo@email.com"
            v-model="formBody.email"
            class="min-h-11 w-full rounded border border-outline-variant bg-surface-low px-3.5 py-2.5 text-sm text-on-surface placeholder:text-outline transition-colors focus:border-primary focus-visible:outline-none"
          />
        </div>

        <div>
          <label for="auth-password" class="mb-1.5 block text-xs font-semibold text-on-surface-variant">
            Senha
          </label>
          <input
            id="auth-password"
            type="password"
            required
            autocomplete="current-password"
            placeholder="Mínimo de 6 dígitos"
            v-model="formBody.password"
            class="min-h-11 w-full rounded border border-outline-variant bg-surface-low px-3.5 py-2.5 text-sm text-on-surface placeholder:text-outline transition-colors focus:border-primary focus-visible:outline-none"
          />
        </div>

        <div v-if="registering">
          <label for="auth-confirm" class="mb-1.5 block text-xs font-semibold text-on-surface-variant">
            Confirmar senha
          </label>
          <input
            id="auth-confirm"
            type="password"
            required
            autocomplete="new-password"
            placeholder="Repita sua senha"
            v-model="formBody.confirmPassword"
            class="min-h-11 w-full rounded border border-outline-variant bg-surface-low px-3.5 py-2.5 text-sm text-on-surface placeholder:text-outline transition-colors focus:border-primary focus-visible:outline-none"
          />
        </div>

        <button
          type="submit"
          :disabled="loading"
          class="mt-2 min-h-11 w-full rounded bg-primary-container px-4 py-2.5 text-sm font-bold text-on-primary-container transition-colors hover:bg-primary focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary disabled:opacity-50"
        >
          {{ loading ? 'Processando...' : (registering ? 'Criar minha conta' : 'Entrar na conta') }}
        </button>
      </form>

      <div class="mt-6 border-t border-outline-variant pt-4 text-center text-xs text-on-surface-variant">
        <span>{{ registering ? 'Já tem cadastro por aqui?' : 'Ainda não tem conta?' }}</span>
        <button
          type="button"
          class="ml-1.5 rounded font-semibold text-primary underline hover:opacity-80 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
          @click="toggleMode"
        >
          {{ registering ? 'Fazer login' : 'Cadastre-se rapidinho' }}
        </button>
      </div>
    </div>
  </div>
</template>
