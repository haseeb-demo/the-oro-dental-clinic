
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'The Oro-Dental Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Plot no 107. Office no 5. Mezzanine floor, The Oro-Dental Clinic, Khalid Bin Walid Rd, opposite mideast opticals, Block 2 P.E.C.H.S., Karachi, 75400, Pakistan',
  open_hours: {
    Friday: ['9 AM–12:30 PM'],
    Monday: ['9 AM–12:30 PM'],
    Saturday: ['9 AM–12:30 PM'],
    Sunday: ['Closed'],
    Thursday: ['5–7 PM'],
    Tuesday: ['5–7 PM'],
    Wednesday: ['9 AM–12:30 PM']
  },
  phone: '+92 300 2891977',
  review_count: 2,
  review_rating: 3.5,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLf_CR4AkRP7jSgL7Q6vmbb_sbdBFlxLspuJUdwt2ytHzj5_qMv2Lf9zIsG-RgWOqC1qCTPBbtw_xmK_LsH_3KKK1_uwWj9ceQjqnyoLHcebo9l4-Bi0yvjmBAI4X9yw17hjhFkL8w=w408-h544-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Block 2 P.E.C.H.S.',
    street: 'Plot no 107. Office no 5. Mezzanine floor, Khalid Bin Walid Rd, opposite mideast opticals',
    city: 'Karachi',
    postal_code: '75400',
    country: 'PK'
  },
  user_reviews: [
    { Name: 'sidrah mubeen', Rating: 4, published_at: '2021-01-17T14:48:09.368084Z' },
    { Name: 'Abdul Samad', Rating: 3, published_at: '2020-08-15T07:03:58.168201Z' }
  ]
})

const titleText = computed(() => b.value?.title || 'The Oro-Dental Clinic')
const categoryText = computed(() => b.value?.category || 'Dental clinic')
const cityText = computed(() => b.value?.complete_address?.city || 'Karachi')

useSeoMeta({
  title: `${titleText.value} | ${categoryText.value} in ${cityText.value}`,
  description: `Professional dental care services at ${titleText.value} located in ${cityText.value}. View opening hours, contact details, and patient feedback.`,
  ogTitle: `${titleText.value} | ${categoryText.value}`,
  ogDescription: `Professional dental care services at ${titleText.value} located in ${cityText.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${titleText.value} | ${categoryText.value}`,
  twitterDescription: `Professional dental care services at ${titleText.value} located in ${cityText.value}.`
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
  defineWebPage({
    name: titleText.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: titleText.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: b.value?.complete_address?.city || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || undefined
    },
    geo: (b.value?.latitude && b.value?.longtitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longtitude
    } : undefined,
    priceRange: b.value?.price_range || undefined,
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 1
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  }
})

const phoneClean = computed(() => {
  const p = b.value?.phone
  if (typeof p !== 'string') return ''
  return p.trim()
})

