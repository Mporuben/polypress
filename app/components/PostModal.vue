<script setup lang="ts">
defineProps<{
  collapsed?: boolean;
}>();

const open = ref(false);
const title = ref('');
const url = ref('');

const isValidUrl = computed(() => {
  if (!url.value) return false;
  try {
    new URL(url.value);
    return true;
  } catch {
    return false;
  }
});
</script>

<template>
  <UModal v-model:open="open" title="New Post" :ui="{ content: 'max-w-2xl' }">
    <UButton
      icon="i-lucide-plus"
      :label="collapsed ? undefined : 'Post'"
      color="primary"
      variant="solid"
      class="w-full"
      :class="collapsed ? 'justify-center' : ''"
    />

    <template #body>
      <div class="space-y-4">
        <UFormField label="Title" name="title">
          <UInput v-model="title" placeholder="Enter post title" class="w-full" />
        </UFormField>

        <UFormField label="URL" name="url">
          <UInput v-model="url" placeholder="https://example.com" class="w-full" />
        </UFormField>

        <div v-if="isValidUrl" class="rounded-lg border border-default overflow-hidden">
          <div class="flex items-center gap-2 px-3 py-2 border-b border-default bg-elevated">
            <UIcon name="i-lucide-globe" class="text-muted size-3.5 shrink-0" />
            <p class="text-xs text-muted truncate">{{ url }}</p>
          </div>
          <iframe
            :src="url"
            class="w-full h-80 block"
            frameborder="0"
            sandbox="allow-scripts allow-same-origin allow-forms"
            loading="lazy"
          />
        </div>

        <div v-else-if="url" class="rounded-lg border border-default bg-elevated/50 p-4 text-center">
          <p class="text-sm text-muted">Enter a valid URL to see a preview</p>
        </div>

        <div class="flex justify-end gap-2 pt-1">
          <UButton label="Cancel" color="neutral" variant="subtle" @click="open = false" />
          <UButton label="Post" color="primary" variant="solid" :disabled="!title" />
        </div>
      </div>
    </template>
  </UModal>
</template>
