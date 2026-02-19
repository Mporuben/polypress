<script setup lang="ts">
import { sub } from 'date-fns';
import type { DropdownMenuItem } from '@nuxt/ui';
import type { Period, Range } from '~/types';

const { isNotificationsSlideoverOpen } = useDashboard();

const items = [
  [
    {
      label: 'New mail',
      icon: 'i-lucide-send',
      to: '/inbox',
    },
    {
      label: 'New customer',
      icon: 'i-lucide-user-plus',
      to: '/customers',
    },
  ],
] satisfies DropdownMenuItem[][];

const range = shallowRef<Range>({
  start: sub(new Date(), { days: 14 }),
  end: new Date(),
});
const period = ref<Period>('daily');
</script>

<template>
  <div class="flex flex-col w-full h-full">
    <div class="rounded-md p-2 w-full h-full overflow-hidden">
      <iframe
        src="/intro"
        class="rounded-md w-full h-full border-1 border-accented"
        style="border-radius: 20px; overflow: hidden"
      ></iframe>
    </div>
    <UDashboardNavbar title="Home" :ui="{ right: 'gap-3' }">
      <template #leading>
        <UDashboardSidebarCollapse />
      </template>

      <template #right>
        <UButton icon="i-lucide-arrow-up" size="md" class="rounded-full" />
        <UButton icon="i-lucide-arrow-down" size="md" class="rounded-full" />
      </template>
    </UDashboardNavbar>
  </div>
</template>
