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

const author = {
  name: 'Benjamin Canac',
  src: 'https://github.com/benjamincanac.png',
  alt: 'Benjamin Canac',
};

const toast = useToast();

function onShare() {
  if (import.meta.client) {
    navigator.clipboard.writeText(window.location.href);
    toast.add({ title: 'Link copied!', description: window.location.href, color: 'success' });
  }
}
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
    <UDashboardNavbar :ui="{ right: 'gap-3' }" class="border-0">
      <template #leading>
        <UDashboardSidebarCollapse />
        <UTooltip :text="author.name">
          <UAvatar v-bind="author" size="sm" />
        </UTooltip>
        <UButton
          icon="i-lucide-bookmark"
          size="md"
          color="neutral"
          variant="ghost"
          class="rounded-full"
          @click="onShare"
        />

        <UButton
          icon="i-lucide-share"
          size="md"
          color="neutral"
          variant="ghost"
          class="rounded-full"
          @click="onShare"
        />
      </template>

      <template #right>
        <UButton
          icon="i-lucide-message-circle-more"
          size="md"
          color="neutral"
          variant="ghost"
          class="rounded-full"
          @click="onShare"
        />
        <UButton
          icon="i-lucide-heart"
          size="md"
          color="neutral"
          variant="ghost"
          class="rounded-full"
          @click="onShare"
        />

        <UButton icon="i-lucide-arrow-up" size="md" class="rounded-full" />
        <UButton icon="i-lucide-arrow-down" size="md" class="rounded-full" />
      </template>
    </UDashboardNavbar>
  </div>
</template>
