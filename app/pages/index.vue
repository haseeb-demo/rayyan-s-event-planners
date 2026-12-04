<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const business = {
  title: "Rayyan's Event Planners",
  category: "Event management company",
  categories: ["Event management company"],
  address: "M5J4+XQQ Rayyan's Event Planners, Mohran Jejan, Islamabad, Pakistan",
  complete_address: {
    borough: "Mohran Jejan",
    city: "Islamabad",
    country: "PK",
    postal_code: "",
    state: "",
    street: "M5J4+XQQ"
  },
  latitude: 33.682475,
  longitude: 73.1569877,
  phone: "+92 313 5408320",
  web_site: "",
  emails: [],
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 6 },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfE5YbN-2cuN6kjuS9hoS7ZXqpAOmp5JZeXO6s5k5xeG3mpdrkQkvlRGq7GXwSyce7zaQaE0F4sRKAyZSFftBZPstbSzpiYiv90hSx_QhzI8B-QzXx-ObQ5PS9MgfmX3624NZUf=w426-h240-k-no",
  open_hours: {
    Friday: ["9 AM–9 PM"],
    Monday: ["9 AM–9 PM"],
    Saturday: ["9 AM–9 PM"],
    Sunday: ["9 AM–9 PM"],
    Thursday: ["9 AM–9 PM"],
    Tuesday: ["9 AM–9 PM"],
    Wednesday: ["9 AM–9 PM"]
  },
  link: "https://www.google.com/maps/place/Rayyan%27s+Event+Planners/data=!4m7!3m6!1s0x38dfeb7e43a03919:0x87590b2c31d98bbc!8m2!3d33.682475!4d73.1569877!16s%2Fg%2F11h64s4vlb!19sChIJGTmgQ37r3zgRvIvZMSwLWYc?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "osama khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUm0hDPwhs_qLaLyXI_JO1QSeQZRiA3Y1zlZN4QU9okknEK9-xR=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I want to say thank you to you and the staff of ur team. You have definitely created an enormous amount of confidence for us to trust u in the future. I am truly looking forward to creating an amazing holiday party at my house with you. Thank you for everything! I will be in touch with you soon to work on our holiday event.",
      Images: null,
      When: "7 years ago",
      published_at: "2019-03-25T07:43:51.53033Z",
      language: "en"
    },
    {
      Name: "War Machine",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJMqY0hzeRu5qF_oInf-Q18TvyDFMs6rjz4g_dw6GrJnwEkmg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very Nice work, the most Professional wedding Planners..",
      Images: null,
      When: "7 years ago",
      published_at: "2019-03-25T04:16:41.671581Z",
      language: "en"
    },
    {
      Name: "Mehtisham Kiani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWtEU1-Nhw4TM7N6wlRDBJSs5ilBda0aP87kx3Evc9ShZWwyWku=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Elegant and classy stage decorators.",
      Images: null,
      When: "7 years ago",
      published_at: "2019-03-25T07:53:20.257779Z",
      language: "en"
    },
    {
      Name: "Hamza Zafar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJonbhkJQ4otJ_Hltg9om8nXCLQESUFxhFNFwON8tTdhDwHaw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent service❤️",
      Images: null,
      When: "7 years ago",
      published_at: "2019-04-06T19:17:55.760675Z",
      language: "en"
    },
    {
      Name: "heaven knows",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWYH3Q6cYuyeGQGTRawodQIXRb1bXu16rW2RjgNBmxPv8qsML8i=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "2 years ago",
      published_at: "2024-07-19T15:03:41.187026Z",
      language: ""
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: "Rayyan's Event Planners | Event management company in Islamabad",
  description: "Rayyan's Event Planners is a professional event management company in Mohran Jejan, Islamabad. Highly rated for professional wedding planning and stage decoration.",
  ogTitle: "Rayyan's Event Planners | Event management company in Islamabad",
  ogDescription: "Rayyan's Event Planners is a professional event management company in Mohran Jejan, Islamabad. Highly rated for professional wedding planning and stage decoration.",
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: "Rayyan's Event Planners | Event management company in Islamabad",
  twitterDescription: "Rayyan's Event Planners is a professional event management company in Mohran Jejan, Islamabad."
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const brandVars = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const imageFailed = ref(false)

onMounted(() => {
  try {
    if (business.timezone) {
      const formatter = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone
      })
      todayDayName.value = formatter.format(new Date())
    }
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.country
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const telHref = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const validReviews = computed(() => {
  return business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0)
})

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const formatDate = (isoStr: string) => {
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-zinc-900">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a
            :href="telHref"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Services</a>
        <a
          href="#reviews"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Hours</a>
        <a
          href="#contact"
          class="block py-2 text-zinc-700 font-medium hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Contact</a>
        <div class="pt-2">
          <a
            :href="telHref"
            class="flex items-center justify-center w-full px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-zinc-50 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                {{ business.review_rating }}.0 Rating on Google · {{ business.review_count }} Reviews
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-zinc-900 tracking-tight text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty">
                Professional {{ business.category.toLowerCase() }} based in {{ cleanAddress }}. Delivering elegant stage decoration and comprehensive wedding and event planning services with trusted dedication.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-base font-semibold text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white aspect-4/3">
                <img
                  v-if="!imageFailed"
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="426"
                  height="240"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="imageFailed = true"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-zinc-100 text-zinc-400">
                  <UIcon name="i-lucide-calendar" class="w-16 h-16 mb-2 text-zinc-300" />
                  <span class="text-sm font-medium">Event Planning & Decor</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100 [&:not(:first-child)]:border-l-0">
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-zinc-900">{{ business.review_rating }}/5</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider mt-1">Google Rating</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-zinc-900">{{ business.review_count }}</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider mt-1">Verified Reviews</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-zinc-900">Islamabad</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider mt-1">Location</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-zinc-900">Professional</div>
              <div class="text-xs font-medium text-zinc-500 uppercase tracking-wider mt-1">Wedding Planners</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">About the Company</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
                Creating elegant stages and unforgettable events in Islamabad
              </h3>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                Rayyan's Event Planners is a trusted event management company located in Mohran Jejan, Islamabad. Known for elegant and classy stage decoration and professional wedding planning, our team is dedicated to giving clients the confidence to host memorable holiday parties, weddings, and special events.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span class="text-sm font-medium">Elegant and classy stage decorators</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span class="text-sm font-medium">Highly professional wedding planning services</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span class="text-sm font-medium">Dedicated support for private and holiday events</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-100 space-y-6">
                <h4 class="font-serif text-xl font-bold text-zinc-900">Core Expertise</h4>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="bg-white p-5 rounded-xl border border-zinc-200/80 shadow-2xs">
                    <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                      <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                    </div>
                    <h5 class="font-semibold text-zinc-900 mb-1">Event Planning</h5>
                    <p class="text-xs text-zinc-500">Comprehensive management for weddings, parties, and family gatherings.</p>
                  </div>
                  <div class="bg-white p-5 rounded-xl border border-zinc-200/80 shadow-2xs">
                    <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                      <UIcon name="i-lucide-star" class="w-5 h-5" />
                    </div>
                    <h5 class="font-semibold text-zinc-900 mb-1">Stage Decor</h5>
                    <p class="text-xs text-zinc-500">Elegant and classy stage decorations tailored to your exact aesthetic.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase mb-3">Our Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Specialized Event Management Services
            </h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-calendar" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-serif font-bold text-zinc-900">Wedding Planning</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Recognized by clients as professional wedding planners who deliver confidence and meticulous organization for your special day.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-serif font-bold text-zinc-900">Stage Decoration</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Elegant and classy stage decorators creating stunning visual backdrops for receptions, holiday parties, and celebrations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase mb-3">Client Confidence</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Why Clients Trust Rayyan's
            </h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="text-(--brand) font-serif font-bold text-4xl">01</div>
              <h4 class="font-bold text-zinc-900">Professional Team</h4>
              <p class="text-sm text-zinc-600 italic">
                "Very Nice work, the most Professional wedding Planners.."
              </p>
              <div class="text-xs font-semibold text-zinc-500">— War Machine</div>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="text-(--brand) font-serif font-bold text-4xl">02</div>
              <h4 class="font-bold text-zinc-900">Classy Aesthetics</h4>
              <p class="text-sm text-zinc-600 italic">
                "Elegant and classy stage decorators."
              </p>
              <div class="text-xs font-semibold text-zinc-500">— Mehtisham Kiani</div>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 space-y-4">
              <div class="text-(--brand) font-serif font-bold text-4xl">03</div>
              <h4 class="font-bold text-zinc-900">Trusted Future Events</h4>
              <p class="text-sm text-zinc-600 italic">
                "You have definitely created an enormous amount of confidence for us to trust u in the future."
              </p>
              <div class="text-xs font-semibold text-zinc-500">— osama khan</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase mb-3">Google Reviews</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Selected reviews from our clients
            </h3>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-4 bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs space-y-6">
              <div class="text-center pb-6 border-b border-zinc-100">
                <div class="text-5xl font-serif font-bold text-zinc-900 mb-2">{{ business.review_rating }}.0</div>
                <div class="flex justify-center gap-1 text-amber-500 mb-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</div>
              </div>

              <div class="space-y-3">
                <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-xs text-zinc-600">
                  <span class="w-3 text-right">{{ stars }}</span>
                  <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-current" />
                  <div class="flex-1 h-2 bg-zinc-100 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: business.review_count ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                    ></div>
                  </div>
                  <span class="w-6 text-right text-zinc-400">{{ count }}</span>
                </div>
              </div>

              <a
                v-if="business.link"
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center w-full px-4 py-2.5 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-50 border border-zinc-200 hover:bg-zinc-100 transition-colors"
              >
                Read all reviews on Google
                <UIcon name="i-lucide-globe" class="w-4 h-4 ml-2 text-zinc-400" />
              </a>
            </div>

            <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
              <div
                v-for="(review, idx) in validReviews"
                :key="idx"
                class="bg-white p-6 rounded-2xl border border-zinc-200/80 shadow-2xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                      <div>
                        <div class="font-semibold text-sm text-zinc-900">{{ review.Name }}</div>
                        <div class="text-xs text-zinc-400">{{ formatDate(review.published_at) }}</div>
                      </div>
                    </div>
                    <div class="flex text-amber-500">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                    </div>
                  </div>

                  <p
                    class="text-sm text-zinc-600 whitespace-pre-line"
                    :class="{ 'line-clamp-3': !expandedReviews[idx] }"
                  >
                    "{{ review.Description }}"
                  </p>
                </div>

                <button
                  v-if="review.Description.length > 140"
                  type="button"
                  class="text-xs font-semibold text-(--brand) hover:underline text-left"
                  @click="toggleReview(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase mb-3">Schedule</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Opening Hours
            </h3>
          </div>

          <div class="max-w-xl mx-auto bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 sm:p-8 shadow-2xs">
            <div class="divide-y divide-zinc-200/60">
              <div
                v-for="(hoursArr, day) in business.open_hours"
                :key="day"
                class="py-3.5 flex items-center justify-between text-sm"
                :class="{ 'font-semibold text-(--brand)': todayDayName === day }"
              >
                <span class="text-zinc-700 flex items-center gap-2">
                  {{ day }}
                  <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                </span>
                <span class="text-zinc-900 font-medium">
                  {{ hoursArr.join(', ') }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase mb-3">Location & Contact</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900 tracking-tight">
              Visit our office or get in touch
            </h3>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-zinc-200 shadow-2xs">
              <h4 class="font-serif text-2xl font-bold text-zinc-900">{{ business.title }}</h4>

              <div class="space-y-4 text-zinc-600 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-medium text-zinc-900">Address</p>
                    <p>{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-medium text-zinc-900">Phone</p>
                    <a :href="telHref" class="text-(--brand) hover:underline font-semibold">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center w-full px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-lg h-[400px] bg-white">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-zinc-200 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="space-y-4 md:col-span-2">
            <span class="font-serif text-xl font-bold text-zinc-900">{{ business.title }}</span>
            <p class="text-sm text-zinc-500 max-w-sm">
              Professional event management company in Islamabad, providing elegant stage decoration and wedding planning services.
            </p>
          </div>

          <div class="space-y-3">
            <h5 class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">Navigation</h5>
            <ul class="space-y-2 text-sm text-zinc-600">
              <li><a href="#about" class="hover:text-(--brand)">About</a></li>
              <li><a href="#services" class="hover:text-(--brand)">Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand)">Reviews</a></li>
              <li><a href="#hours" class="hover:text-(--brand)">Hours</a></li>
              <li><a href="#contact" class="hover:text-(--brand)">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h5 class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">Links</h5>
            <ul class="space-y-2 text-sm text-zinc-600">
              <li>
                <a
                  v-if="business.link"
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="hover:text-(--brand) flex items-center gap-1.5"
                >
                  View on Google Maps
                  <UIcon name="i-lucide-globe" class="w-3.5 h-3.5" />
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-100 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
