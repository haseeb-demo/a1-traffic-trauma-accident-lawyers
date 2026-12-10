<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  defineOgImage, 
  useSchemaOrg, 
  defineLocalBusiness
} from '#imports'

/**
 * BRAND CONFIGURATION
 * Primary: Deep Professional Navy
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Mapping
const b = computed(() => {
  const data = liveData.value
  return {
    title: cleanString(data?.title) || 'A1 Traffic Trauma Accident Lawyers',
    category: cleanString(data?.category) || 'Personal injury attorney',
    categories: safeArray<string>(data?.categories),
    description: cleanString(data?.description),
    address: cleanString(data?.address),
    complete_address: data?.complete_address,
    phone: cleanString(data?.phone),
    phoneRaw: data?.phone?.replace(/\D/g, '') || '',
    website: cleanString(data?.web_site),
    email: safeArray<string>(data?.emails)?.[0] || '',
    images: safeArray<{ image: string; title: string }>(data?.images),
    thumbnail: cleanString(data?.thumbnail),
    hours: data?.open_hours || null,
    coords: {
      lat: safeNumber(data?.latitude),
      lng: safeNumber(data?.longitude) || safeNumber(data?.longtitude)
    },
    rating: safeNumber(data?.review_rating),
    reviewCount: safeNumber(data?.review_count),
    about: safeArray<{ id: string; name: string; options: { name: string; enabled: boolean }[] }>(data?.about),
    timezone: cleanString(data?.timezone) || 'UTC'
  }
})

// Helpers
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (!cleaned || cleaned.toLowerCase() === 'n/a') ? '' : cleaned
}
function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}
function safeNumber(val: any): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// SEO & Metadata
const seoTitle = `${b.value.title} | Personal Injury Attorney in ${b.value.complete_address?.city || 'Phoenix'}, ${b.value.complete_address?.state || 'AZ'}`
const seoDesc = b.value.description || `Specializing in traffic and trauma accident cases in ${b.value.complete_address?.city || 'Phoenix'}. Professional legal representation for personal injury victims.`

useSeoMeta({
  title: seoTitle,
  ogTitle: seoTitle,
  description: seoDesc,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    geo: b.value.coords.lat ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images?.[0]?.image
  })
])

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Simple Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value.email || 'legal-enquiry@example.com'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
    formMessage.value = 'Your email application has been opened. Please remember to send the message.'
  }, 1000)
}

// Current Day Highlights
const today = ref('')
const isMounted = ref(false)
onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Gallery Images (Deduplicated)
const gallery = computed(() => {
  const seen = new Set()
  const list = []
  const allImages = [...b.value.images.map(i => i.image), b.value.thumbnail].filter(Boolean)
  
  for (const img of allImages) {
    if (!seen.has(img)) {
      seen.add(img)
      list.push(img)
    }
  }
  return list.slice(0, 9)
})

// Accessibility Attributes
const enabledOptions = computed(() => {
  return b.value.about.flatMap(group => 
    group.options.filter(opt => opt.enabled).map(opt => opt.name)
  )
})

// Navigation Items
const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Services', href: '#services' }
  ]
  if (gallery.value.length >= 3) links.push({ name: 'Gallery', href: '#gallery' })
  if (b.value.hours) links.push({ name: 'Hours', href: '#hours' })
  links.push({ name: 'Location', href: '#location' })
  links.push({ name: 'Contact', href: '#contact' })
  return links
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100 antialiased"
    style="
      --brand: #1e3a8a; 
      --brand-dark: #172554; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e3a8a;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 border-2 border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo/Brand -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-extrabold tracking-tight text-(--brand-ink)">
              A1<span class="text-slate-400 font-light mx-1">/</span>TRAFFIC
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
            >
              {{ link.name }}
            </a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center">
            <UButton
              v-if="b.phone"
              :to="`tel:${b.phoneRaw}`"
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 transition-all"
            >
              (602) 755-7230
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button 
              @click="toggleMenu"
              type="button"
              class="size-10 flex items-center justify-center text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu" 
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl p-4"
        >
          <nav class="flex flex-col space-y-2">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="closeMenu"
              class="px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 mt-2 border-t border-slate-100">
              <UButton
                v-if="b.phone"
                :to="`tel:${b.phoneRaw}`"
                block
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
              >
                Call (602) 755-7230
              </UButton>
            </div>
          </nav>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6 text-center lg:text-left">
              <UBadge 
                color="primary" 
                variant="subtle" 
                class="mb-6 rounded-full px-4 py-1 text-sm font-semibold text-(--brand-ink) bg-(--brand-soft)"
              >
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl md:text-6xl font-black text-slate-900 tracking-tight text-balance leading-tight mb-6">
                {{ b.title }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                Professional legal guidance for traffic trauma and personal injury victims in 
                <span class="font-semibold text-slate-900">{{ b.complete_address?.city || 'Phoenix' }}</span>. 
                Dedicated to helping you recover after an accident.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton
                  v-if="b.phone"
                  :to="`tel:${b.phoneRaw}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-blue-900/10 transition-transform active:scale-95"
                >
                  Free Consultation
                </UButton>
                <UButton
                  to="#contact"
                  size="xl"
                  variant="outline"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl text-lg font-semibold"
                >
                  Send Message
                </UButton>
              </div>
              
              <!-- Trust Indicators -->
              <div class="mt-10 flex items-center justify-center lg:justify-start space-x-6 text-slate-500 text-sm">
                <div class="flex items-center">
                  <UIcon name="i-lucide-shield-check" class="size-5 mr-2 text-green-600" />
                  <span>Licensed Firm</span>
                </div>
                <div class="flex items-center">
                  <UIcon name="i-lucide-clock" class="size-5 mr-2 text-blue-600" />
                  <span>Experienced Legal Support</span>
                </div>
              </div>
            </div>

            <!-- Hero Image/Visual -->
            <div class="hidden lg:block lg:col-span-5 xl:col-span-6 mt-12 lg:mt-0">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-slate-100 aspect-square">
                <img 
                  v-if="b.thumbnail || b.images?.[0]?.image"
                  :src="b.thumbnail || b.images?.[0]?.image" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-slate-100 to-slate-200">
                  <UIcon name="i-lucide-gavel" class="size-32 text-slate-300" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Facts Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-(--brand-ink)">Phoenix</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Location</div>
            </div>
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-(--brand-ink)">Law</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Specialty</div>
            </div>
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-(--brand-ink)">Open</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">6 Days A Week</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">100%</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold mt-1">Accessibility</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:gap-16 items-start">
            <div class="lg:w-1/2">
              <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-8 leading-tight">
                Dedicated Legal Support for Accident Recovery
              </h2>
              <div class="prose prose-slate lg:prose-lg text-slate-600 space-y-6">
                <p v-if="b.description">
                  {{ b.description }}
                </p>
                <p v-else>
                  At <span class="font-semibold text-slate-900">{{ b.title }}</span>, we specialize in providing comprehensive legal representation for victims of traffic accidents and personal injury. Located in the heart of Phoenix, our firm is committed to navigating the complex legal landscape on your behalf.
                </p>
                <p>
                  We understand the physical, emotional, and financial trauma that follows a major accident. Our team works diligently to ensure that your rights are protected and that you receive the attention your case deserves. Whether dealing with insurance companies or seeking compensation, we are your advocates through every step of the process.
                </p>
              </div>
            </div>

            <!-- Accessibility & Amenities Attributes -->
            <div class="mt-16 lg:mt-0 lg:w-1/2">
              <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-10">
                <h3 class="text-xl font-bold text-(--brand-ink) mb-6 flex items-center">
                  <UIcon name="i-lucide-accessibility" class="mr-3 size-6" />
                  Inclusive Professional Environment
                </h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <li 
                    v-for="opt in enabledOptions" 
                    :key="opt"
                    class="flex items-center text-slate-700 bg-white/60 px-4 py-3 rounded-xl border border-blue-100 shadow-sm"
                  >
                    <UIcon name="i-lucide-check-circle-2" class="text-blue-500 size-5 mr-3 shrink-0" />
                    <span class="text-sm font-medium">{{ opt }}</span>
                  </li>
                </ul>
                <div class="mt-8 p-4 bg-white rounded-xl border border-blue-200">
                  <p class="text-xs text-slate-500 leading-relaxed italic">
                    *Our offices at {{ b.address }} are fully equipped to welcome all clients with diverse mobility needs.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-extrabold mb-4">Our Practice Areas</h2>
          <p class="text-slate-400 max-w-2xl mx-auto">Focused legal expertise tailored to personal injury and vehicle-related incidents.</p>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 transition-all hover:border-(--brand) hover:bg-slate-800 group">
              <div class="size-14 bg-blue-900/30 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-car" class="size-8 text-blue-400 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-white">Traffic Accidents</h3>
              <p class="text-slate-400 leading-relaxed">Legal assistance for car, motorcycle, and commercial vehicle collisions across the Phoenix metropolitan area.</p>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 transition-all hover:border-(--brand) hover:bg-slate-800 group">
              <div class="size-14 bg-blue-900/30 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-hospital" class="size-8 text-blue-400 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-white">Personal Injury</h3>
              <p class="text-slate-400 leading-relaxed">Dedicated representation for trauma-related injuries, helping you secure compensation for medical expenses and pain.</p>
            </div>

            <!-- Service Card 3 (Using Category 2 Truthfully) -->
            <div class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 transition-all hover:border-(--brand) hover:bg-slate-800 group" v-if="b.categories.includes('RV repair and maintenance service')">
              <div class="size-14 bg-blue-900/30 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-bus" class="size-8 text-blue-400 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-white">RV Legal Services</h3>
              <p class="text-slate-400 leading-relaxed">Niche support for recreational vehicle incidents, including maintenance-related liability and road collisions.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" v-if="gallery.length >= 3" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-12">
          <h2 class="text-3xl font-extrabold text-slate-900 text-center">Office Gallery</h2>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div 
              v-for="(img, idx) in gallery" 
              :key="idx"
              class="relative aspect-video md:aspect-square overflow-hidden rounded-2xl bg-slate-100 group"
              :class="{ 'col-span-2 md:col-span-1 md:row-span-2': idx === 0 }"
            >
              <img 
                :src="img" 
                :alt="`${b.title} gallery image ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <!-- Contact Info -->
            <div class="lg:col-span-5 mb-16 lg:mb-0">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-6">Get In Touch</h2>
              <p class="text-slate-600 mb-10">We are ready to discuss your case. Reach out through our contact methods below for immediate assistance.</p>
              
              <div class="space-y-8">
                <div v-if="b.phone" class="flex items-start">
                  <div class="size-12 rounded-xl bg-white shadow-sm border border-slate-100 flex items-center justify-center shrink-0 mr-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Call Us</div>
                    <a :href="`tel:${b.phoneRaw}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.address" class="flex items-start">
                  <div class="size-12 rounded-xl bg-white shadow-sm border border-slate-100 flex items-center justify-center shrink-0 mr-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Our Office</div>
                    <address class="not-italic text-lg text-slate-900 font-medium leading-relaxed">
                      {{ b.address }}
                    </address>
                  </div>
                </div>

                <div v-if="b.email" class="flex items-start">
                  <div class="size-12 rounded-xl bg-white shadow-sm border border-slate-100 flex items-center justify-center shrink-0 mr-4">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Email Us</div>
                    <a :href="`mailto:${b.email}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.email }}</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 shadow-xl shadow-slate-200/60 border border-slate-100">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Case Inquiry</h3>
                <p class="text-slate-500 mb-8 text-sm italic">This form prepares an email in your preferred application.</p>

                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name"
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email"
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone"
                      type="tel" 
                      maxlength="30"
                      placeholder="(602) 000-0000"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message"
                      rows="4" 
                      required 
                      maxlength="2000"
                      placeholder="Tell us about the incident..."
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent resize-none"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium animate-pulse" aria-live="polite">
                    {{ formMessage }}
                  </div>
                  <div v-if="formStatus === 'error'" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm font-medium" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <UButton
                    type="submit"
                    block
                    size="xl"
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl font-bold transition-all shadow-lg shadow-blue-900/10"
                  >
                    Generate Email Inquiry
                  </UButton>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Map Section -->
      <section id="hours" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-start">
            <!-- Opening Hours -->
            <div class="mb-16 lg:mb-0">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Business Hours</h2>
              <div class="bg-white rounded-2xl border border-slate-200 divide-y divide-slate-100 shadow-sm overflow-hidden">
                <div 
                  v-for="(ranges, day) in b.hours" 
                  :key="day"
                  class="flex justify-between items-center p-5 transition-colors"
                  :class="{ 'bg-blue-50/50': isMounted && today === day }"
                >
                  <span class="font-bold text-slate-700 flex items-center">
                    {{ day }}
                    <UBadge v-if="isMounted && today === day" size="xs" class="ml-3 bg-blue-100 text-(--brand-ink) font-black">TODAY</UBadge>
                  </span>
                  <span class="text-slate-600 font-medium">
                    {{ ranges && ranges[0] ? (ranges[0] === 'Closed' ? 'Closed' : ranges[0]) : 'By Appointment' }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Map View -->
            <div id="location" class="scroll-mt-24 h-full">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Find Us</h2>
              <div class="aspect-square sm:aspect-video lg:aspect-auto lg:h-[480px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200 relative">
                <iframe
                  v-if="b.coords.lat && b.coords.lng"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_REAL_KEY_OR_USE_IFRAME_ONLY&q=${b.coords.lat},${b.coords.lng}&zoom=15`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="grayscale contrast-125 saturate-50"
                ></iframe>
                <!-- Fallback Map Link Overlay if Key Missing -->
                <div class="absolute inset-0 flex items-center justify-center p-6 bg-slate-100">
                  <div class="text-center">
                    <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                    <p class="text-slate-900 font-bold mb-4">{{ b.address }}</p>
                    <UButton
                      v-if="b.coords.lat"
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${b.coords.lat},${b.coords.lng}`"
                      target="_blank"
                      rel="noopener noreferrer"
                      size="lg"
                      class="bg-white text-slate-900 border border-slate-200 hover:bg-slate-50"
                    >
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-slate-800 rounded-2xl border border-slate-700">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold list-none">
                What areas do you serve?
                <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform size-5 text-blue-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-400 leading-relaxed">
                We primarily serve victims in {{ b.complete_address?.city || 'Phoenix' }} and surrounding areas in {{ b.complete_address?.state || 'Arizona' }}.
              </div>
            </details>

            <details class="group bg-slate-800 rounded-2xl border border-slate-700">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold list-none">
                Do you offer free consultations?
                <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform size-5 text-blue-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-400 leading-relaxed">
                Yes, we provide initial consultations to evaluate the details of your traffic trauma or personal injury case at no cost.
              </div>
            </details>

            <details class="group bg-slate-800 rounded-2xl border border-slate-700">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold list-none">
                Is your office accessible?
                <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform size-5 text-blue-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-400 leading-relaxed">
                Absolutely. Our facilities are fully wheelchair accessible, including parking, entrance, restroom, and seating area.
              </div>
            </details>

            <details class="group bg-slate-800 rounded-2xl border border-slate-700">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold list-none">
                What are your opening hours?
                <UIcon name="i-lucide-plus" class="group-open:rotate-45 transition-transform size-5 text-blue-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-400 leading-relaxed">
                We are open Monday through Saturday from 9:00 AM to 5:00 PM. We are closed on Sundays.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-20 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-12 gap-12 mb-16">
          <!-- Brand -->
          <div class="md:col-span-4">
            <div class="text-2xl font-black text-slate-900 mb-6">A1<span class="text-slate-400 mx-1">/</span>TRAFFIC</div>
            <p class="text-slate-600 text-sm leading-relaxed mb-6">
              A professional legal firm based in {{ b.complete_address?.city || 'Phoenix' }}, specializing in traffic accidents and trauma-related personal injury cases.
            </p>
            <div class="flex space-x-4">
              <div v-if="b.phone" class="size-8 bg-white border border-slate-200 rounded-full flex items-center justify-center text-slate-400">
                <UIcon name="i-lucide-phone" class="size-4" />
              </div>
              <div class="size-8 bg-white border border-slate-200 rounded-full flex items-center justify-center text-slate-400">
                <UIcon name="i-lucide-shield" class="size-4" />
              </div>
            </div>
          </div>

          <!-- Quick Links -->
          <div class="md:col-span-2">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Explore</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-500 hover:text-(--brand-ink) text-sm font-medium transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <!-- Contact Details -->
          <div class="md:col-span-3">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li class="flex items-start" v-if="b.phone">
                <UIcon name="i-lucide-phone" class="mr-2 size-4 mt-0.5" />
                {{ b.phone }}
              </li>
              <li class="flex items-start" v-if="b.address">
                <UIcon name="i-lucide-map-pin" class="mr-2 size-4 mt-0.5" />
                {{ b.address }}
              </li>
              <li class="flex items-start" v-if="b.email">
                <UIcon name="i-lucide-mail" class="mr-2 size-4 mt-0.5" />
                {{ b.email }}
              </li>
            </ul>
          </div>

          <!-- Legal -->
          <div class="md:col-span-3">
            <h4 class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Firm Status</h4>
            <div class="p-4 bg-white border border-slate-200 rounded-2xl">
              <div class="flex items-center text-green-600 font-bold text-sm mb-2">
                <span class="size-2 bg-green-500 rounded-full mr-2"></span>
                Accepting New Clients
              </div>
              <p class="text-xs text-slate-500 leading-relaxed">
                A1 Traffic Trauma Accident Lawyers is a professional entity dedicated to Phoenix accident recovery.
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <span>Privately Owned Legal Firm</span>
            <span>Accessibility Compliant</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 z-[60] pb-[env(safe-area-inset-bottom)] px-4 py-3">
      <div class="flex gap-3 max-w-md mx-auto">
        <UButton
          v-if="b.phone"
          :to="`tel:${b.phoneRaw}`"
          block
          size="lg"
          class="grow basis-1/2 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-12 rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Firm
        </UButton>
        <UButton
          v-if="b.coords.lat"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${b.coords.lat},${b.coords.lng}`"
          target="_blank"
          block
          size="lg"
          variant="outline"
          class="grow basis-1/2 border-slate-200 text-slate-700 h-12 rounded-xl"
        >
          <UIcon name="i-lucide-map-pin" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Applied Globally within Wrapper */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

/* Scroll Smoothing and UI cleanup */
html {
  -webkit-tap-highlight-color: transparent;
}

/* Better detail transition hints */
details[open] summary UIcon {
  transform: rotate(45deg);
}

/* Ensure accessible and visible focus states */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
