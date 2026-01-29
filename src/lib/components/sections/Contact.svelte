<script lang="ts">
  import Section from "$lib/components/ui/Section.svelte";
  import Container from "$lib/components/ui/Container.svelte";

  // 1. IMPORTAR page state (Svelte 5)
  import { page } from "$app/state";
  import { goto } from "$app/navigation";

  // Iconos...
  import MapPinIcon from "~icons/lucide/map-pin";
  import PhoneIcon from "~icons/lucide/phone";
  import MailIcon from "~icons/lucide/mail";
  import ClockIcon from "~icons/lucide/clock";
  import InstagramIcon from "~icons/lucide/instagram";
  import FacebookIcon from "~icons/lucide/facebook";

  const serviceOptions = [
    "Hair Studio",
    "Nail Bar",
    "Lashes & Brows",
    "Skin Care",
    "Spa & Wellness",
    "Laser & Smooth",
    "Other inquiry",
  ];
  // 2. ESTADO LOCAL (Ya no usamos el Store)
  let selectedService = $state("");

  // 1. URL -> HACIA -> SELECT (Lectura inicial y navegación atrás/adelante)
  $effect(() => {
    const paramService = page.url.searchParams.get("service");
    // Solo si hay parámetro y es diferente al actual (para evitar re-render)
    if (
      paramService &&
      serviceOptions.includes(paramService) &&
      paramService !== selectedService
    ) {
      selectedService = paramService;
    }
  });

  // 2. SELECT -> HACIA -> URL (Cuando el usuario toca el dropdown)
  function updateUrl() {
    // Copiamos la URL actual
    const newUrl = new URL(page.url);

    if (selectedService) {
      // Ponemos el servicio en la URL
      newUrl.searchParams.set("service", selectedService);
    } else {
      // Si por alguna razón se vacía, limpiamos
      newUrl.searchParams.delete("service");
    }

    // Actualizamos la barra de dirección SIN recargar y SIN saltar (noScroll)
    goto(newUrl, {
      replaceState: true, // true = reemplaza historia / false = crea historia nueva (botón atrás funciona paso a paso)
      noScroll: true,
      keepFocus: true,
    });
  }
</script>

