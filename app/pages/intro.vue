<template>
  <div class="min-h-screen bg-black text-white w-full h-full">
    <!-- Hero Section -->
    <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
      <!-- Background gradient -->
      <div class="absolute inset-0 bg-gradient-to-br from-purple-900/40 via-black to-pink-900/30" />

      <!-- Animated orbs -->
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-purple-500/20 rounded-full blur-3xl animate-pulse" />
      <div
        class="absolute bottom-1/4 right-1/4 w-80 h-80 bg-pink-500/20 rounded-full blur-3xl animate-pulse delay-700"
      />

      <div class="relative z-10 text-center px-6 max-w-5xl mx-auto">
        <h1
          class="text-6xl md:text-8xl font-bold mb-6 bg-gradient-to-r from-white via-purple-200 to-pink-200 bg-clip-text text-transparent"
        >
          Polypress
        </h1>
        <p class="text-xl md:text-2xl text-gray-300 mb-8 max-w-2xl mx-auto leading-relaxed">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore
          magna aliqua.
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button
            class="px-8 py-4 bg-gradient-to-r from-purple-600 to-pink-600 rounded-full font-semibold text-lg hover:from-purple-500 hover:to-pink-500 transition-all duration-300 hover:scale-105 hover:shadow-lg hover:shadow-purple-500/25"
          >
            Get Started
          </button>
          <button
            class="px-8 py-4 border border-white/20 rounded-full font-semibold text-lg hover:bg-white/10 transition-all duration-300"
          >
            Learn More
          </button>
        </div>
      </div>

      <!-- Scroll indicator -->
      <div class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce">
        <svg class="w-6 h-6 text-white/50" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
        </svg>
      </div>
    </section>

    <!-- Manifesto Section -->
    <section class="py-24 px-6 bg-gradient-to-b from-black to-gray-900">
      <div class="max-w-4xl mx-auto">
        <h2 class="text-4xl md:text-5xl font-bold mb-12 text-center">
          Our <span class="text-purple-400">Manifesto</span>
        </h2>

        <div class="space-y-8 text-lg text-gray-300 leading-relaxed">
          <p class="text-xl text-white font-medium">
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam in dui mauris. Vivamus hendrerit arcu sed
            erat molestie vehicula.
          </p>

          <p>
            Sed auctor neque eu tellus rhoncus ut eleifend nibh porttitor. Ut in nulla enim. Phasellus molestie magna
            non est bibendum non venenatis nisl tempor. Suspendisse dictum feugiat nisl ut dapibus. Mauris iaculis
            porttitor posuere. Praesent id metus massa, ut blandit odio.
          </p>

          <p>
            Proin quis tortor orci. Etiam at risus et justo dignissim congue. Donec congue lacinia dui, a porttitor
            lectus condimentum laoreet. Nunc eu ullamcorper orci. Quisque eget odio ac lectus vestibulum faucibus eget
            in metus.
          </p>

          <blockquote class="border-l-4 border-purple-500 pl-6 py-4 my-12 text-2xl font-light italic text-white">
            "Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas."
          </blockquote>

          <p>
            In pellentesque faucibus vestibulum. Nulla at nulla justo, eget luctus tortor. Nulla facilisi. Duis aliquet
            egestas purus in blandit. Curabitur vulputate, ligula lacinia scelerisque tempor, lacus lacus ornare ante.
          </p>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="py-24 px-6 bg-gray-900">
      <div class="max-w-3xl mx-auto">
        <h2 class="text-4xl md:text-5xl font-bold mb-16 text-center">
          Frequently Asked <span class="text-pink-400">Questions</span>
        </h2>

        <div class="space-y-4">
          <div v-for="(faq, index) in faqs" :key="index" class="border border-white/10 rounded-2xl overflow-hidden">
            <button
              class="w-full px-6 py-5 text-left flex items-center justify-between hover:bg-white/5 transition-colors"
              @click="toggleFaq(index)"
            >
              <span class="text-lg font-medium">{{ faq.question }}</span>
              <svg
                class="w-5 h-5 transition-transform duration-300"
                :class="{ 'rotate-180': openFaq === index }"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div
              class="overflow-hidden transition-all duration-300"
              :class="openFaq === index ? 'max-h-96' : 'max-h-0'"
            >
              <p class="px-6 pb-5 text-gray-400">
                {{ faq.answer }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer CTA -->
    <section class="py-24 px-6 bg-gradient-to-t from-purple-900/20 to-gray-900">
      <div class="max-w-3xl mx-auto text-center">
        <h2 class="text-3xl md:text-4xl font-bold mb-6">Ready to get started?</h2>
        <p class="text-gray-400 mb-8">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        <button
          class="px-10 py-4 bg-white text-black rounded-full font-semibold text-lg hover:bg-gray-200 transition-all duration-300 hover:scale-105"
        >
          Join Now
        </button>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: 'empty',
});

const openFaq = ref<number | null>(null);

const faqs = [
  {
    question: 'Lorem ipsum dolor sit amet?',
    answer:
      'Consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris.',
  },
  {
    question: 'Quis nostrud exercitation ullamco?',
    answer:
      'Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident.',
  },
  {
    question: 'Excepteur sint occaecat cupidatat?',
    answer:
      'Sunt in culpa qui officia deserunt mollit anim id est laborum. Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque.',
  },
  {
    question: 'Nemo enim ipsam voluptatem quia?',
    answer:
      'Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore.',
  },
  {
    question: 'Ut enim ad minima veniam?',
    answer:
      'Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas.',
  },
];

function toggleFaq(index: number) {
  openFaq.value = openFaq.value === index ? null : index;
}
</script>

<style scoped>
.delay-700 {
  animation-delay: 700ms;
}
</style>
