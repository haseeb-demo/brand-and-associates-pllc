<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  defineOgImage,
  useRoute
} from '#imports'

/**
 * Technical Requirements & Meta
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

/**
 * Defensive Data Normalization
 */
const b = computed(() => {
  const data = live.value || {}
  
  const cleanStr = (val: any) => (typeof val === 'string' ? val.trim() : '')
  const safeArr = (val: any) => (Array.isArray(val) ? val : [])
  
  // Handle longitude vs longtitude misspelling in input
  const lng = data.longitude ?? data.longtitude ?? null
  const lat = data.latitude ?? null

  return {
    ...data,
    title: cleanStr(data.title) || 'Brand and Associates, PLLC',
    category: cleanStr(data.category) || 'Bankruptcy Attorney',
    categories: safeArr(data.categories),
    address: cleanStr(data.address),
    phone: cleanStr(data.phone),
    web_site: cleanStr(data.web_site) || (data.order_online?.[0]?.link ?? ''),
    description: cleanStr(data.description),
    images: safeArr(data.images),
    user_reviews: [...safeArr(data.user_reviews), ...safeArr(data.user_reviews_extended)],
    coords: (lat !== null && lng !== null) ? { lat: Number(lat), lng: Number(lng) } : null,
    about: safeArr(data.about),
    open_hours: data.open_hours || {}
  }
})

/**
 * SEO & Social
 */
const pageTitle = `${b.value.title} | Bankruptcy Attorney in Phoenix, AZ`
const pageDesc = `Brand and Associates, PLLC provides expert bankruptcy law services and debt relief solutions in Phoenix. Professional legal guidance with flexible hours.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    geo: b.value.coords ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    openingHoursSpecification: Object.entries(b.value.open_hours).map(([day, times]) => ({
      dayOfWeek: day,
      opens: (times as string[])?.[0]?.split('–')?.[0] || '07:00',
      closes: (times as string[])?.[0]?.split('–')?.[1] || '19:00'
    })),
    priceRange: '$$',
    image: b.value.thumbnail || b.value.images?.[0]?.image
  })
])

/**
 * UI State
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

/**
 * Form Handling
 */
const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Bankruptcy Law`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const recipient = b.value.emails?.[0] || 'office@azbankruptcylawcenters.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Simulate process and open mail app
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

/**
 * Formatting Helpers
 */
const formatRating = (val: any) => Number.isFinite(Number(val)) ? Number(val).toFixed(1) : '5.0'

const uniqueReviews = computed(() => {
  const seen = new Set()
  return b.value.user_reviews
    .filter(r => {
      if (!r || !r.review_id || seen.has(r.review_id)) return false
      seen.add(r.review_id)
      return !!(r.text_original || r.Description || r.text_translated)
    })
    .slice(0, 6)
})

