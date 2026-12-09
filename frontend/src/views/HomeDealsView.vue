<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'
import { useAuthStore } from '../auth'
import { useTheme } from '../composables/useTheme'
import GameCard from '../components/GameCard.vue'
import GameCardSkeleton from '../components/GameCardSkeleton.vue'
import type { GameDeal, DealsResponse } from '../types/deal'
import { formatCurrencyBRL } from '../utils/format'

const router = useRouter()
const authStore = useAuthStore()
const { isDark, toggleTheme } = useTheme()

const dealsData = ref<DealsResponse | null>(null)
const loading = ref(true)
const error = ref('')

const activePill = ref<'all' | 'huge_discount' | 'under_15' | 'free_now'>('all')
const selectedStore = ref<'all' | 'epic' | 'steam'>('all')
const searchQuery = ref('')
const sortBy = ref<'discount' | 'price' | 'name'>('discount')

const pageSize = 16
const visibleCount = ref(pageSize)
const infiniteSentinel = ref<HTMLElement | null>(null)
const searchInputRef = ref<HTMLInputElement | null>(null)
const steamCarouselRef = ref<HTMLElement | null>(null)
const nowTimestamp = ref(Date.now())

let observer: IntersectionObserver | null = null
let countdownInterval: number | null = null

const storeFilters = [
  { id: 'all', label: 'Todas' },
  { id: 'epic', label: 'Epic' },
  { id: 'steam', label: 'Steam' }
] as const

const pills = [
  { id: 'all', label: '⭐ Todas as Ofertas', active: 'bg-primary-container text-on-primary-container border-primary-container', inactive: 'bg-surface-card text-on-surface-variant border-outline-variant hover:text-on-surface hover:border-outline' },
  { id: 'huge_discount', label: '🔥 >75% OFF', active: 'bg-primary-container text-on-primary-container border-primary-container', inactive: 'bg-surface-card text-on-surface-variant border-outline-variant hover:text-primary hover:border-primary' },
  { id: 'under_15', label: '🪙 Até R$ 15', active: 'bg-secondary-container text-on-secondary-container border-secondary-container', inactive: 'bg-surface-card text-on-surface-variant border-outline-variant hover:text-secondary hover:border-secondary-container' },
  { id: 'free_now', label: '🎁 100% Grátis', active: 'bg-secondary-container text-on-secondary-container border-secondary-container', inactive: 'bg-surface-card text-secondary border-secondary-container hover:bg-surface-high' }
] as const

const scrollCarousel = (dir: 'left' | 'right') => {
  steamCarouselRef.value?.scrollBy({ left: dir === 'left' ? -340 : 340, behavior: 'smooth' })
}

const fetchDeals = async () => {
  loading.value = true
  error.value = ''
  try {
    const res = await api.get<DealsResponse>('/api/deals')
    dealsData.value = res.data
  } catch (err: any) {
    error.value = err.response?.data?.error || 'Não foi possível carregar as ofertas. Verifique a conexão com o servidor.'
  } finally {
    loading.value = false
  }
}

const handleGlobalKeydown = (e: KeyboardEvent) => {
  if (e.key === '/' && document.activeElement?.tagName !== 'INPUT' && document.activeElement?.tagName !== 'TEXTAREA') {
    e.preventDefault()
    searchInputRef.value?.focus()
  }
}

const setSentinel = (el: any) => {
  if (observer && infiniteSentinel.value) {
    observer.unobserve(infiniteSentinel.value)
  }
  infiniteSentinel.value = el as HTMLElement | null
  if (observer && el) {
    observer.observe(el as HTMLElement)
  }
}

onMounted(() => {
  observer = new IntersectionObserver(([e]) => { if (e?.isIntersecting) loadMore() }, { rootMargin: '200px' })
  if (infiniteSentinel.value) observer.observe(infiniteSentinel.value)
  fetchDeals()
  countdownInterval = window.setInterval(() => { nowTimestamp.value = Date.now() }, 1000)
  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (countdownInterval) clearInterval(countdownInterval)
  if (observer) observer.disconnect()
  window.removeEventListener('keydown', handleGlobalKeydown)
})

const allDeals = computed<GameDeal[]>(() => {
  if (!dealsData.value) return []
  return [...dealsData.value.free_now, ...dealsData.value.free_upcoming, ...dealsData.value.big_deals]
})

