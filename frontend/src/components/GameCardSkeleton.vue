<template>
  <div
    class="relative flex flex-col justify-between overflow-hidden rounded-md border border-outline-variant bg-surface-card animate-pulse"
    aria-hidden="true"
  >
    <div class="relative aspect-video w-full bg-surface-high">
      <div class="absolute top-2.5 left-2.5 h-5 w-20 rounded bg-surface-highest"></div>
      <div class="absolute bottom-2.5 right-2.5 h-5 w-16 rounded bg-surface-highest"></div>
    </div>

    <div class="flex flex-1 flex-col justify-between p-3 sm:p-4 space-y-3">
      <div class="space-y-2">
        <div class="h-4 w-3/4 rounded bg-surface-high"></div>
        <div class="h-3 w-1/2 rounded bg-surface-high"></div>
      </div>

      <div class="pt-2.5 border-t border-outline-variant flex items-center justify-between gap-2">
        <div class="space-y-1.5">
          <div class="h-4 w-16 rounded bg-surface-high"></div>
          <div class="h-3 w-10 rounded bg-surface-high"></div>
        </div>
        <div class="h-9 w-24 rounded bg-surface-high"></div>
      </div>
    </div>
  </div>
</template>
