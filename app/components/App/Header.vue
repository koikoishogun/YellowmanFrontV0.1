<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const route = useRoute()

const items = computed<NavigationMenuItem[]>(() => [
  {
    label: 'Shop',
    to: '/',
    active: route.path.startsWith('/docs/getting-started')
  },
  {
    label: 'Consult',
    to: '/',
    active: route.path.startsWith('/docs/components')
  },
  {
    label: 'Blog',
    to: '/',
    target: '_blank'
  },
  {
    label: 'About',
    to: '/',
    target: '_blank'
  }
])
</script>

<template>
  <UHeader style="background-color: red;">
    <template #title>
     <!-- <Logo class="h-6 w-auto" /> --> 
      YELLOWMAN
    </template>
    <UNavigationMenu :items="items" />

   

    <template #right>
      
     

      
    </template>
  </UHeader>
</template>
