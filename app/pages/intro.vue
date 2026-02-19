<script setup lang="ts">
definePageMeta({ layout: false });

const features = [
  {
    icon: 'i-lucide-zap',
    title: 'Decentralized',
    description: 'Polypress is social media for open web',
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Own your content',
    description: 'Poly-Press does not farm content it uses bigest open library in the world',
  },
  {
    icon: 'i-lucide-layers',
    title: 'Convinient',
    description: 'Poly-Press makes web palletable for 2026',
  },
];

const faqItems = [
  {
    label: 'What is PolyPress?',
    content:
      'PolyPress is an all-in-one content and customer management platform built for modern teams. It combines a powerful dashboard, real-time analytics, and collaboration tools into a single, unified workspace.',
  },
  {
    label: 'Do I need to register?',
    content:
      'No. PolyPress offers a generous free tier with no credit card required. You can upgrade at any time as your team grows.',
  },
  {
    label: 'Can I self-host PolyPress?',
    content:
      'Yes. PolyPress is fully open-source and ships with a Docker-ready configuration. Deploy to your own infrastructure in minutes.',
  },
  {
    label: 'How does role-based access work?',
    content:
      'Every workspace member is assigned a role — Owner, Admin, or Member. Permissions cascade from the workspace level down to individual resources, giving you granular control.',
  },
];
</script>

<template>
  <div class="min-h-screen bg-background text-foreground font-sans antialiased">
    <!-- Hero -->
    <section class="relative overflow-hidden px-6 pt-24 pb-20 text-center">
      <div
        class="absolute inset-0 -z-10 bg-[radial-gradient(ellipse_80%_60%_at_50%_-10%,var(--ui-color-primary-200)_0%,transparent_70%)] dark:bg-[radial-gradient(ellipse_80%_60%_at_50%_-10%,var(--ui-color-primary-950)_0%,transparent_70%)]"
      />

      <UBadge color="primary" variant="subtle" size="md" class="mb-6 tracking-wide uppercase text-xs font-semibold">
        beta
      </UBadge>

      <h1 class="mx-auto max-w-3xl text-5xl font-extrabold tracking-tight leading-tight text-highlighted sm:text-6xl">
        Tired of social media?
        <br />
        Try
        <span class="text-primary"> PolyPress</span>
      </h1>

      <p class="mx-auto mt-6 max-w-xl text-lg text-muted leading-relaxed">
        Polypress decentralizes content and brings a joy to content
      </p>

      <div class="mt-10 flex flex-wrap justify-center gap-3">
        <UButton size="xl" color="primary" variant="solid" icon="i-lucide-rocket" trailing-icon="i-lucide-chevron-down">
          Doomscroll now
        </UButton>
        <!-- <UButton size="xl" color="neutral" variant="outline" icon="i-simple-icons-github"> View on GitHub </UButton> -->
      </div>

      <p class="mt-4 text-xs text-muted">Free and open source</p>
    </section>

    <USeparator class="max-w-4xl mx-auto" />

    <!-- Features -->
    <section class="px-6 py-20">
      <div class="mx-auto max-w-5xl">
        <div class="text-center mb-14">
          <h2 class="text-3xl font-bold tracking-tight text-highlighted">Why Poly-Press?</h2>
          <p class="mt-3 text-muted text-base max-w-lg mx-auto">
            A focused set of powerful primitives that scale from side project to enterprise without changing your
            workflow.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <UCard v-for="feature in features" :key="feature.title" :ui="{ body: 'p-5' }">
            <div class="flex items-start gap-4">
              <div class="mt-0.5 size-9 shrink-0 rounded-lg bg-primary/10 flex items-center justify-center">
                <UIcon :name="feature.icon" class="size-5 text-primary" />
              </div>
              <div>
                <p class="font-semibold text-highlighted text-sm">{{ feature.title }}</p>
                <p class="mt-1 text-sm text-muted leading-relaxed">{{ feature.description }}</p>
              </div>
            </div>
          </UCard>
        </div>
      </div>
    </section>

    <USeparator class="max-w-4xl mx-auto" />

    <!-- FAQ -->
    <section class="px-6 py-20">
      <div class="mx-auto max-w-2xl">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold tracking-tight text-highlighted">Frequently asked questions</h2>
        </div>

        <UAccordion :items="faqItems" :ui="{ item: 'border-b border-default py-1' }" />
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-default px-6 py-10 text-center">
      <p class="text-sm text-muted">&copy; {{ new Date().getFullYear() }} PolyPress</p>
    </footer>
  </div>
</template>
