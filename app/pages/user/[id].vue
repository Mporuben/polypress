<script setup lang="ts">
import { formatDistanceToNow, format } from 'date-fns'

const route = useRoute()
const toast = useToast()

const { data: user, status } = await useFetch(`/api/users/${route.params.id}`)

if (status.value === 'error' || !user.value) {
  throw createError({ statusCode: 404, statusMessage: 'User not found' })
}

useSeoMeta({
  title: () => user.value ? `${user.value.name} (@${user.value.username})` : 'Profile',
})

const isFollowing = ref(false)
const activeTab = ref('posts')

const tabs = [
  { label: 'Posts', value: 'posts', icon: 'i-lucide-file-text' },
  { label: 'Replies', value: 'replies', icon: 'i-lucide-message-circle' },
  { label: 'Media', value: 'media', icon: 'i-lucide-image' },
]

function toggleFollow() {
  isFollowing.value = !isFollowing.value
  toast.add({
    title: isFollowing.value ? `Following ${user.value?.name}` : `Unfollowed ${user.value?.name}`,
    color: isFollowing.value ? 'success' : 'neutral',
  })
}

function onShare() {
  if (import.meta.client) {
    navigator.clipboard.writeText(window.location.href)
    toast.add({ title: 'Profile link copied!', color: 'success' })
  }
}

function formatCount(n: number): string {
  if (n >= 1000) return `${(n / 1000).toFixed(1)}k`
  return String(n)
}
</script>