const getMapUrl = () => {
  if (b.value.coords) {
    return `https://www.google.com/maps/search/?api=1&query=${b.value.coords.lat},${b.value.coords.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
}
</script>

<template>
  <div 
    class="min-h-screen bg-white font-sans text-slate-900 antialiased"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:underline">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4 lg:px-8" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="-m-1.5 p-1.5 text-xl font-bold tracking-tight text-slate-900">
            Brand <span class="text-(--brand-ink)">& Associates</span>
          </a>
        </div>
        
        <div class="flex lg:hidden">
          <button 
            type="button" 
            class="-m-2.5 inline-flex items-center justify-center rounded-md p-2.5 text-slate-700"
            @click="isMenuOpen = true"
            aria-expanded="false"
          >
            <span class="sr-only">Open main menu</span>
            <UIcon name="i-lucide-menu" class="size-6" />
          </button>
        </div>

        <div class="hidden lg:flex lg:gap-x-8">
          <a href="#about" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) transition-all"
          >
            Call (602) 363-0732
          </UButton>
        </div>
      </nav>

      <!-- Mobile menu -->
      <div v-if="isMenuOpen" class="lg:hidden" role="dialog" aria-modal="true">
        <div class="fixed inset-0 z-50 bg-slate-900/20 backdrop-blur-sm" @click="isMenuOpen = false"></div>
        <div class="fixed inset-y-0 right-0 z-50 w-full overflow-y-auto bg-white px-6 py-6 sm:max-w-sm sm:ring-1 sm:ring-slate-900/10">
          <div class="flex items-center justify-between">
            <span class="font-bold">Navigation</span>
            <button type="button" class="-m-2.5 rounded-md p-2.5 text-slate-700" @click="isMenuOpen = false">
              <UIcon name="i-lucide-x" class="size-6" />
            </button>
          </div>
          <div class="mt-6 flow-root">
            <div class="-my-6 divide-y divide-slate-100">
              <div class="space-y-2 py-6">
                <a href="#about" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">About</a>
                <a href="#services" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Services</a>
                <a href="#reviews" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Reviews</a>
                <a href="#contact" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold text-slate-900 hover:bg-slate-50">Contact</a>
              </div>
              <div class="py-6" v-if="b.phone">
                <a :href="`tel:${b.phone}`" class="-mx-3 block rounded-lg px-3 py-2.5 text-base font-semibold text-(--brand-ink)">
                  Call {{ b.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative isolate overflow-hidden bg-white px-6 py-24 sm:py-32 lg:px-8">
        <div class="mx-auto max-w-7xl lg:grid lg:grid-cols-2 lg:gap-x-12 lg:items-center">
          <div>
            <UBadge v-if="b.category" color="primary" variant="soft" class="mb-4 text-(--brand-ink) bg-(--brand-soft)">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl font-bold tracking-tight text-slate-900 sm:text-6xl text-balance">
              {{ b.title }}
            </h1>
            <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
              Expert bankruptcy law services in Phoenix. We help individuals and businesses navigate financial distress with dignity, professionalism, and proven legal strategies.
            </p>
            <div class="mt-10 flex items-center gap-x-6">
              <UButton 
                href="#contact" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) px-8 shadow-md"
              >
                Free Consultation
              </UButton>
              <a href="#services" class="text-sm font-semibold leading-6 text-slate-900">
                Our Services <span aria-hidden="true">→</span>
              </a>
            </div>
            
            <div v-if="b.review_rating" class="mt-10 flex items-center gap-x-4 border-t border-slate-100 pt-10">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm text-slate-600">
                <strong>{{ formatRating(b.review_rating) }} / 5.0</strong> based on client feedback
              </span>
            </div>
          </div>
          
          <div class="mt-16 lg:mt-0 relative">
            <div class="aspect-16/9 overflow-hidden rounded-2xl shadow-2xl bg-slate-100 ring-1 ring-slate-200">
              <img 
                v-if="b.images?.[0]?.image || b.thumbnail"
                :src="b.images?.[0]?.image || b.thumbnail" 
                alt="Brand and Associates Law Office"
                class="h-full w-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
              <div v-else class="flex h-full items-center justify-center bg-linear-to-br from-slate-50 to-slate-200">
                <UIcon name="i-lucide-scale" class="size-24 text-slate-300" />
              </div>
            </div>
            <!-- Trust badge -->
            <div class="absolute -bottom-6 -left-6 hidden md:block rounded-xl bg-white p-6 shadow-xl ring-1 ring-slate-100">
              <div class="flex items-center gap-x-4">
                <UIcon name="i-lucide-award" class="size-8 text-(--brand-ink)" />
                <div>
                  <p class="text-sm font-bold text-slate-900">Local Phoenix Practice</p>
                  <p class="text-xs text-slate-500">Dedicated Bankruptcy Support</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <dt class="text-sm font-medium text-slate-500">Legal Expertise</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">{{ b.category }}</dd>
            </div>
            <div class="flex flex-col items-center text-center">
              <dt class="text-sm font-medium text-slate-500">Client Rating</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">{{ formatRating(b.review_rating) }} Stars</dd>
            </div>
            <div class="flex flex-col items-center text-center">
              <dt class="text-sm font-medium text-slate-500">Availability</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">7 Days a Week</dd>
            </div>
            <div class="flex flex-col items-center text-center">
              <dt class="text-sm font-medium text-slate-500">Accessible</dt>
              <dd class="mt-1 text-lg font-bold text-slate-900">Wheelchair Entrance</dd>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="lg:flex lg:gap-x-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">About Our Practice</h2>
              <p class="mt-6 text-lg leading-8 text-slate-600">
                At {{ b.title }}, we understand that financial difficulties can happen to anyone. Our mission is to provide a fresh start for our clients through comprehensive bankruptcy services. With extensive experience in Arizona law, we guide you through Chapter 7 or Chapter 13 bankruptcy processes with care and precision.
              </p>
              <p class="mt-4 text-slate-600">
                Based in Phoenix, we are committed to making our legal services accessible. Our office is fully wheelchair accessible, and we recommend appointments to ensure you receive the personalized attention your case deserves.
              </p>
              
              <div class="mt-8 space-y-4">
                <div v-for="group in b.about" :key="group.id" class="flex flex-col gap-2">
                  <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500">{{ group.name }}</h3>
                  <div class="flex flex-wrap gap-2">
                    <span 
                      v-for="opt in group.options.filter(o => o.enabled)" 
                      :key="opt.name" 
                      class="inline-flex items-center gap-x-1.5 rounded-full bg-slate-100 px-3 py-1 text-xs font-medium text-slate-700"
                    >
                      <UIcon name="i-lucide-check-circle-2" class="size-3 text-green-600" />
                      {{ opt.name }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:mt-0 lg:w-1/2 flex flex-col gap-6">
              <div class="relative overflow-hidden rounded-2xl bg-slate-100 aspect-video lg:aspect-square ring-1 ring-slate-200">
                <img 
                  v-if="b.images?.[1]?.image"
                  :src="b.images?.[1]?.image" 
                  alt="Office entrance" 
                  class="h-full w-full object-cover"
                  loading="lazy"
                />
                <div v-else class="h-full bg-linear-to-tr from-(--brand-soft) to-white flex items-center justify-center">
                  <UIcon name="i-lucide-building" class="size-16 text-(--brand-soft)" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Legal & Bankruptcy Services</h2>
            <p class="mt-4 text-lg text-slate-600">Tailored legal solutions for debt relief and financial reconstruction.</p>
          </div>
          
          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user-check" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Chapter 7 Bankruptcy</h3>
              <p class="mt-4 text-slate-600">Often called liquidation bankruptcy, this can help you discharge unsecured debts such as credit cards and medical bills.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-calendar-clock" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Chapter 13 Bankruptcy</h3>
              <p class="mt-4 text-slate-600">A reorganization bankruptcy that allows individuals with regular income to develop a plan to repay all or part of their debts.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Debt Relief Advocacy</h3>
              <p class="mt-4 text-slate-600">We provide strong advocacy to stop creditor harassment, wage garnishment, and legal proceedings against you.</p>
            </div>
          </div>

          <div class="mt-12 text-center" v-if="b.order_online?.[0]?.link">
            <UButton 
              :to="b.order_online[0].link" 
              variant="outline" 
              size="lg" 
              target="_blank"
              rel="noopener noreferrer"
              class="border-(--brand-ink) text-(--brand-ink) hover:bg-(--brand-soft)"
            >
              Access Legal Portal
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="uniqueReviews.length > 0" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Selected Reviews</h2>
              <p class="mt-2 text-slate-600">Hear directly from the clients we've helped.</p>
            </div>
            <div class="flex items-center gap-2 bg-slate-50 p-4 rounded-xl border border-slate-100">
              <div class="text-2xl font-bold text-slate-900">{{ formatRating(b.review_rating) }}</div>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <div class="text-sm text-slate-500">({{ b.review_count }} Reviews)</div>
            </div>
          </div>

          <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in uniqueReviews" 
              :key="review.review_id"
              class="flex flex-col justify-between bg-white p-6 rounded-2xl ring-1 ring-slate-100 shadow-sm"
            >
              <div>
                <div class="flex items-center gap-x-4 mb-4">
                  <UAvatar 
                    :src="review.ProfilePicture" 
                    :alt="review.Name" 
                    class="bg-slate-200"
                  />
                  <div>
                    <p class="text-sm font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</p>
                    <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-3">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-sm leading-relaxed text-slate-600 italic">
                  "{{ review.text_original || review.Description || 'Professional service and excellent legal guidance provided by the team.' }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Contact Info -->
      <section class="py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Professional Availability</h2>
              <div class="bg-white rounded-2xl p-8 shadow-sm ring-1 ring-slate-100">
                <ul role="list" class="space-y-4">
                  <li 
                    v-for="(hours, day) in b.open_hours" 
                    :key="day"
                    class="flex justify-between py-2 border-b border-slate-50 last:border-0"
                    :class="{'font-bold text-(--brand-ink)': todayDay === day}"
                  >
                    <span class="flex items-center gap-2">
                      <UIcon v-if="todayDay === day" name="i-lucide-clock" class="size-4" />
                      {{ day }}
                    </span>
                    <span>{{ hours?.[0] || 'Closed' }}</span>
                  </li>
                </ul>
                <p class="mt-6 text-sm text-slate-500 bg-slate-50 p-4 rounded-lg">
                  <UIcon name="i-lucide-info" class="size-4 inline mr-1" />
                  <strong>Note:</strong> Appointments are recommended to ensure attorney availability.
                </p>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Frequently Asked</h2>
              <div class="space-y-4">
                <details class="group bg-white rounded-xl p-4 ring-1 ring-slate-200">
                  <summary class="flex items-center justify-between font-bold cursor-pointer list-none">
                    Do I need an appointment?
                    <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
                  </summary>
                  <p class="mt-4 text-slate-600">Yes, we recommend scheduling an appointment to guarantee time for a comprehensive review of your financial situation.</p>
                </details>
                
                <details class="group bg-white rounded-xl p-4 ring-1 ring-slate-200">
                  <summary class="flex items-center justify-between font-bold cursor-pointer list-none">
                    Where are you located in Phoenix?
                    <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
                  </summary>
                  <p class="mt-4 text-slate-600">We are located at 4720 E Cholla St, Phoenix, AZ. Our office is situated in the Casebolt And Germaine Estates neighborhood.</p>
                </details>

                <details class="group bg-white rounded-xl p-4 ring-1 ring-slate-200">
                  <summary class="flex items-center justify-between font-bold cursor-pointer list-none">
                    Is the office accessible?
                    <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
                  </summary>
                  <p class="mt-4 text-slate-600">Yes, our facility is wheelchair accessible including entrance, parking lot, and restrooms.</p>
                </details>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact Form -->
      <section id="contact" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Contact Methods & Map -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Get in Touch</h2>
              <p class="text-slate-600 mb-8">Reach out today for professional bankruptcy guidance. Your privacy and financial security are our priorities.</p>
              
              <div class="space-y-6 mb-12">
                <div class="flex items-start gap-4">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Call Us Directly</h3>
                    <a :href="`tel:${b.phone}`" class="text-(--brand-ink) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Office Location</h3>
                    <p class="text-slate-600">{{ b.address }}</p>
                    <a :href="getMapUrl()" target="_blank" class="mt-1 inline-block text-xs font-bold text-(--brand-ink) hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div class="aspect-video rounded-2xl overflow-hidden bg-slate-100 ring-1 ring-slate-200">
                <iframe
                  v-if="b.address"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}`"
                ></iframe>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-slate-50 rounded-3xl p-8 lg:p-12 ring-1 ring-slate-200 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8 text-sm">Fill out the form below and it will prepare an email to our office.</p>
              
              <form @submit.prevent="handleContact" class="space-y-4">
                <div class="sr-only">
                  <label for="website">Leave this empty</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-700 mb-1">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm focus:border-(--brand-ink) focus:ring-1 focus:ring-(--brand-ink) outline-hidden"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-700 mb-1">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm focus:border-(--brand-ink) focus:ring-1 focus:ring-(--brand-ink) outline-hidden"
                    />
                  </div>
                </div>

                <div>
                  <label for="tel" class="block text-sm font-semibold text-slate-700 mb-1">Phone Number</label>
                  <input 
                    id="tel" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm focus:border-(--brand-ink) focus:ring-1 focus:ring-(--brand-ink) outline-hidden"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm focus:border-(--brand-ink) focus:ring-1 focus:ring-(--brand-ink) outline-hidden"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    class="bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                    :loading="formStatus === 'sending'"
                  >
                    Open Email Application
                  </UButton>
                </div>

                <p v-if="formStatus === 'success'" class="mt-4 text-sm text-green-700 bg-green-50 p-3 rounded-lg flex items-center gap-2" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" />
                  Your email application should have opened. If not, contact us directly at {{ b.phone }}.
                </p>

                <p v-if="formStatus === 'error'" class="mt-4 text-sm text-red-700 bg-red-50 p-3 rounded-lg flex items-center gap-2" aria-live="polite">
                  <UIcon name="i-lucide-alert-circle" />
                  Please complete all required fields correctly.
                </p>

                <p class="text-[10px] text-slate-400 text-center">
                  This form uses mailto to securely prepare an email for your review and sending.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-12">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 border-b border-white/10 pb-12 mb-8">
          <div>
            <span class="text-xl font-bold tracking-tight">Brand <span class="text-blue-400">& Associates</span></span>
            <p class="mt-4 text-slate-400 text-sm leading-relaxed">
              Professional Bankruptcy Attorney serving Phoenix, Arizona. Dedicated to finding financial solutions through legal expertise and compassionate advocacy.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-4">Quick Navigation</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white">About Practice</a></li>
              <li><a href="#services" class="hover:text-white">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-4">Contact Info</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li class="flex gap-2">
                <UIcon name="i-lucide-map-pin" class="shrink-0 text-blue-400" />
                {{ b.address }}
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-phone" class="shrink-0 text-blue-400" />
                {{ b.phone }}
              </li>
              <li class="flex gap-2" v-if="b.order_online?.[0]?.link">
                <UIcon name="i-lucide-globe" class="shrink-0 text-blue-400" />
                <a :href="b.order_online[0].link" target="_blank" class="hover:underline">azbankruptcylawcenters.com</a>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
          <div class="flex gap-4">
            <span>Appointments Recommended</span>
            <span>Phoenix, Arizona</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 pb-[env(safe-area-inset-bottom)] px-4 py-3 shadow-2xl">
      <div class="flex gap-3">
        <UButton 
          v-if="b.phone" 
          :to="`tel:${b.phone}`" 
          size="lg" 
          block 
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark)"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </UButton>
        <UButton 
          v-if="b.address" 
          :to="getMapUrl()" 
          target="_blank" 
          size="lg" 
          variant="outline" 
          class="flex-1 border-(--brand-ink) text-(--brand-ink)"
        >
          <UIcon name="i-lucide-map" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Injection */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure no horizontal overflow at small widths */
body {
  overflow-x: hidden;
  width: 100%;
}
</style>