<Section id="contact" class="bg-neutral-900 text-white">
  <Container>
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-20">
      <div class="order-2 lg:order-1">
        <span
          class="text-[#C9A24D] font-bold tracking-[0.2em] uppercase text-xs mb-4 block"
        >
          Contact
        </span>
        <h2 class="font-serif text-3xl md:text-5xl mb-8 leading-tight">
          Book your moment <br />
          <span class="italic text-neutral-400">of calm</span>.
        </h2>

        <div class="space-y-6 mb-10">
          <div class="flex items-start gap-4">
            <div class="p-3 bg-neutral-800 rounded-lg text-[#C9A24D]">
              <MapPinIcon />
            </div>
            <div>
              <h3 class="font-bold text-lg">Our Location</h3>
              <p class="text-neutral-400">
                 Santa Rosa avenue 1234, Hill side<br />Mirema,Josh Towers
              </p>
            </div>
          </div>

          <div class="flex items-start gap-4">
            <div class="p-3 bg-neutral-800 rounded-lg text-[#C9A24D]">
              <PhoneIcon />
            </div>
            <div>
              <h3 class="font-bold text-lg">Phone & WhatsApp</h3>
              <p class="text-neutral-400">+54 11 1234-5678</p>
            </div>
          </div>

          <div class="flex items-start gap-4">
            <div class="p-3 bg-neutral-800 rounded-lg text-[#C9A24D]">
              <ClockIcon />
            </div>
            <div>
              <h3 class="font-bold text-lg">Business Hours</h3>
              <p class="text-neutral-400">Monday - Sáturday: 09:00 - 20:00</p>
            </div>
          </div>
        </div>

        <div class="flex gap-4">
          <a
            href="https://instagram.com/"
            target="_blank"
            aria-label="Instagram"
            class="p-3 border border-neutral-700 rounded-full hover:bg-[#C9A24D] hover:border-[#C9A24D] hover:text-white transition-all duration-300"
          >
            <InstagramIcon />
          </a>
          <a
            href="https://facebook.com/"
            target="_blank"
            aria-label="Facebook"
            class="p-3 border border-neutral-700 rounded-full hover:bg-[#C9A24D] hover:border-[#C9A24D] hover:text-white transition-all duration-300"
          >
            <FacebookIcon />
          </a>
          <a
            href="mailto:contacto@aurabeauty.com"
            aria-label="Email"
            class="p-3 border border-neutral-700 rounded-full hover:bg-[#C9A24D] hover:border-[#C9A24D] hover:text-white transition-all duration-300"
          >
            <MailIcon />
          </a>
        </div>
      </div>

      <div
        class="order-1 lg:order-2 bg-neutral-800/50 p-8 md:p-10 rounded-2xl border border-neutral-700/50 backdrop-blur-sm"
      >
        <h3 class="text-2xl font-serif mb-6">Send us a message</h3>

        <form
          action="https://formspree.io/f/xnjpjbpk"
          method="POST"
          class="space-y-6"
        >
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-2">
              <label for="name" class="text-sm font-medium text-neutral-400"
                >Full Name</label
              >
              <input
                type="text"
                id="name"
                name="nombre"
                class="w-full bg-neutral-900 border border-neutral-700 rounded-lg px-4 py-3 focus:outline-none focus:border-[#C9A24D] transition-colors placeholder-neutral-600"
                placeholder="Your name"
                required
              />
            </div>

            <div class="space-y-2">
              <label for="phone" class="text-sm font-medium text-neutral-400"
                >Phone</label
              >
              <input
                type="tel"
                id="phone"
                name="telephone"
                class="w-full bg-neutral-900 border border-neutral-700 rounded-lg px-4 py-3 focus:outline-none focus:border-[#C9A24D] transition-colors placeholder-neutral-600"
                placeholder="+54 11..."
              />
            </div>
          </div>

          <div class="space-y-2">
            <label for="email" class="text-sm font-medium text-neutral-400"
              >Email</label
            >
            <input
              type="email"
              id="email"
              name="email"
              class="w-full bg-neutral-900 border border-neutral-700 rounded-lg px-4 py-3 focus:outline-none focus:border-[#C9A24D] transition-colors placeholder-neutral-600"
              placeholder="your@email.com"
              required
            />
          </div>

          <div class="space-y-2">
            <label for="service" class="text-sm font-medium text-neutral-400"
              >Service of Interest</label
            >
            <div class="relative">
              <select
                id="service"
                name="servicio"
                bind:value={selectedService}
                onchange={updateUrl}
                class="w-full bg-neutral-900 border border-neutral-700 rounded-lg px-4 py-3 focus:outline-none focus:border-[#C9A24D] transition-colors appearance-none text-neutral-300"
              >
                <option value="" disabled>Select a service</option>
                {#each serviceOptions as option}
                  <option value={option}>{option}</option>
                {/each}
              </select>
            </div>
          </div>

          <div class="space-y-2">
            <label for="message" class="text-sm font-medium text-neutral-400"
              >Message (Optional)</label
            >
            <textarea
              id="message"
              name="mensaje"
              rows="4"
              class="w-full bg-neutral-900 border border-neutral-700 rounded-lg px-4 py-3 focus:outline-none focus:border-[#C9A24D] transition-colors resize-none placeholder-neutral-600"
              placeholder="Any preferred time?"
            ></textarea>
          </div>
          <label class="sr-only" for="text"
            >If you are human, leave this field empty:</label
          >
          <input
            id="text"
            type="text"
            name="_gotcha"
            class="absolute -left-1250"
            tabindex="-1"
            autocomplete="off"
          />
          <button
            type="submit"
            class="w-full bg-[#C9A24D] text-neutral-900 font-bold py-4 rounded-lg hover:bg-white transition-colors duration-300 shadow-lg mt-4"
          >
            SEND INQUIRY
          </button>
        </form>
      </div>
    </div>
  </Container>
</Section>
