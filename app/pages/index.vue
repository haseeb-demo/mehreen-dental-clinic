<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

const title = computed(() => typeof b.value?.title === 'string' && b.value.title.trim() ? b.value.title.trim() : 'Mehreen Dental Clinic')
const category = computed(() => {
  if (Array.isArray(b.value?.categories) && typeof b.value.categories[0] === 'string' && b.value.categories[0].trim()) {
    return b.value.categories[0].trim()
  }
  if (typeof b.value?.category === 'string' && b.value.category.trim()) {
    return b.value.category.trim()
  }
  return 'Dental Clinic'
})

const city = computed(() => {
  if (b.value?.complete_address && typeof b.value.complete_address === 'object') {
    const c = (b.value.complete_address as Record<string, unknown>)?.city
    if (typeof c === 'string' && c.trim()) return c.trim()
  }
  return 'Karachi'
})

const country = computed(() => {
  if (b.value?.complete_address && typeof b.value.complete_address === 'object') {
    const co = (b.value.complete_address as Record<string, unknown>)?.country
    if (typeof co === 'string' && co.trim()) return co.trim()
  }
  return 'Pakistan'
})

const fullAddress = computed(() => {
  if (typeof b.value?.address === 'string' && b.value.address.trim()) {
    return b.value.address.trim()
  }
  const ca = b.value?.complete_address
  if (ca && typeof ca === 'object') {
    const parts = [
      (ca as Record<string, unknown>)?.street,
      (ca as Record<string, unknown>)?.borough,
      (ca as Record<string, unknown>)?.city,
      (ca as Record<string, unknown>)?.postal_code,
      (ca as Record<string, unknown>)?.country
    ].filter(p => typeof p === 'string' && p.trim())
    if (parts.length > 0) return parts.join(', ')
  }
  return 'Bin Qasim Town, Karachi, Pakistan'
})

const phone = computed(() => (typeof b.value?.phone === 'string' && b.value.phone.trim() ? b.value.phone.trim() : '+92 334 3912631'))
const rating = computed(() => (typeof b.value?.review_rating === 'number' ? b.value.review_rating : 5))
const reviewCount = computed(() => (typeof b.value?.review_count === 'number' ? b.value.review_count : 1))

const thumbnail = computed(() => {
  if (typeof b.value?.thumbnail === 'string' && b.value.thumbnail.trim()) {
    return b.value.thumbnail.trim()
  }
  return ''
})

const images = computed(() => {
  const imgs: string[] = []
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (typeof img === 'string' && img.trim()) {
        imgs.push(img.trim())
      }
    }
  }
  if (thumbnail.value && !imgs.includes(thumbnail.value)) {
    imgs.unshift(thumbnail.value)
  }
  return imgs
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') {
    return oh as Record<string, string[]>
  }
  return {
    Monday: ['10 AM–9 PM'],
    Tuesday: ['10 AM–9 PM'],
    Wednesday: ['10 AM–9 PM'],
    Thursday: ['10 AM–9 PM'],
    Friday: ['Closed'],
    Saturday: ['10 AM–9 PM'],
    Sunday: ['10 AM–9 PM']
  }
})

const reviews = computed(() => {
  const list: Array<Record<string, unknown>> = []
  if (Array.isArray(b.value?.user_reviews)) {
    for (const r of b.value.user_reviews) {
      if (r && typeof r === 'object') list.push(r)
    }
  }
  if (Array.isArray(b.value?.user_reviews_extended)) {
    for (const r of b.value.user_reviews_extended) {
      if (r && typeof r === 'object') list.push(r)
    }
  }
  return list
})

const latitude = computed(() => {
  const lat = Number(b.value?.latitude)
  return Number.isFinite(lat) ? lat : 24.857386
})

const longitude = computed(() => {
  const lon = Number(b.value?.longitude ?? b.value?.longtitude)
  return Number.isFinite(lon) ? lon : 67.210611
})