const econometer = computed(() => {
  if (!dealsData.value) return { totalSavings: 0, freebiesCount: 0, dealsCount: 0, maxDiscount: 90 }
  let totalSavings = dealsData.value.free_now.reduce((acc, d) => acc + (d.original_price > 0 ? d.original_price : 49.9), 0)
  let maxDiscount = 0
  dealsData.value.big_deals.forEach((d) => {
    if (d.original_price > d.final_price) totalSavings += (d.original_price - d.final_price)
    if (d.discount_percent > maxDiscount) maxDiscount = d.discount_percent
  })
  return {
    totalSavings,
    freebiesCount: dealsData.value.free_now.length,
    dealsCount: dealsData.value.big_deals.length,
    maxDiscount: maxDiscount || 90
  }
})

const heroFreeGame = computed<GameDeal | null>(() => {
  if (!dealsData.value?.free_now.length) return null
  return [...dealsData.value.free_now].sort((a, b) => b.original_price - a.original_price)[0]
})

const countdownUnits = computed(() => {
  if (!heroFreeGame.value?.end_date) return []
  const diff = Math.max(0, new Date(heroFreeGame.value.end_date).getTime() - nowTimestamp.value)
  const d = Math.floor(diff / 86400000)
  const h = Math.floor((diff % 86400000) / 3600000)
  const m = Math.floor((diff % 3600000) / 60000)
  const s = Math.floor((diff % 60000) / 1000)

  return [
    { label: 'Dias', val: String(d).padStart(2, '0'), highlight: false },
    { label: 'Horas', val: String(h).padStart(2, '0'), highlight: false },
    { label: 'Min', val: String(m).padStart(2, '0'), highlight: false },
    { label: 'Seg', val: String(s).padStart(2, '0'), highlight: true }
  ]
})

const epicFreebiesCurrent = computed(() => dealsData.value?.free_now.filter((d) => d.store === 'epic') || [])
const epicFreebiesUpcoming = computed(() => dealsData.value?.free_upcoming.filter((d) => d.store === 'epic') || [])
const steamSpecials = computed(() => dealsData.value?.big_deals.filter((d) => d.store === 'steam') || [])

const filteredDeals = computed(() => {
  let list = [...allDeals.value]
  if (selectedStore.value !== 'all') list = list.filter((i) => i.store === selectedStore.value)

  if (activePill.value === 'huge_discount') list = list.filter((i) => i.discount_percent >= 75)
  else if (activePill.value === 'under_15') list = list.filter((i) => i.final_price > 0 && i.final_price <= 15)
  else if (activePill.value === 'free_now') list = list.filter((i) => i.status === 'free_now')

  if (searchQuery.value.trim()) {
    const q = searchQuery.value.toLowerCase().trim()
    list = list.filter((i) => i.title.toLowerCase().includes(q))
  }

  return list.sort((a, b) => {
    if (sortBy.value === 'discount') return b.discount_percent - a.discount_percent
    if (sortBy.value === 'price') return a.final_price - b.final_price
    if (sortBy.value === 'name') return a.title.localeCompare(b.title)
    return 0
  })
})

const visibleDeals = computed(() => filteredDeals.value.slice(0, visibleCount.value))
const hasMoreDeals = computed(() => visibleCount.value < filteredDeals.value.length)
const loadMore = () => { if (hasMoreDeals.value) visibleCount.value += pageSize }

const resetAllFilters = () => {
  searchQuery.value = ''
  selectedStore.value = 'all'
  activePill.value = 'all'
  sortBy.value = 'discount'
  visibleCount.value = pageSize
}
</script>

