<script lang="ts">
  import Section from "$lib/components/ui/Section.svelte";
  import Container from "$lib/components/ui/Container.svelte";
  import StarIcon from "~icons/lucide/star";
  import QuoteIcon from "~icons/lucide/quote";

  const reviews = [
    {
      name: "Valeria M.",
      service: "Hair Studio",
      text: "I arrived with very damaged hair and the restoration treatment was magical. I've never had my hair so shiny. The girls' attention is a 10.",
      stars: 5,
    },
    {
      name: "Sofía R.",
      service: "Spa & Wellness",
      text: "The spa circuit is another world. I completely disconnected from the week's stress. The atmosphere, aromas, and music are thought out in detail.",
      stars: 5,
    },
    {
      name: "Camila G.",
      service: "Lashes & Brows",
      text: "I got eyelash lifting and eyebrow shaping. The result is super natural, just what I was looking for. I love that they use such high-quality products.",
      stars: 5,
    },
  ];
</script>

<Section id="reviews" class="bg-white">
  <Container>
    <div class="text-center mb-16">
      <span
        class="text-[#C9A24D] font-bold tracking-[0.2em] uppercase text-xs mb-3 block"
      >
        The Aura Experience
      </span>
      <h2 class="font-serif text-3xl md:text-4xl text-gray-900">
        Reviews from our clients
      </h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      {#each reviews as review}
        <div
          class="bg-stone-50 p-8 rounded-2xl relative hover:shadow-lg transition-shadow duration-300"
        >
          <div class="absolute top-6 right-6 text-[#C9A24D]/10">
            <QuoteIcon class="text-5xl" />
          </div>

          <div class="flex gap-1 text-[#C9A24D] mb-6">
            {#each Array(review.stars) as _}
              <StarIcon class="text-sm fill-current" />
            {/each}
          </div>

          <p class="text-gray-600 italic mb-6 leading-relaxed relative z-10">
            "{review.text}"
          </p>

          <div class="mt-auto border-t border-gray-200 pt-4">
            <h3 class="font-bold text-gray-900">{review.name}</h3>
            <span
              class="text-xs text-[#C9A24D] font-medium tracking-wide uppercase"
            >
              {review.service}
            </span>
          </div>
        </div>
      {/each}
    </div>
  </Container>
</Section>