const metaTitle = computed(() => `${title.value} | ${category.value} in ${city.value}`)
const metaDescription = computed(() => {
  if (typeof b.value?.description === 'string' && b.value.description.trim()) {
    return b.value.description.trim()
  }
  return `Welcome to ${title.value}, a trusted ${category.value.toLowerCase()} located near Al-Syed Centre, Bin Qasim Town, ${city.value}. Professional dental care with convenient visiting hours.`
})

useSeoMeta({
  title: metaTitle.value,
  description: metaDescription.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDescription.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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
  defineLocalBusiness({
    name: title.value,
    image: thumbnail.value || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: typeof b.value?.complete_address?.street === 'string' ? b.value.complete_address.street : 'near Al-Syed Centre',
      addressLocality: city.value,
      addressRegion: typeof b.value?.complete_address?.state === 'string' ? b.value.complete_address.state : city.value,
      postalCode: typeof b.value?.complete_address?.postal_code === 'string' ? b.value.complete_address.postal_code : '75120',
      addressCountry: country.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Saturday', 'Sunday'],
        opens: '10:00',
        closes: '21:00'
      }
    ],
    priceRange: '$$',
    aggregateRating: reviewCount.value > 0 ? {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const tz = typeof b.value?.timezone === 'string' && b.value.timezone.trim() ? b.value.timezone.trim() : 'Asia/Karachi'
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = days[new Date().getDay()]
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipientEmail = 'info@mehreendental.example' 
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email application. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            M
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block text-zinc-900">{{ title }}</span>
            <span class="text-xs text-zinc-500 block">{{ category }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-800 hover:text-(--brand) transition-colors px-3 py-2">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) shadow-xs transition-all active:scale-95">
            Book Appointment
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 flex flex-col gap-3 border-t border-zinc-100">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl border border-zinc-200 font-semibold text-zinc-800">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center py-3 rounded-xl bg-(--brand) text-white font-medium text-center" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 md:py-24 bg-gradient-to-b from-sky-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>Professional {{ category }} in {{ city }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ title }}
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated dental care focusing on patient comfort and comprehensive oral health. Conveniently located near Al-Syed Centre, Bin Qasim Town, Karachi.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) shadow-sm transition-all active:scale-95 inline-flex items-center gap-2">
                  <span>Book Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl border border-zinc-300 text-zinc-800 font-medium text-base hover:bg-zinc-50 transition-all inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 border-t border-zinc-200/60">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-sm font-bold text-zinc-900">{{ rating }}.0</span>
                </div>
                <div class="text-sm text-zinc-500">
                  <span class="font-medium text-zinc-800">{{ reviewCount }}</span> verified Google review
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover" 
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-sky-50 text-sky-800">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-3 text-(--brand)" />
                    <span class="font-semibold text-lg text-center">{{ title }}</span>
                  </div>
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-zinc-100 hidden sm:flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-500 block">Opening Hours</span>
                    <span class="text-sm font-semibold text-zinc-800">Mon - Sun (10 AM - 9 PM)</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-zinc-400 font-semibold">Specialty</div>
              <div class="text-base font-bold text-zinc-900">{{ category }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-zinc-400 font-semibold">Location</div>
              <div class="text-base font-bold text-zinc-900">{{ city }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-zinc-400 font-semibold">Rating</div>
              <div class="text-base font-bold text-zinc-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <span>{{ rating }} / 5.0</span>
              </div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-zinc-400 font-semibold">Schedule</div>
              <div class="text-base font-bold text-zinc-900">Open 6 Days a Week</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                {{ title }} provides professional dental care services in {{ city }}. Located strategically near Al-Syed Centre in Bin Qasim Town, we ensure patients receive attentive care in a clean and welcoming environment.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Professional Consultations</h3>
                    <p class="text-sm text-zinc-500">Expert evaluation and tailored dental care recommendations.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Convenient Scheduling</h3>
                    <p class="text-sm text-zinc-500">Open from Monday through Sunday, 10 AM to 9 PM (Closed on Fridays).</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Accessible Location</h3>
                    <p class="text-sm text-zinc-500">Easily reachable in Bin Qasim Town with clear directions and contact support.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-2xl bg-zinc-100 overflow-hidden shadow-md">
                    <img v-if="images[0]" :src="images[0]" alt="Clinic view" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                    <div v-else class="w-full h-full flex items-center justify-center bg-zinc-50 text-zinc-400">
                      <UIcon name="i-lucide-image" class="size-8" />
                    </div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-4/5 rounded-2xl bg-zinc-100 overflow-hidden shadow-md">
                    <div class="w-full h-full flex flex-col items-center justify-center p-6 bg-sky-50 text-sky-900 text-center">
                      <UIcon name="i-lucide-heart-handshake" class="size-12 mb-3 text-(--brand)" />
                      <span class="font-bold text-lg">Patient First</span>
                      <span class="text-xs text-zinc-600 mt-1">Dedicated to comfortable visits and optimal oral hygiene.</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Services
            </h2>
            <p class="text-zinc-600">
              Professional dental treatments designed to maintain your oral health and brighten your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dental Checkup</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Regular examinations to monitor oral health, detect early signs of dental issues, and maintain healthy teeth and gums.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Preventive & Restorative Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Treatments focused on protecting teeth from decay and restoring damaged tooth structures for natural function.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Oral Hygiene Guidance</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Personalized advice and instructions on proper brushing, flossing, and daily habits to ensure long-term dental wellness.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="images.length >= 3" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
              Visual Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Inside Our Clinic
            </h2>
            <p class="text-zinc-600">
              A glimpse into our professional practice and facilities in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, index) in images.slice(0, 6)" :key="index" class="aspect-4/3 rounded-2xl overflow-hidden bg-zinc-100 shadow-sm border border-zinc-200">
              <img :src="img" :alt="`${title} photo ${index + 1}`" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-950 text-sky-400 text-xs font-semibold tracking-wide border border-sky-800">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Trusted dental care centered around you
              </h2>
              <p class="text-zinc-400 leading-relaxed">
                We pride ourselves on providing a comfortable, professional environment for every patient visiting our clinic in Bin Qasim Town.
              </p>
              <div class="pt-4">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) shadow-sm transition-all inline-flex items-center gap-2">
                  <span>Schedule Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">5-Star Rated Service</h3>
                <p class="text-sm text-zinc-400">
                  Praised by patients for friendly and attentive dental care experiences.
                </p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Extended Hours</h3>
                <p class="text-sm text-zinc-400">
                  Open 6 days a week from 10 AM to 9 PM to fit your busy schedule.
                </p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Convenient Location</h3>
                <p class="text-sm text-zinc-400">
                  Easily accessible near Al-Syed Centre in Bin Qasim Town, Karachi.
                </p>
              </div>

              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50 space-y-3">
                <div class="size-10 rounded-lg bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-shield" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Professional Standards</h3>
                <p class="text-sm text-zinc-400">
                  Committed to maintaining high hygiene and patient care protocols.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-zinc-600">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <div 
                v-for="(hoursList, dayName) in openHours" 
                :key="dayName"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="{ 'bg-sky-50/60 font-semibold': todayDayName === dayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-zinc-900">{{ dayName }}</span>
                  <span v-if="todayDayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-sky-100 text-(--brand)">Today</span>
                </div>
                <div class="text-zinc-600 font-medium">
                  <span v-for="(h, idx) in hoursList" :key="idx" class="block text-right">{{ h }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
              Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected reviews
            </h2>
            <p class="text-zinc-600">
              What patients are saying about their experience.
            </p>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-1 gap-8 max-w-2xl mx-auto">
            <div v-for="(rev, idx) in reviews" :key="idx" class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200 space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-zinc-200 overflow-hidden flex items-center justify-center font-bold text-zinc-600">
                    <img v-if="rev.ProfilePicture" :src="(rev.ProfilePicture as string)" :alt="(rev.Name as string) || 'Reviewer'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                    <span v-else>{{ typeof rev.Name === 'string' ? rev.Name.charAt(0) : 'U' }}</span>
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">{{ rev.Name || 'Verified Patient' }}</h3>
                    <p class="text-xs text-zinc-500">{{ rev.When || 'Recent review' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in Number(rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
              </div>
              <p class="text-zinc-600 text-sm leading-relaxed italic">
                "{{ rev.text_original || rev.text_translated || rev.Description || 'Excellent dental care and professional service.' }}"
              </p>
              <div v-if="rev.author_url" class="pt-2">
                <a :href="(rev.author_url as string)" target="_blank" rel="noopener noreferrer" class="text-xs text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>View original review</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-8">
            <p>Rated 5.0 stars based on verified patient feedback.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
                Location & Contact
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Visit our clinic
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                We are conveniently situated in Bin Qasim Town, Karachi. Drop by or contact us to schedule an appointment.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600">{{ fullAddress }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="`tel:${phone}`" class="text-sm text-(--brand) hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Hours</h3>
                    <p class="text-sm text-zinc-600">Monday – Sunday: 10 AM – 9 PM (Closed Friday)</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress)}`" target="_blank" rel="noopener noreferrer" class="px-5 py-3 rounded-xl border border-zinc-300 text-zinc-800 font-medium text-sm hover:bg-zinc-50 transition-all inline-flex items-center gap-2">
                  <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden shadow-md border border-zinc-200 bg-zinc-100">
                <iframe
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${latitude},${longitude}&z=15&output=embed`"
                  title="Clinic location map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600">
              Find answers to common questions about our dental practice.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>What are your opening hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Sunday from 10:00 AM to 9:00 PM. Please note that we are closed on Fridays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our clinic is located near Al-Syed Centre, Bin Qasim Town, Karachi, 75120, Pakistan. You can easily find directions using our map link.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily contact us by phone at {{ phone }} or use the contact form on this page to send an enquiry directly to our email application.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-lg">
                <span>What dental services do you offer?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We offer general dental consultations, preventive and restorative care, and oral hygiene guidance to ensure your teeth and gums stay healthy.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-zinc-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-semibold tracking-wide">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Contact Us
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Have questions or want to book an appointment? Reach out to us directly or send a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-400 font-semibold block">Phone Number</span>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-400 font-semibold block">Location</span>
                    <span class="text-base font-bold text-zinc-900">{{ fullAddress }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-400 font-semibold block">Working Hours</span>
                    <span class="text-base font-bold text-zinc-900">Mon - Sun (10 AM - 9 PM)</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 rounded-3xl border border-zinc-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="Please let us know how we can help you..."
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <button 
                    type="submit" 
                    class="w-full py-4 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) shadow-sm transition-all active:scale-95 flex items-center justify-center gap-2"
                    :disabled="formStatus === 'sending'"
                  >
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>

                  <p class="text-xs text-zinc-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium text-center" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at <a :href="`tel:${phone}`" class="underline font-bold">{{ phone }}</a>.
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-800 text-sm font-medium text-center" aria-live="polite">
                    {{ formErrorMessage || 'Please correct the errors above and try again.' }}
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-zinc-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg">
                M
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ title }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional {{ category.toLowerCase() }} providing dedicated patient care and oral health support in {{ city }}.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="text-zinc-400">{{ fullAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Professional {{ category }} services in {{ city }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 py-3 rounded-xl border border-zinc-300 text-zinc-800 font-semibold text-sm flex items-center justify-center gap-2 bg-white active:bg-zinc-50">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm flex items-center justify-center gap-2 active:bg-(--brand-dark)">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