<template>
  <div class="min-h-screen bg-surface text-on-surface font-body flex flex-col selection:bg-primary-container selection:text-on-primary-container transition-colors duration-200">
    <header class="sticky top-0 z-50 border-b border-outline-variant bg-surface-lowest">
      <div class="mx-auto flex max-w-7xl items-center justify-between gap-3 px-4 py-3 sm:px-6 lg:px-8">
        <div class="flex items-center gap-3">
          <div class="flex size-10 shrink-0 items-center justify-center rounded border border-primary-container/40 bg-primary-container/15 text-xl" aria-hidden="true"><img src="/BadukiSales.png" alt="" class="size-7 object-contain" /></div>
          <div>
            <div class="flex items-center gap-2">
              <span class="font-headline text-base sm:text-lg font-bold tracking-tight text-on-surface">BadukiSales</span>
            </div>
            <p class="hidden md:block font-pixel text-xs uppercase tracking-wider leading-relaxed text-on-surface-variant">Garimpe jogos grátis e promoções insanas</p>
          </div>
        </div>

        <div class="relative flex-1 max-w-md hidden sm:flex items-center">
          <label for="navbar-search" class="sr-only">Busca rápida</label>
          <svg class="pointer-events-none absolute left-3 size-4 text-outline" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>
          <input id="navbar-search" ref="searchInputRef" v-model="searchQuery" type="search" placeholder="Buscar jogo rápido (pressione /)..." class="min-h-10 w-full rounded border border-outline-variant bg-surface-card py-2 pr-8 pl-9 text-xs text-on-surface placeholder:text-outline focus:border-primary focus-visible:outline-none" />
          <button v-if="searchQuery" type="button" @click="searchQuery = ''" class="absolute right-2.5 p-1 text-xs text-outline hover:text-on-surface" aria-label="Limpar">✕</button>
        </div>

        <div class="flex items-center gap-2">
          <div class="hidden lg:flex items-center rounded border border-outline-variant bg-surface-low p-1 text-xs">
            <button
              v-for="s in storeFilters"
              :key="s.id"
              type="button"
              @click="selectedStore = s.id"
              class="rounded px-2.5 py-1 font-semibold transition-colors"
              :class="selectedStore === s.id ? 'bg-primary-container text-on-primary-container' : 'text-on-surface-variant hover:text-on-surface'"
            >
              {{ s.label }}
            </button>
          </div>

          <button
            type="button"
            @click="toggleTheme"
            class="flex size-10 items-center justify-center rounded border border-outline-variant bg-surface-card text-secondary hover:border-outline hover:bg-surface-high focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary transition-colors"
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

          <template v-if="authStore.isAuthenticated">
            <button type="button" @click="router.push('/dashboard')" class="flex min-h-10 items-center gap-1.5 rounded border border-outline-variant bg-surface-high px-3.5 py-1.5 text-xs font-semibold text-on-surface transition-colors hover:border-outline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
              <span>{{ authStore.isAdmin ? 'Admin' : 'Painel' }}</span>
            </button>
            <button type="button" @click="authStore.logout()" class="min-h-10 rounded border border-error-container bg-error-container/50 text-on-error-container px-3 py-1.5 text-xs font-semibold transition-colors hover:bg-error-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error">Sair</button>
          </template>
          <template v-else>
            <button type="button" @click="router.push('/login')" class="min-h-10 rounded bg-primary-container px-3.5 py-1.5 text-xs font-bold text-on-primary-container transition-colors hover:bg-primary focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">Entrar</button>
          </template>
        </div>
      </div>

      <div class="sm:hidden px-4 pb-3">
        <div class="relative flex items-center">
          <svg class="pointer-events-none absolute left-3 size-4 text-outline" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>
          <input v-model="searchQuery" type="search" placeholder="Buscar ofertas de jogos..." class="min-h-10 w-full rounded border border-outline-variant bg-surface-card py-2 pr-8 pl-9 text-xs text-on-surface placeholder:text-outline focus:border-primary focus-visible:outline-none" />
        </div>
      </div>
    </header>

    <main class="mx-auto w-full max-w-7xl flex-1 space-y-10 p-4 sm:p-6 lg:p-8">
      <div v-if="loading && !dealsData" class="space-y-10" aria-busy="true">
        <section aria-label="Carregando resumo e destaque" class="space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-4 rounded-md border border-outline-variant bg-surface-card p-4 animate-pulse">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded bg-surface-high"></div>
              <div class="space-y-2">
                <div class="h-3 w-28 rounded bg-surface-high"></div>
                <div class="h-6 w-52 rounded bg-surface-high"></div>
              </div>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <div class="h-8 w-36 rounded bg-surface-high"></div>
              <div class="h-8 w-28 rounded bg-surface-high"></div>
            </div>
          </div>

          <div class="relative overflow-hidden rounded-md border border-outline-variant bg-surface-card animate-pulse">
            <div class="grid grid-cols-1 lg:grid-cols-12">
              <div class="aspect-video lg:col-span-7 w-full bg-surface-high flex items-center justify-center">
                <div class="size-12 rounded-full bg-surface-highest"></div>
              </div>

              <div class="lg:col-span-5 flex flex-col justify-between p-6 sm:p-8 space-y-6 w-full">
                <div class="space-y-3">
                  <div class="h-4 w-36 rounded bg-surface-high"></div>
                  <div class="h-8 w-3/4 rounded bg-surface-high"></div>
                  <div class="h-4 w-5/6 rounded bg-surface-high"></div>
                  <div class="flex items-baseline gap-3 pt-2">
                    <div class="h-9 w-28 rounded bg-surface-high"></div>
                    <div class="h-6 w-16 rounded bg-surface-high"></div>
                  </div>
                </div>

                <div class="rounded border border-outline-variant bg-surface-low p-4 space-y-2">
                  <div class="h-3 w-40 rounded bg-surface-high"></div>
                  <div class="grid grid-cols-4 gap-2 pt-1">
                    <div v-for="i in 4" :key="i" class="h-14 rounded bg-surface-high"></div>
                  </div>
                </div>

                <div class="h-12 w-full rounded bg-surface-high"></div>
              </div>
            </div>
          </div>
        </section>

        <section aria-label="Carregando radar de brindes" class="space-y-4 animate-pulse">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-outline-variant pb-3">
            <div class="space-y-1.5">
              <div class="flex items-center gap-2">
                <div class="h-6 w-36 rounded bg-surface-high"></div>
                <div class="h-5 w-28 rounded-full bg-surface-high"></div>
              </div>
              <div class="h-3 w-64 rounded bg-surface-high"></div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-stretch">
            <div class="md:col-span-7 space-y-3">
              <div class="h-4 w-44 rounded bg-surface-high"></div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <GameCardSkeleton v-for="n in 2" :key="n" />
              </div>
            </div>
            <div class="md:col-span-5 space-y-3">
              <div class="h-4 w-36 rounded bg-surface-high"></div>
              <GameCardSkeleton />
            </div>
          </div>
        </section>

        <section aria-label="Carregando feed de ofertas" class="space-y-6">
          <div class="h-4 w-40 rounded bg-surface-high animate-pulse"></div>
          <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
            <GameCardSkeleton v-for="n in 8" :key="n" />
          </div>
        </section>
      </div>

      <div v-else-if="error && !dealsData" class="space-y-3 rounded-md border border-error-container bg-error-container/30 p-8 text-center">
        <span class="text-3xl" aria-hidden="true">⚠️</span>
        <h2 class="font-headline text-base font-bold text-error">Não foi possível carregar as ofertas</h2>
        <p class="mx-auto max-w-md text-xs text-on-error-container sm:text-sm">{{ error }}</p>
        <div>
          <button type="button" @click="fetchDeals" class="min-h-11 rounded bg-error-container px-5 py-2 text-xs font-bold text-on-error-container hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error">Tentar novamente</button>
        </div>
      </div>

      <template v-else>
        <!-- Economômetro + Destaque Principal -->
        <section aria-label="Destaque principal e Economômetro" class="space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-4 rounded-md border border-secondary-container bg-surface-high p-4">
            <div class="flex items-center gap-3">
              <div class="flex size-10 items-center justify-center rounded bg-secondary-container text-on-secondary-container font-black text-lg">🪙</div>
              <div>
                <div class="flex items-center gap-2">
                  <span class="text-xs font-bold uppercase tracking-wider text-secondary">Economômetro Ativo</span>
                </div>
                <p class="font-mono text-lg sm:text-2xl font-bold text-on-surface tabular-nums">
                  {{ formatCurrencyBRL(econometer.totalSavings) }}
                  <span class="font-body text-xs font-normal text-on-surface-variant">economizados em promoções ativas</span>
                </p>
              </div>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <span class="inline-flex items-center gap-1.5 rounded border border-secondary-container/50 bg-surface-card px-3 py-1.5 text-xs font-semibold text-secondary">
                <span>🎁</span><span><strong class="font-mono tabular-nums">{{ econometer.freebiesCount }}</strong> Grátis para resgatar</span>
              </span>
              <span class="inline-flex items-center gap-1.5 rounded border border-primary-container/50 bg-surface-card px-3 py-1.5 text-xs font-semibold text-primary">
                <span>🔥</span><span>Até <strong class="font-mono tabular-nums">-{{ econometer.maxDiscount }}%</strong> OFF</span>
              </span>
            </div>
          </div>

          <div v-if="heroFreeGame" class="relative overflow-hidden rounded-md border border-outline-variant bg-surface-card transition-colors duration-200 hover:border-outline">
            <div class="grid grid-cols-1 lg:grid-cols-12">
              <div class="relative lg:col-span-7 aspect-video overflow-hidden bg-surface-lowest">
                <img :src="heroFreeGame.image_url" :alt="heroFreeGame.title" class="size-full object-cover transition-transform duration-300 hover:scale-[1.02]" />
                <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-surface-card via-surface-card/30 to-transparent lg:bg-gradient-to-r lg:from-transparent lg:to-surface-card/90"></div>
                <div class="absolute top-4 left-4 flex items-center gap-2">
                  <span class="rounded bg-secondary-container px-2.5 py-1 text-xs font-bold uppercase tracking-wider text-on-secondary-container">⚡ Grátis da Semana</span>
                  <span class="rounded border border-outline-variant bg-surface-lowest px-2.5 py-1 text-xs font-bold uppercase tracking-wider text-on-surface">{{ heroFreeGame.store === 'epic' ? 'Epic Games' : 'Steam' }}</span>
                </div>
              </div>

              <div class="lg:col-span-5 flex flex-col justify-between p-6 sm:p-8 space-y-6">
                <div class="space-y-3">
                  <div class="flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-secondary">
                    <span>Disponível por tempo limitado</span>
                  </div>
                  <h2 class="font-headline text-2xl sm:text-3xl font-bold text-on-surface tracking-tight leading-tight">{{ heroFreeGame.title }}</h2>
                  <p class="text-xs sm:text-sm text-on-surface-variant">Resgate agora para adicionar permanentemente à sua biblioteca sem pagar nada.</p>
                  <div class="flex items-baseline gap-3 pt-2">
                    <span class="font-mono text-3xl sm:text-4xl font-bold text-primary tracking-tight tabular-nums">GRÁTIS</span>
                    <span v-if="heroFreeGame.original_price > 0" class="font-mono text-sm sm:text-base text-outline line-through tabular-nums">{{ formatCurrencyBRL(heroFreeGame.original_price) }}</span>
                    <span class="rounded bg-primary-container px-2 py-0.5 font-mono text-xs font-bold text-on-primary-container tabular-nums">100% OFF</span>
                  </div>
                </div>

                <div v-if="countdownUnits.length > 0" class="rounded border border-outline-variant bg-surface-low p-4 space-y-2">
                  <div class="flex items-center justify-between text-xs font-semibold text-on-surface-variant">
                    <span class="flex items-center gap-1.5 text-secondary">
                      <span>Tempo restante para resgate:</span>
                    </span>
                    <span class="text-outline text-[11px]">Não perca!</span>
                  </div>
                  <div class="grid grid-cols-4 gap-2 text-center pt-1">
                    <div v-for="u in countdownUnits" :key="u.label" class="rounded border border-outline-variant bg-surface-card py-2">
                      <span class="block text-xl sm:text-2xl font-bold font-mono tabular-nums" :class="u.highlight ? 'text-secondary' : 'text-on-surface'">{{ u.val }}</span>
                      <span class="text-[10px] uppercase font-bold text-outline tracking-wider">{{ u.label }}</span>
                    </div>
                  </div>
                </div>

                <a :href="heroFreeGame.store_url" target="_blank" rel="noopener noreferrer" class="flex min-h-12 w-full items-center justify-center gap-2.5 rounded bg-primary-container hover:bg-primary text-on-primary-container font-bold text-sm uppercase tracking-wide transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
                  <span>Resgatar Jogo de Graça</span>
                  <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" /></svg>
                </a>
              </div>
            </div>
          </div>
        </section>

        <!-- Radar de Brindes Epic Games -->
        <section aria-label="Radar de Brindes Epic Games" class="space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-outline-variant pb-3">
            <div>
              <div class="flex items-center gap-2">
                <span class="font-headline text-xl font-bold tracking-tight text-on-surface">Radar de Brindes</span>
                <span class="rounded-full border border-secondary-container bg-surface-high text-secondary px-2.5 py-0.5 text-[11px] font-bold">Epic Games Freebies</span>
              </div>
              <p class="text-xs text-on-surface-variant">Jogos gratuitos de hoje conectados à rotação da próxima semana</p>
            </div>
            <div class="flex items-center gap-3 text-xs text-on-surface-variant font-medium">
              <span class="flex items-center gap-1.5"><span class="size-2 rounded-full bg-primary-container"></span> Resgate Ativo</span>
              <span class="flex items-center gap-1.5"><span class="size-2 rounded-full bg-secondary-container"></span> Próxima Semana</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-stretch">
            <div class="md:col-span-7 space-y-3">
              <div class="flex items-center justify-between text-xs font-bold uppercase tracking-wider text-primary">
                <span>Disponíveis para resgate agora</span>
                <span class="text-outline font-normal tabular-nums">({{ epicFreebiesCurrent.length }} jogos)</span>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <GameCard v-for="deal in epicFreebiesCurrent" :key="deal.id" :deal="deal" />
              </div>
            </div>

            <div class="hidden md:flex md:col-span-1 flex-col items-center justify-center text-outline">
              <div class="h-10 border-l border-dashed border-outline-variant"></div>
              <div class="my-2 rounded-full border border-outline-variant bg-surface-card p-2 text-on-surface-variant">
                <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" /></svg>
              </div>
              <div class="h-10 border-l border-dashed border-outline-variant"></div>
            </div>

            <div class="md:col-span-4 space-y-3">
              <div class="flex items-center justify-between text-xs font-bold uppercase tracking-wider text-secondary">
                <span>⏰ Próxima Semana (Em breve)</span>
                <span class="text-outline font-normal tabular-nums">({{ epicFreebiesUpcoming.length }})</span>
              </div>
              <div v-if="epicFreebiesUpcoming.length > 0" class="space-y-4">
                <GameCard v-for="deal in epicFreebiesUpcoming" :key="deal.id" :deal="deal" />
              </div>
              <div v-else class="rounded-md border border-outline-variant bg-surface-card p-8 text-center text-xs text-on-surface-variant">
                Os próximos jogos grátis da semana serão revelados em breve pela Epic Games.
              </div>
            </div>
          </div>
        </section>

        <!-- Carrossel Steam Specials -->
        <section aria-label="Carrossel de Ofertas Steam Specials" class="space-y-4">
          <div class="flex items-center justify-between border-b border-outline-variant pb-3">
            <div>
              <div class="flex items-center gap-2">
                <h2 class="font-headline text-xl font-bold tracking-tight text-on-surface">Ofertas em Destaque</h2>
                <span class="rounded-full border border-primary-container/50 bg-surface-high text-primary px-2.5 py-0.5 text-[11px] font-bold">Steam Specials</span>
              </div>
              <p class="text-xs text-on-surface-variant">Navegue pelas melhores promoções ativas na Steam hoje</p>
            </div>
            <div class="flex items-center gap-2">
              <button type="button" @click="scrollCarousel('left')" class="flex size-9 items-center justify-center rounded border border-outline-variant bg-surface-card text-on-surface-variant hover:border-outline hover:bg-surface-high hover:text-on-surface transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary" aria-label="Rolar esquerda">◄</button>
              <button type="button" @click="scrollCarousel('right')" class="flex size-9 items-center justify-center rounded border border-outline-variant bg-surface-card text-on-surface-variant hover:border-outline hover:bg-surface-high hover:text-on-surface transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary" aria-label="Rolar direita">►</button>
            </div>
          </div>

          <div ref="steamCarouselRef" class="no-scrollbar flex gap-4 overflow-x-auto scroll-smooth snap-x pb-2 pt-1">
            <div v-for="deal in steamSpecials" :key="deal.id" class="w-72 sm:w-80 shrink-0 snap-start">
              <GameCard :deal="deal" />
            </div>
          </div>
        </section>

        <!-- Filtros Pílula -->
        <section aria-label="Filtros pílula" class="space-y-4 rounded-md border border-outline-variant bg-surface-card p-4 sm:p-5">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div class="flex flex-wrap items-center gap-2">
              <button
                v-for="p in pills"
                :key="p.id"
                type="button"
                @click="activePill = p.id; visibleCount = pageSize"
                class="rounded-full px-4 py-2 text-xs font-bold border transition-colors duration-150 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary"
                :class="activePill === p.id ? p.active : p.inactive"
              >
                {{ p.label }}
              </button>
            </div>

            <div class="flex items-center gap-2">
              <label for="sort-select" class="text-xs text-on-surface-variant whitespace-nowrap">Ordenar por:</label>
              <select id="sort-select" v-model="sortBy" class="rounded border border-outline-variant bg-surface-low px-3 py-1.5 text-xs text-on-surface transition-colors focus:border-primary focus-visible:outline-none">
                <option value="discount">Maior Desconto (%)</option>
                <option value="price">Menor Preço (R$)</option>
                <option value="name">Ordem Alfabética (A-Z)</option>
              </select>
            </div>
          </div>
        </section>

        <!-- Feed de Ofertas -->
        <section aria-label="Feed de ofertas" class="space-y-6">
          <div class="flex items-center justify-between text-xs text-on-surface-variant">
            <span>Exibindo <strong class="font-mono text-on-surface tabular-nums">{{ visibleDeals.length }}</strong> de <strong class="font-mono text-on-surface tabular-nums">{{ filteredDeals.length }}</strong> ofertas</span>
            <button v-if="searchQuery || activePill !== 'all' || selectedStore !== 'all'" type="button" @click="resetAllFilters" class="text-primary hover:underline font-semibold">Limpar filtros ativos</button>
          </div>

          <div v-if="loading" class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4" aria-busy="true">
            <GameCardSkeleton v-for="n in 8" :key="n" />
          </div>

          <div v-else-if="error" class="space-y-3 rounded-md border border-error-container bg-error-container/30 p-8 text-center">
            <span class="text-3xl" aria-hidden="true">⚠️</span>
            <h2 class="font-headline text-base font-bold text-error">Não foi possível carregar o feed</h2>
            <p class="mx-auto max-w-md text-xs text-on-error-container sm:text-sm">{{ error }}</p>
            <div>
              <button type="button" @click="fetchDeals" class="min-h-11 rounded bg-error-container px-5 py-2 text-xs font-bold text-on-error-container hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-error">Tentar novamente</button>
            </div>
          </div>

          <div v-else-if="visibleDeals.length > 0" class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
            <GameCard v-for="deal in visibleDeals" :key="deal.id" :deal="deal" />
          </div>

          <div v-else class="space-y-3 rounded-md border border-outline-variant bg-surface-card p-12 text-center">
            <span class="text-4xl" aria-hidden="true">🎮</span>
            <h3 class="font-headline text-base font-bold text-on-surface">Nenhum jogo encontrado para estes filtros</h3>
            <p class="mx-auto max-w-md text-xs text-on-surface-variant sm:text-sm">Tente ajustar o termo de busca ou selecionar outro filtro pílula.</p>
            <div class="pt-2">
              <button type="button" @click="resetAllFilters" class="min-h-10 rounded border border-outline-variant bg-surface-high hover:border-outline px-4 py-2 text-xs font-semibold text-on-surface transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">Redefinir filtros</button>
            </div>
          </div>

          <div class="flex flex-col items-center justify-center pt-6 space-y-3">
            <div :ref="setSentinel" class="h-2 w-full"></div>
            <button v-if="hasMoreDeals" type="button" @click="loadMore" class="min-h-11 rounded border border-outline-variant bg-surface-card hover:bg-surface-high hover:border-outline text-on-surface px-6 py-2.5 text-xs font-bold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
              Carregar mais ofertas ({{ filteredDeals.length - visibleDeals.length }} restantes)
            </button>
            <span v-else-if="filteredDeals.length > 0" class="text-xs text-outline">Você visualizou todas as ofertas disponíveis hoje! 🎉</span>
          </div>
        </section>
      </template>
    </main>

    <footer class="border-t border-outline-variant bg-surface-lowest text-on-surface-variant py-8 text-center text-xs transition-colors duration-200">
      <div class="mx-auto max-w-7xl px-4 space-y-2">
        <div class="flex items-center justify-center gap-2">
          <span class="text-sm">🎮</span>
          <span class="font-headline font-bold text-on-surface">BadukiSales</span>
          <span class="text-outline">•</span>
          <span>Radar de Ofertas Gamer</span>
        </div>
        <p class="text-outline">Dados e preços sincronizados via APIs públicas oficiais da Epic Games Store e Steam. Todos os direitos reservados.</p>
      </div>
    </footer>
  </div>
</template>
