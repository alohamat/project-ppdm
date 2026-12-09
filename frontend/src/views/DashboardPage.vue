<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore, type User } from '../auth'
import { useTheme } from '../composables/useTheme'
import { api } from '../api'

const router = useRouter()
const authStore = useAuthStore()
const { isDark, toggleTheme } = useTheme()

interface Stats {
  total_users: number
  total_admins: number
  total_normal: number
}

const stats = ref<Stats | null>(null)
const usersList = ref<User[]>([])
const loadingUsers = ref(false)
const errorMessage = ref('')
const successMessage = ref('')

const actionLoadingUserId = ref<string | null>(null)
const userToDelete = ref<User | null>(null)
const isDeleteModalOpen = ref(false)

const statCards = computed(() => {
  if (!stats.value) return []
  return [
    {
      label: 'Total de contas',
      value: stats.value.total_users,
      labelClass: 'text-on-surface-variant',
      valueClass: 'text-on-surface'
    },
    {
      label: 'Administradores',
      value: stats.value.total_admins,
      labelClass: 'text-secondary',
      valueClass: 'text-secondary'
    },
    {
      label: 'Jogadores',
      value: stats.value.total_normal,
      labelClass: 'text-primary',
      valueClass: 'text-primary'
    }
  ]
})

const handleLogout = () => {
  authStore.logout()
  router.push('/')
}

const loadAdminData = async () => {
  if (!authStore.isAdmin) return
  loadingUsers.value = true
  errorMessage.value = ''
  try {
    const [statsRes, usersRes] = await Promise.all([
      api.get<Stats>('/api/admin/stats'),
      api.get<User[]>('/api/admin/users')
    ])
    stats.value = statsRes.data
    usersList.value = usersRes.data
  } catch (err: any) {
    errorMessage.value = err.response?.data?.error || 'Não foi possível carregar os dados administrativos.'
  } finally {
    loadingUsers.value = false
  }
}

const handleUpdateRole = async (targetUser: User, newRole: 'admin' | 'user') => {
  if (targetUser.role === newRole) return
  actionLoadingUserId.value = targetUser.id
  errorMessage.value = ''
  successMessage.value = ''

  try {
    await api.put<{ message: string; user: User }>(`/api/admin/users/${targetUser.id}/role`, { role: newRole })
    targetUser.role = newRole
    successMessage.value = `Cargo de ${targetUser.email} atualizado para ${newRole === 'admin' ? 'Administrador' : 'Jogador'}!`

    if (authStore.user?.id === targetUser.id) {
      authStore.user.role = newRole
      localStorage.setItem('user', JSON.stringify(authStore.user))
    }
    await loadAdminData()
  } catch (err: any) {
    errorMessage.value = err.response?.data?.error || 'Erro ao atualizar cargo do usuário.'
  } finally {
    actionLoadingUserId.value = null
  }
}

const openDeleteModal = (targetUser: User) => {
  userToDelete.value = targetUser
  isDeleteModalOpen.value = true
}

const closeDeleteModal = () => {
  userToDelete.value = null
  isDeleteModalOpen.value = false
}

const confirmDeleteUser = async () => {
  if (!userToDelete.value) return
  const target = userToDelete.value
  actionLoadingUserId.value = target.id
  errorMessage.value = ''
  successMessage.value = ''

  try {
    await api.delete(`/api/admin/users/${target.id}`)
    if (authStore.user?.id === target.id) {
      authStore.logout()
      router.push('/login')
      return
    }
    usersList.value = usersList.value.filter((u) => u.id !== target.id)
    successMessage.value = `Conta de ${target.email} deletada com sucesso.`
    closeDeleteModal()
    await loadAdminData()
  } catch (err: any) {
    errorMessage.value = err.response?.data?.error || 'Erro ao deletar usuário.'
    closeDeleteModal()
  } finally {
    actionLoadingUserId.value = null
  }
}

onMounted(async () => {
  try {
    await authStore.fetchProfile()
    if (authStore.isAdmin) {
      await loadAdminData()
    }
  } catch (err) {
    console.error(err)
  }
})
</script>