const addressFull = computed(() => {
  const addr = b.value?.address
  if (typeof addr === 'string' && addr.trim()) return addr.trim()
  const ca = b.value?.complete_address
  if (ca && typeof ca === 'object') {
    const parts = [ca.street, ca.borough, ca.city, ca.postal_code, ca.country].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return ''
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longtitude || b.value?.longitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = addressFull.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longtitude || b.value?.longitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`
  }
  const addr = addressFull.value
  if (addr) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  }
  return '#'
})

const reviewsList = computed(() => {
  const list = b.value?.user_reviews
  if (!Array.isArray(list)) return []
  return list.filter(r => r && typeof r === 'object' && (r.Description || r.text_original || r.text_translated || r.Rating))
})

const openHoursObj = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: { day: string; hours: string }[] = []
  for (const d of days) {
    const val = oh[d]
    let hStr = 'Closed'
    if (Array.isArray(val) && val.length > 0) {
      hStr = val.filter(Boolean).join(', ')
    } else if (typeof val === 'string' && val.trim()) {
      hStr = val.trim()
    }
    result.push({ day: d, hours: hStr })
  }
  return result
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  const recipient = (Array.isArray(b.value?.emails) && b.value.emails[0]) ? b.value.emails[0] : ''
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  const body = encodeURIComponent(bodyText)

  let mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  if (!recipient && phoneClean.value) {
    mailtoUrl = `mailto:?subject=${subject}&body=${body}`
  }

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email application should have opened. If it did not, please contact us directly at ${phoneClean.value || 'our phone number'}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client automatically. Please copy your message and contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-semibold text-lg shrink-0">
            {{ titleText.charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg tracking-tight text-neutral-900 group-hover:text-(--brand-ink) transition-colors">
              {{ titleText }}
            </span>
            <span class="text-xs text-neutral-500 font-medium">
              {{ categoryText }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <template v-if="phoneClean">
            <UButton :to="`tel:${phoneClean}`" icon="i-lucide-phone" color="neutral" variant="outline" size="sm">
              {{ phoneClean }}
            </UButton>
          </template>
          <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs" size="sm">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden flex items-center">
          <button
            type="button"
            class="p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-4 flex flex-col gap-2">
          <template v-if="phoneClean">
            <UButton :to="`tel:${phoneClean}`" icon="i-lucide-phone" color="neutral" variant="outline" block>
              Call {{ phoneClean }}
            </UButton>
          </template>
          <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium justify-center" block @click="mobileMenuOpen = false">
            Get in Touch
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs border border-neutral-200/60">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>Professional {{ categoryText }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance leading-tight">
                {{ titleText }}
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated professional care for your oral health and well-being. Located conveniently in {{ cityText }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 shadow-sm">
                  Schedule Consultation
                </UButton>
                <template v-if="phoneClean">
                  <UButton :to="`tel:${phoneClean}`" size="lg" color="neutral" variant="outline" icon="i-lucide-phone" class="bg-white">
                    {{ phoneClean }}
                  </UButton>
                </template>
              </div>

              <!-- Highlights Badges Bar -->
              <div class="pt-6 border-t border-neutral-200/60 flex flex-wrap items-center gap-6 text-sm text-neutral-600">
                <div v-if="b?.review_rating" class="flex items-center gap-2">
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-neutral-900">{{ b.review_rating }}</span>
                  <span class="text-neutral-500">({{ b.review_count || 0 }} reviews)</span>
                </div>
                <div v-if="cityText" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-neutral-400" />
                  <span>{{ cityText }}</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-neutral-400" />
                  <span>Verified Clinic</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-neutral-200 border border-white/40">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="titleText"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-neutral-100 text-neutral-400 p-6 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-neutral-300" />
                    <span class="text-sm font-medium text-neutral-500">{{ titleText }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar Section -->
      <section class="border-y border-neutral-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1 p-4 rounded-xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">{{ b?.review_rating || 'N/A' }}</div>
              <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Patient Rating</div>
            </div>
            <div class="space-y-1 p-4 rounded-xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">{{ b?.review_count || 0 }}</div>
              <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Total Reviews</div>
            </div>
            <div class="space-y-1 p-4 rounded-xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900 truncate px-2">{{ cityText || 'Local' }}</div>
              <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Location</div>
            </div>
            <div class="space-y-1 p-4 rounded-xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">Active</div>
              <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider">Practice Status</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base">
                {{ b?.description || `${titleText} is a professional dental practice dedicated to providing reliable dental care services in ${cityText}. Our office is equipped to handle patient needs with professional attention and care.` }}
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Professional Dental Services</h3>
                    <p class="text-sm text-neutral-500">Focused care tailored to your oral health requirements.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Convenient Location</h3>
                    <p class="text-sm text-neutral-500">Easily accessible office location in {{ cityText }}.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Patient-Centered Focus</h3>
                    <p class="text-sm text-neutral-500">Welcoming environment for all patients seeking consultations.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 rounded-2xl border border-neutral-100 space-y-6 shadow-xs">
                <h3 class="text-xl font-bold text-neutral-900">Practice Information</h3>
                <div class="space-y-4 text-sm text-neutral-600 divide-y divide-neutral-200/60">
                  <div class="flex justify-between pt-3">
                    <span class="font-medium text-neutral-900">Primary Category</span>
                    <span class="text-neutral-600">{{ categoryText }}</span>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="font-medium text-neutral-900">City / Region</span>
                    <span class="text-neutral-600">{{ cityText }}</span>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="font-medium text-neutral-900">Contact Number</span>
                    <span class="text-neutral-600">{{ phoneClean || 'Available on request' }}</span>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="font-medium text-neutral-900">Address</span>
                    <span class="text-neutral-600 text-right max-w-xs truncate">{{ addressFull || cityText }}</span>
                  </div>
                </div>
                <div class="pt-2">
                  <UButton href="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                    Contact Practice
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs border border-neutral-200/60">
              Our Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Specialized Dental Care
            </h2>
            <p class="text-neutral-600 text-base">
              Providing professional dental clinic services centered around your oral health needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive dental check-ups and diagnostic assessments to evaluate and maintain your oral health.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Oral Care & Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Targeted dental procedures and routine treatments performed with professional care and attention.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Guidance</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Personalized advice and recommendations for maintaining long-term dental hygiene and prevention.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
            Ready to schedule your visit with {{ titleText }}?
          </h2>
          <p class="text-sky-100 max-w-xl mx-auto text-base">
            Reach out today to book your appointment or inquire about our services in {{ cityText }}.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton href="#contact" size="lg" class="bg-white text-(--brand-ink) hover:bg-neutral-100 font-semibold px-8">
              Book Appointment
            </UButton>
            <template v-if="phoneClean">
              <UButton :to="`tel:${phoneClean}`" size="lg" color="neutral" variant="outline" class="border-white text-white hover:bg-white/10" icon="i-lucide-phone">
                Call {{ phoneClean }}
              </UButton>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Timing & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              Plan your visit according to our weekly schedule. Today is <span class="font-semibold text-neutral-900">{{ todayDayName || 'today' }}</span>.
            </p>
          </div>

          <div v-if="openHoursObj" class="bg-neutral-50 rounded-2xl border border-neutral-200/60 overflow-hidden shadow-xs">
            <div class="divide-y divide-neutral-200/60">
              <div
                v-for="item in openHoursObj"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-(--brand-soft)/60 font-semibold': item.day === todayDayName }"
              >
                <span class="text-neutral-900 flex items-center gap-2">
                  <span v-if="item.day === todayDayName" class="size-2 rounded-full bg-(--brand)"></span>
                  {{ item.day }}
                </span>
                <span :class="item.hours === 'Closed' ? 'text-rose-600 font-medium' : 'text-neutral-600'">
                  {{ item.hours }}
                </span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-8">
            Opening hours information is currently unavailable. Please contact the clinic directly.
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs border border-neutral-200/60">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected reviews
            </h2>
            <p class="text-neutral-600 text-base">
              Read what patients have shared about their experience with {{ titleText }}.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(review, index) in reviewsList"
              :key="review.review_id || index"
              class="bg-white p-8 rounded-2xl border border-neutral-200/60 shadow-xs space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      :src="review.ProfilePicture"
                      :alt="review.Name || 'Patient'"
                      size="md"
                    />
                    <div>
                      <h3 class="font-bold text-neutral-900 text-sm">{{ review.Name || 'Anonymous Patient' }}</h3>
                      <p class="text-xs text-neutral-500" v-if="review.published_at">
                        {{ new Date(review.published_at).toLocaleDateString() }}
                      </p>
                    </div>
                  </div>
                  <div v-if="review.Rating" class="flex items-center text-amber-500">
                    <UIcon v-for="n in Number(review.Rating)" :key="n" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
                <p class="text-neutral-600 text-sm italic leading-relaxed">
                  "{{ review.text_original || review.text_translated || review.Description || 'Verified patient review.' }}"
                </p>
              </div>
              <div class="text-xs text-neutral-400 pt-2 border-t border-neutral-100 flex items-center justify-between">
                <span>Source: Google Reviews</span>
                <span v-if="review.When">{{ review.When }}</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-12 bg-white rounded-2xl border border-neutral-200/60">
            No detailed reviews available at the moment. Overall rating: <span class="font-bold text-neutral-900">{{ b?.review_rating || 'N/A' }} / 5.0</span>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="addressFull || mapEmbedUrl" id="location" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Visit Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Our Location
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base">
                Conveniently located in {{ cityText }}. Drop by our office or contact us to schedule an appointment.
              </p>

              <div class="space-y-4 pt-2 text-sm text-neutral-700">
                <div v-if="addressFull" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="font-semibold text-neutral-900 block">Address</span>
                    <span class="text-neutral-600">{{ addressFull }}</span>
                  </div>
                </div>

                <div v-if="phoneClean" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <span class="font-semibold text-neutral-900 block">Phone</span>
                    <a :to="`tel:${phoneClean}`" class="text-(--brand-ink) hover:underline">{{ phoneClean }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" icon="i-lucide-external-link" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden shadow-lg border border-neutral-200/60 bg-neutral-100">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                  Map view unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-(--brand-ink) text-xs font-semibold shadow-xs border border-neutral-200/60">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find answers to common questions about our practice, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 list-none">
                <span>What are the opening hours of {{ titleText }}?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our hours vary by day. Please check our opening hours section above for the complete weekly schedule.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are located at {{ addressFull || cityText }}. You can view our exact location on the map section above.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 list-none">
                <span>How can I schedule an appointment or contact the practice?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can call us directly at {{ phoneClean || 'our listed phone number' }} or use the contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 list-none">
                <span>What services does {{ titleText }} provide?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We provide professional dental clinic services including consultations and oral care treatments in {{ cityText }}.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact {{ titleText }}
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base">
                Have questions or want to schedule an appointment? Reach out to us through phone or send a message using the form.
              </p>

              <div class="space-y-4 pt-2 text-sm text-neutral-700">
                <div v-if="phoneClean" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <span class="font-semibold text-neutral-900 block">Phone</span>
                    <a :to="`tel:${phoneClean}`" class="text-(--brand-ink) hover:underline">{{ phoneClean }}</a>
                  </div>
                </div>

                <div v-if="addressFull" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="font-semibold text-neutral-900 block">Location</span>
                    <span class="text-neutral-600">{{ addressFull }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <span class="font-semibold text-neutral-900 block">Practice Status</span>
                    <span class="text-neutral-600">Open during scheduled clinic hours</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-2xl border border-neutral-200/60 shadow-xs">
                <form class="space-y-6" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-medium text-neutral-900">
                        Full Name <span class="text-rose-500">*</span>
                      </label>
                      <input
                        id="contact-name"
                        v-model="contactForm.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your name"
                        class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-medium text-neutral-900">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="contactForm.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="you@example.com"
                        class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-medium text-neutral-900">
                      Phone Number <span class="text-neutral-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-medium text-neutral-900">
                      Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    ></textarea>
                  </div>

                  <div aria-live="polite">
                    <p v-if="formMessage" :class="formStatus === 'error' ? 'text-rose-600 text-sm font-medium' : 'text-emerald-700 text-sm font-medium'">
                      {{ formMessage }}
                    </p>
                  </div>

                  <div class="space-y-3">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3 px-6 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-sm transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 min-h-[44px] cursor-pointer disabled:opacity-50"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                    </button>
                    <p class="text-xs text-neutral-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-16">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                {{ titleText.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight text-white">
                {{ titleText }}
              </span>
            </div>
            <p class="text-neutral-400 text-sm max-w-sm leading-relaxed">
              Professional {{ categoryText }} dedicated to patient care and oral health in {{ cityText }}.
            </p>
          </div>

          <div class="space-y-3 text-sm">
            <h3 class="font-semibold text-white uppercase tracking-wider text-xs">Quick Links</h3>
            <ul class="space-y-2 text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3 text-sm">
            <h3 class="font-semibold text-white uppercase tracking-wider text-xs">Contact Info</h3>
            <ul class="space-y-2 text-neutral-400">
              <li v-if="phoneClean">Phone: <a :to="`tel:${phoneClean}`" class="text-white hover:underline">{{ phoneClean }}</a></li>
              <li v-if="addressFull">Address: {{ addressFull }}</li>
              <li>City: {{ cityText }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ titleText }}. All rights reserved.</p>
          <p>{{ categoryText }} in {{ cityText }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 flex items-center gap-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <template v-if="phoneClean">
        <UButton :to="`tel:${phoneClean}`" icon="i-lucide-phone" color="neutral" variant="outline" class="flex-1 justify-center">
          Call Now
        </UButton>
      </template>
      <UButton href="#contact" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium">
        Book Appointment
      </UButton>
    </div>
  </div>
</template>