<template>
  <UDashboardPanel>
    <template #header>
      <UDashboardNavbar :ui="{ root: 'border-b-0' }">
        <template #leading>
          <UDashboardSidebarCollapse />
          <UButton
            icon="i-lucide-arrow-left"
            color="neutral"
            variant="ghost"
            class="rounded-full"
            @click="$router.back()"
          />
        </template>

        <template #default>
          <div v-if="user" class="flex flex-col leading-tight">
            <span class="font-semibold text-sm text-highlighted">{{ user.name }}</span>
            <span class="text-xs text-muted">{{ user.posts?.length }} posts</span>
          </div>
        </template>

        <template #right>
          <UButton
            icon="i-lucide-share-2"
            color="neutral"
            variant="ghost"
            class="rounded-full"
            @click="onShare"
          />
        </template>
      </UDashboardNavbar>
    </template>

    <div v-if="user" class="overflow-y-auto">
      <!-- Cover -->
      <div class="relative h-40 sm:h-52 bg-elevated overflow-hidden shrink-0">
        <img
          v-if="user.cover"
          :src="user.cover"
          alt="Cover"
          class="w-full h-full object-cover"
        />
        <div v-else class="w-full h-full bg-gradient-to-br from-primary/30 to-primary/5" />
      </div>

      <!-- Avatar + actions row -->
      <div class="px-5 sm:px-8">
        <div class="flex items-end justify-between -mt-12 sm:-mt-14 mb-4">
          <UAvatar
            v-bind="user.avatar"
            :alt="user.name"
            size="3xl"
            class="ring-4 ring-background"
          />

          <div class="flex items-center gap-2 pb-1">
            <UButton
              icon="i-lucide-bell"
              color="neutral"
              variant="outline"
              class="rounded-full"
            />
            <UButton
              :label="isFollowing ? 'Following' : 'Follow'"
              :color="isFollowing ? 'neutral' : 'primary'"
              :variant="isFollowing ? 'outline' : 'solid'"
              class="rounded-full font-semibold"
              @click="toggleFollow"
            />
          </div>
        </div>

        <!-- Name / username / bio -->
        <div class="space-y-2 mb-4">
          <div>
            <h1 class="text-xl font-bold text-highlighted leading-tight">{{ user.name }}</h1>
            <p class="text-sm text-muted">@{{ user.username }}</p>
          </div>

          <p v-if="user.bio" class="text-sm text-foreground leading-relaxed max-w-lg">
            {{ user.bio }}
          </p>

          <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-sm text-muted">
            <span v-if="user.location" class="flex items-center gap-1">
              <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0" />
              {{ user.location }}
            </span>
            <a
              v-if="user.website"
              :href="user.website"
              target="_blank"
              class="flex items-center gap-1 text-primary hover:underline"
            >
              <UIcon name="i-lucide-link" class="size-3.5 shrink-0" />
              {{ user.website.replace(/^https?:\/\//, '') }}
            </a>
            <span v-if="user.joined" class="flex items-center gap-1">
              <UIcon name="i-lucide-calendar" class="size-3.5 shrink-0" />
              Joined {{ format(new Date(user.joined), 'MMMM yyyy') }}
            </span>
          </div>

          <!-- Stats -->
          <div class="flex items-center gap-5 text-sm pt-1">
            <span>
              <span class="font-bold text-highlighted">{{ formatCount(user.following) }}</span>
              <span class="text-muted ml-1">Following</span>
            </span>
            <span>
              <span class="font-bold text-highlighted">{{ formatCount(user.followers) }}</span>
              <span class="text-muted ml-1">Followers</span>
            </span>
          </div>
        </div>
      </div>

      <USeparator />

      <!-- Tabs -->
      <div class="flex border-b border-default">
        <button
          v-for="tab in tabs"
          :key="tab.value"
          class="flex-1 flex items-center justify-center gap-1.5 py-3 text-sm font-medium transition-colors relative"
          :class="activeTab === tab.value
            ? 'text-highlighted'
            : 'text-muted hover:text-foreground hover:bg-elevated/50'"
          @click="activeTab = tab.value"
        >
          <UIcon :name="tab.icon" class="size-4" />
          {{ tab.label }}
          <span
            v-if="activeTab === tab.value"
            class="absolute bottom-0 left-1/2 -translate-x-1/2 h-0.5 w-10 rounded-full bg-primary"
          />
        </button>
      </div>

      <!-- Posts feed -->
      <div v-if="activeTab === 'posts'">
        <div
          v-for="post in user.posts"
          :key="post.id"
          class="px-5 sm:px-8 py-4 border-b border-default hover:bg-elevated/40 transition-colors"
        >
          <div class="flex gap-3">
            <UAvatar v-bind="user.avatar" :alt="user.name" size="md" class="shrink-0 mt-0.5" />

            <div class="flex-1 min-w-0">
              <div class="flex items-baseline gap-2 flex-wrap">
                <span class="font-semibold text-sm text-highlighted">{{ user.name }}</span>
                <span class="text-xs text-muted">@{{ user.username }}</span>
                <span class="text-xs text-muted">·</span>
                <span class="text-xs text-muted">
                  {{ formatDistanceToNow(new Date(post.date), { addSuffix: true }) }}
                </span>
              </div>

              <p class="mt-1 text-sm text-foreground leading-relaxed">{{ post.content }}</p>

              <!-- Link preview placeholder -->
              <div
                v-if="post.url"
                class="mt-3 rounded-xl border border-default bg-elevated/50 px-4 py-3 flex items-center gap-2 text-sm text-muted"
              >
                <UIcon name="i-lucide-link" class="size-4 shrink-0 text-primary" />
                <span class="truncate text-primary">{{ post.url }}</span>
              </div>

              <!-- Actions -->
              <div class="flex items-center gap-5 mt-3 -ml-1.5">
                <UButton
                  icon="i-lucide-message-circle"
                  color="neutral"
                  variant="ghost"
                  size="xs"
                  class="rounded-full text-muted hover:text-primary hover:bg-primary/10"
                />
                <UButton
                  icon="i-lucide-repeat-2"
                  :label="post.reposts > 0 ? String(post.reposts) : undefined"
                  color="neutral"
                  variant="ghost"
                  size="xs"
                  class="rounded-full text-muted hover:text-green-500 hover:bg-green-500/10"
                />
                <UButton
                  icon="i-lucide-heart"
                  :label="post.likes > 0 ? String(post.likes) : undefined"
                  color="neutral"
                  variant="ghost"
                  size="xs"
                  class="rounded-full text-muted hover:text-rose-500 hover:bg-rose-500/10"
                />
                <UButton
                  icon="i-lucide-share-2"
                  color="neutral"
                  variant="ghost"
                  size="xs"
                  class="rounded-full text-muted hover:text-primary hover:bg-primary/10"
                />
              </div>
            </div>
          </div>
        </div>

        <div v-if="!user.posts?.length" class="py-16 text-center text-muted text-sm">
          No posts yet.
        </div>
      </div>

      <!-- Replies / Media empty states -->
      <div v-else class="py-16 text-center text-muted text-sm">
        Nothing here yet.
      </div>
    </div>
  </UDashboardPanel>
</template>