<template>
  <div class="min-h-screen bg-surface text-on-surface p-4 font-body sm:p-6 lg:p-8 transition-colors duration-200">
    <div class="mx-auto max-w-5xl space-y-6">

      <header class="flex flex-col justify-between gap-4 rounded-md border border-outline-variant bg-surface-card p-4 sm:flex-row sm:items-center sm:p-5">
        <div class="flex items-center gap-3.5">
          <div class="flex size-11 items-center justify-center rounded border border-outline-variant bg-surface-high text-lg font-bold text-primary" aria-hidden="true">
            {{ authStore.user?.email?.[0]?.toUpperCase() || 'U' }}
          </div>
          <div>
            <h1 class="font-headline text-base font-bold text-on-surface sm:text-lg">{{ authStore.user?.email }}</h1>
            <span
              class="mt-0.5 inline-block rounded px-2.5 py-0.5 text-xs font-bold uppercase tracking-wider"
              :class="authStore.isAdmin ? 'bg-secondary-container text-on-secondary-container' : 'bg-primary-container text-on-primary-container'"
            >
              {{ authStore.isAdmin ? 'Administrador' : 'Jogador' }}
            </span>
          </div>
        </div>

        <div class="flex items-center gap-2.5">
          <button
            type="button"
            @click="toggleTheme"
            class="flex size-11 items-center justify-center rounded border border-outline-variant bg-surface-high text-secondary hover:border-outline transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
            :title="isDark ? 'Mudar para tema claro' : 'Mudar para tema escuro'"
            :aria-label="isDark ? 'Ativar modo claro' : 'Ativar modo escuro'"
          >
            <svg v-if="isDark" class="size-4.5" fill="currentColor" viewBox="0 0 20 20" aria-hidden="true">
              <path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z" />
            </svg>
            <svg v-else class="size-4.5 text-secondary-container" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
          </button>

          <button
            type="button"
            @click="router.push('/')"
            class="flex min-h-11 items-center gap-1.5 rounded border border-outline-variant bg-surface-high px-4 py-2 text-xs font-semibold text-on-surface transition-colors hover:border-outline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
          >
            <span>🎮 Ofertas</span>
          </button>

          <button
            type="button"
            @click="handleLogout"
            class="min-h-11 rounded border border-error-container bg-error-container/50 text-on-error-container px-4 py-2 text-xs font-semibold transition-colors hover:bg-error-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error"
          >
            Sair
          </button>
        </div>
      </header>

      <div v-if="errorMessage" role="alert" class="rounded border border-error-container bg-error-container/40 p-4 text-xs text-on-error-container sm:text-sm">
        {{ errorMessage }}
      </div>

      <div v-if="successMessage" role="status" class="rounded border border-primary-container bg-primary-container/15 p-4 text-xs text-primary sm:text-sm">
        {{ successMessage }}
      </div>

      <section class="space-y-3 rounded-md border border-outline-variant bg-surface-card p-6">
        <h2 class="font-headline text-xl font-bold text-on-surface">Status da Sessão</h2>
        <p class="text-sm text-on-surface-variant">
          Você está conectado e autenticado pelo token JWT. Seu ID:
          <code class="ml-1 rounded border border-outline-variant bg-surface-low px-2 py-0.5 font-mono text-xs text-primary">{{ authStore.user?.id }}</code>
        </p>
        <p class="text-sm text-on-surface-variant">
          Nível de permissão atual: <strong class="text-on-surface capitalize">{{ authStore.user?.role === 'admin' ? 'Administrador' : 'Jogador' }}</strong>.
        </p>
      </section>

      <section v-if="authStore.isAdmin" class="space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="font-headline text-xl font-bold text-on-surface">Painel do Administrador</h2>
            <p class="text-xs text-on-surface-variant sm:text-sm">Acompanhe as contas e métricas do sistema.</p>
          </div>
          <button
            type="button"
            @click="loadAdminData"
            :disabled="loadingUsers"
            class="min-h-11 rounded border border-outline-variant bg-surface-high text-on-surface hover:border-outline px-4 py-2 text-xs font-semibold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
          >
            {{ loadingUsers ? 'Carregando...' : 'Atualizar métricas' }}
          </button>
        </div>

        <div v-if="stats" class="grid grid-cols-1 gap-4 sm:grid-cols-3">
          <div
            v-for="card in statCards"
            :key="card.label"
            class="rounded-md border border-outline-variant bg-surface-card p-5"
          >
            <span class="text-xs font-semibold uppercase tracking-wider" :class="card.labelClass">{{ card.label }}</span>
            <p class="mt-1 font-mono text-3xl font-bold tabular-nums" :class="card.valueClass">{{ card.value }}</p>
          </div>
        </div>

        <div class="overflow-hidden rounded-md border border-outline-variant bg-surface-card p-5 sm:p-6">
          <h3 class="mb-4 font-headline text-base font-bold text-on-surface sm:text-lg">Gerenciamento de Contas</h3>

          <div class="-mx-5 overflow-x-auto px-5 sm:mx-0 sm:px-0">
            <table class="w-full text-left text-sm">
              <thead class="border-b border-outline-variant text-xs font-semibold uppercase tracking-wider text-on-surface-variant">
                <tr>
                  <th class="px-3 py-3">E-mail</th>
                  <th class="px-3 py-3">Cargo Atual</th>
                  <th class="px-3 py-3">Alterar Cargo</th>
                  <th class="px-3 py-3">Data de cadastro</th>
                  <th class="px-3 py-3 text-right">Ações</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-outline-variant/60">
                <tr v-for="user in usersList" :key="user.id" class="transition-colors hover:bg-surface-high">
                  <td class="px-3 py-3">
                    <span class="font-medium text-on-surface">{{ user.email }}</span>
                    <span v-if="user.id === authStore.user?.id" class="ml-2 rounded bg-primary-container text-on-primary-container px-1.5 py-0.5 text-[10px] font-bold">
                      Você
                    </span>
                  </td>
                  <td class="px-3 py-3">
                    <span
                      class="inline-block rounded px-2 py-0.5 text-xs font-bold uppercase tracking-wider"
                      :class="user.role === 'admin' ? 'bg-secondary-container text-on-secondary-container' : 'bg-primary-container text-on-primary-container'"
                    >
                      {{ user.role === 'admin' ? 'Admin' : 'Jogador' }}
                    </span>
                  </td>
                  <td class="px-3 py-3">
                    <select
                      :value="user.role"
                      :disabled="actionLoadingUserId === user.id"
                      @change="handleUpdateRole(user, ($event.target as HTMLSelectElement).value as 'admin' | 'user')"
                      class="rounded border border-outline-variant bg-surface-low text-on-surface px-2.5 py-1 text-xs transition-colors focus:border-primary focus-visible:outline-none disabled:opacity-50"
                      :aria-label="`Alterar cargo de ${user.email}`"
                    >
                      <option value="user">Jogador</option>
                      <option value="admin">Administrador</option>
                    </select>
                  </td>
                  <td class="px-3 py-3 font-mono text-xs text-on-surface-variant tabular-nums">
                    {{ user.created_at ? new Date(user.created_at).toLocaleString('pt-BR') : 'Indisponível' }}
                  </td>
                  <td class="px-3 py-3 text-right">
                    <button
                      type="button"
                      @click="openDeleteModal(user)"
                      :disabled="actionLoadingUserId === user.id"
                      class="inline-flex items-center gap-1 rounded border border-error-container bg-error-container/50 text-on-error-container hover:bg-error-container px-2.5 py-1 text-xs font-semibold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error disabled:opacity-50"
                      :title="`Deletar conta de ${user.email}`"
                    >
                      <svg class="size-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                      </svg>
                      <span>Excluir</span>
                    </button>
                  </td>
                </tr>
                <tr v-if="usersList.length === 0">
                  <td colspan="5" class="py-6 text-center text-outline">Nenhuma conta encontrada.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <section v-else class="space-y-2 rounded-md border border-outline-variant bg-surface-card p-6">
        <h3 class="font-headline text-lg font-bold text-primary">Espaço do Jogador</h3>
        <p class="text-sm text-on-surface-variant">
          Sua conta está ativa e você pode navegar à vontade pelas ofertas! As ferramentas de moderação e listagem de usuários são exclusivas dos administradores.
        </p>
      </section>

    </div>

    <div
      v-if="isDeleteModalOpen && userToDelete"
      class="fixed inset-0 z-50 flex items-center justify-center bg-surface-lowest/90 p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
    >
      <div class="w-full max-w-md space-y-4 rounded-md border border-outline-variant bg-surface-card p-6">
        <div class="flex items-center gap-3">
          <div class="flex size-10 shrink-0 items-center justify-center rounded border border-error-container bg-error-container/40 text-xl text-error" aria-hidden="true">
            ⚠️
          </div>
          <div>
            <h3 id="modal-title" class="font-headline text-base font-bold text-on-surface">Confirmar exclusão de conta</h3>
            <p class="text-xs text-on-surface-variant">Esta ação é irreversível e removerá todos os dados do usuário.</p>
          </div>
        </div>

        <div class="rounded border border-outline-variant bg-surface-low p-3 text-xs text-on-surface-variant">
          <p>Você está prestes a deletar a conta de:</p>
          <p class="mt-1 font-semibold text-error">{{ userToDelete.email }}</p>
          <p v-if="userToDelete.id === authStore.user?.id" class="mt-2 text-secondary font-medium">
            Atenção: Esta é a sua própria conta! Ao confirmar, você será deslogado do sistema imediatamente.
          </p>
        </div>

        <div class="flex items-center justify-end gap-2.5 pt-2">
          <button
            type="button"
            @click="closeDeleteModal"
            class="min-h-10 rounded border border-outline-variant bg-surface-high hover:border-outline text-on-surface px-4 py-2 text-xs font-semibold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
          >
            Cancelar
          </button>
          <button
            type="button"
            @click="confirmDeleteUser"
            :disabled="actionLoadingUserId === userToDelete.id"
            class="min-h-10 rounded bg-error-container px-4 py-2 text-xs font-bold text-on-error-container transition-colors hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error disabled:opacity-50"
          >
            {{ actionLoadingUserId === userToDelete.id ? 'Deletando...' : 'Sim, deletar conta' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
