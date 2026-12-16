<script setup lang="ts">
/**
 * Hussnain Waqar and Hashim Law Associates - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// Core fetch for business data
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Safe data source
const b = computed(() => live.value || {})

// Helper: Clean strings and handle fallbacks
const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
const hasValue = (val: any) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

// Business Facts
const title = computed(() => clean(b.value?.title) || 'Hussnain Waqar and Hashim Law Associates')
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const phone = computed(() => clean(b.value?.phone))
const email = computed(() => b.value?.emails?.[0] || '')
const address = computed(() => clean(b.value?.address))
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')
const rating = computed(() => Number(b.value?.review_rating) || 0)
const reviewCount = computed(() => Number(b.value?.review_count) || 0)

// SEO Metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional legal services at Hussnain Waqar and Hashim Law Associates in Lahore. Highly rated legal team specializing in litigation and corporate counsel.`,
  ogTitle: `${title.value} | Expert Lawyers in Lahore`,
  ogDescription: `Trusted legal associates located at Bank Square, Shahrah-e-Quaid-e-Azam. Providing expert litigation and legal services with a 4.9-star reputation.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    aggregateRating: rating.value > 0 ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    }))
  })
])

// State & UI Logic
const isMenuOpen = ref(false)
const today = ref('')
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'Home', href: '#' },
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = email.value || 'info@example.com'
  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 800)
}

// Map Logic
const googleMapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY_OR_USE_IFRAME_SEARCH&q=${lat},${lng}`
  }
  if (address.value) {
    return `https://www.google.com/maps?q=${encodeURIComponent(address.value)}&output=embed`
  }
  return ''
})

// Images Fallback
const heroImage = b.value?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop'
const officeImage = 'https://images.unsplash.com/photo-1505664063603-23e48b01df56?q=80&w=2070&auto=format&fit=crop'
</script>

<template>
  <div class="min-h-screen bg-slate-50 font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900 overflow-x-hidden" 
    style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Skip Navigation -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:text-(--brand-ink) focus:font-semibold">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-18">
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl sm:text-2xl font-serif font-bold text-slate-900 tracking-tight line-clamp-1">
              {{ title }}
            </span>
          </div>
          
          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
          </nav>

          <div class="hidden md:block">
            <UButton v-if="phone" :to="`tel:${phone}`" color="blue" variant="solid" class="rounded-md font-semibold px-5 py-2.5">
              Call Now
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button @click="isMenuOpen = !isMenuOpen" 
              class="inline-flex items-center justify-center p-2 rounded-md text-slate-400 hover:text-slate-500 hover:bg-slate-100 outline-hidden"
              aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition enter-active-class="transition duration-150 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-100 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 shadow-lg px-2 pt-2 pb-3 space-y-1">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" 
            class="block px-3 py-3 rounded-md text-base font-medium text-slate-700 hover:text-(--brand-ink) hover:bg-blue-50">
            {{ link.name }}
          </a>
          <div v-if="phone" class="mt-4 px-3">
            <UButton :to="`tel:${phone}`" block color="blue" variant="solid" class="py-3 text-lg">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content" class="pt-18">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" :alt="title" fetchpriority="high" loading="eager" decoding="async" class="w-full h-full object-cover opacity-30 grayscale-[0.5]" referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-b from-slate-900/60 via-slate-900/80 to-slate-900"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 sm:py-32 lg:py-48 text-center sm:text-left">
          <div class="max-w-3xl">
            <UBadge v-if="rating" color="blue" variant="subtle" class="mb-6 rounded-full px-4 py-1 text-sm font-semibold uppercase tracking-wider">
              Highly Rated Legal Counsel • {{ rating }} / 5.0
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-serif font-bold text-white mb-6 leading-tight tracking-tight text-balance">
              {{ title }}
            </h1>
            <p class="text-xl sm:text-2xl text-slate-300 mb-10 leading-relaxed max-w-2xl text-pretty">
              Leading legal expertise in the heart of {{ city }}. We provide comprehensive litigation and advisory services dedicated to achieving exceptional results for our clients.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center sm:justify-start">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" color="blue" variant="solid" class="rounded-md font-bold px-8 py-4 shadow-lg hover:shadow-blue-900/20">
                Schedule Consultation
              </UButton>
              <UButton href="#about" size="xl" color="white" variant="ghost" class="rounded-md font-bold px-8 py-4 bg-white/10 text-white hover:bg-white/20 backdrop-blur-sm">
                About the Firm
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 text-center">
            <div class="flex flex-col">
              <span class="text-3xl font-serif font-bold text-slate-900">{{ rating }} / 5.0</span>
              <span class="text-sm text-slate-500 font-medium uppercase tracking-widest mt-1">Reputation</span>
            </div>
            <div class="flex flex-col">
              <span class="text-3xl font-serif font-bold text-slate-900">{{ reviewCount }}+</span>
              <span class="text-sm text-slate-500 font-medium uppercase tracking-widest mt-1">Client Reviews</span>
            </div>
            <div class="flex flex-col">
              <span class="text-3xl font-serif font-bold text-slate-900">Lahore</span>
              <span class="text-sm text-slate-500 font-medium uppercase tracking-widest mt-1">Bank Square</span>
            </div>
            <div class="flex flex-col">
              <span class="text-3xl font-serif font-bold text-slate-900">Active</span>
              <span class="text-sm text-slate-500 font-medium uppercase tracking-widest mt-1">Punjab Courts</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-18">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative">
                <img :src="officeImage" alt="Professional Legal Workspace" class="rounded-2xl shadow-2xl relative z-10 w-full object-cover aspect-4/3" loading="lazy" decoding="async" referrerpolicy="no-referrer">
                <div class="absolute -bottom-6 -right-6 w-48 h-48 bg-blue-100 rounded-2xl -z-0"></div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">About the Associates</h2>
              <p class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-8 leading-tight">
                Dedicated Legal Professionals Serving Lahore's Legal Needs
              </p>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed text-pretty">
                <p>
                  {{ title }} is a distinguished legal firm established at the prestigious Bank Square in Lahore. Our team of associates brings together years of collective experience in navigating the complexities of the Pakistani legal system.
                </p>
                <p>
                  Recognized by clients as one of the most effective legal teams in Punjab, we pride ourselves on our meticulous approach to litigation and our unwavering commitment to our clients' success. Whether dealing with complex corporate disputes or critical personal litigation, our associates provide strategic counsel tailored to each unique case.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-900">High Court Advocates</span>
                </div>
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-900">Litigation Specialists</span>
                </div>
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-900">Strategic Legal Counsel</span>
                </div>
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-900">Proven Track Record</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 border-y border-slate-200 scroll-mt-18">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Our Expertise</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-6 leading-tight">
              Comprehensive Legal Services
            </p>
            <p class="text-lg text-slate-600">
              Our associates provide a broad range of legal services designed to meet the evolving needs of both corporate entities and individual clients.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-10 rounded-2xl shadow-xs border border-slate-200 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-8 group-hover:bg-blue-600 transition-colors">
                <UIcon name="i-lucide-gavel" class="size-7 text-blue-600 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-4">Civil & Criminal Litigation</h3>
              <p class="text-slate-600 leading-relaxed">
                Expert representation across all tiers of the judiciary, including the Lahore High Court and District Courts, handling complex cases with strategic precision.
              </p>
            </div>

            <div class="bg-white p-10 rounded-2xl shadow-xs border border-slate-200 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-8 group-hover:bg-blue-600 transition-colors">
                <UIcon name="i-lucide-briefcase" class="size-7 text-blue-600 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-4">Corporate & Business Law</h3>
              <p class="text-slate-600 leading-relaxed">
                Navigating the regulatory landscape for businesses, including company formation, contract negotiation, and compliance with Pakistani corporate laws.
              </p>
            </div>

            <div class="bg-white p-10 rounded-2xl shadow-xs border border-slate-200 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-8 group-hover:bg-blue-600 transition-colors">
                <UIcon name="i-lucide-scale" class="size-7 text-blue-600 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-4">Legal Advisory & Research</h3>
              <p class="text-slate-600 leading-relaxed">
                In-depth legal research and advisory services to help clients make informed decisions and mitigate legal risks before they escalate.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white scroll-mt-18">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Testimonials</h2>
              <p class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 leading-tight">
                Trusted by Clients Across Punjab
              </p>
            </div>
            <div class="flex items-center bg-blue-50 px-6 py-3 rounded-full border border-blue-100">
              <div class="flex mr-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-yellow-400 text-yellow-400" />
              </div>
              <span class="font-bold text-slate-900">{{ rating }} Rating</span>
              <span class="mx-2 text-slate-300">|</span>
              <span class="text-slate-600 font-medium">{{ reviewCount }} Reviews</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in b.user_reviews?.slice(0, 4)" :key="review.review_id" class="bg-slate-50 p-8 rounded-2xl border border-slate-200 relative">
              <UIcon name="i-lucide-quote" class="absolute top-8 right-8 size-12 text-blue-100 -z-0" />
              <div class="relative z-10">
                <div class="flex items-center mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-white shadow-sm" />
                  <div class="ml-4">
                    <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                    <div class="flex">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-yellow-400 text-yellow-400" />
                    </div>
                  </div>
                </div>
                <p class="text-slate-700 italic leading-relaxed text-pretty">
                  "{{ review.text_original || review.Description }}"
                </p>
                <div class="mt-6 text-sm text-slate-400 font-medium">
                  Published {{ review.When }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="relative py-24 bg-(--brand) text-white overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-blue-200 via-transparent to-transparent"></div>
        </div>
        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl sm:text-5xl font-serif font-bold mb-8 leading-tight">
            Require Strategic Legal Consultation?
          </h2>
          <p class="text-xl text-blue-100 mb-12 max-w-3xl mx-auto leading-relaxed">
            Our associates are ready to evaluate your case and provide expert guidance. Contact our Bank Square office to schedule a formal consultation.
          </p>
          <div class="flex flex-col sm:flex-row gap-6 justify-center">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" color="white" variant="solid" class="rounded-md font-bold px-10 py-5 text-(--brand-ink) hover:bg-slate-100 shadow-xl">
              Call {{ phone }}
            </UButton>
            <UButton href="#contact" size="xl" color="white" variant="outline" class="rounded-md font-bold px-10 py-5 border-2 hover:bg-white/10">
              Send an Inquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="py-24 bg-white scroll-mt-18">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-16">
            <!-- Hours -->
            <div class="lg:col-span-5">
              <h2 class="text-2xl font-serif font-bold text-slate-900 mb-8 flex items-center">
                <UIcon name="i-lucide-clock" class="size-6 mr-3 text-blue-600" />
                Office Hours
              </h2>
              <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200">
                <ul class="space-y-4">
                  <li v-for="(hours, day) in b.open_hours" :key="day" 
                    class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-(--brand-ink)': mounted && today === day }">
                    <span class="flex items-center">
                      {{ day }}
                      <span v-if="mounted && today === day" class="ml-3 inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-blue-100 text-blue-800">
                        Today
                      </span>
                    </span>
                    <span :class="hours[0] === 'Closed' ? 'text-red-500' : 'text-slate-700'">
                      {{ Array.isArray(hours) ? hours[0] : 'By Appointment' }}
                    </span>
                  </li>
                </ul>
                <div class="mt-8 p-4 bg-white rounded-lg border border-slate-200 text-sm text-slate-500 italic">
                  Note: Consultations are strictly by prior appointment during office hours.
                </div>
              </div>
            </div>

            <!-- Map & Directions -->
            <div class="lg:col-span-7">
              <h2 class="text-2xl font-serif font-bold text-slate-900 mb-8 flex items-center">
                <UIcon name="i-lucide-map-pin" class="size-6 mr-3 text-blue-600" />
                Find Our Office
              </h2>
              <div class="bg-slate-200 rounded-2xl overflow-hidden shadow-inner h-96 relative group">
                <iframe v-if="googleMapsEmbedUrl" :src="googleMapsEmbedUrl" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade" class="absolute inset-0"></iframe>
                <div v-else class="flex items-center justify-center h-full text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12 mb-4" />
                  <span>Map data unavailable</span>
                </div>
              </div>
              <div class="mt-8 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-6">
                <div>
                  <p class="font-bold text-slate-900">{{ title }}</p>
                  <p class="text-slate-600 leading-relaxed">{{ address }}</p>
                </div>
                <UButton v-if="b.link" :to="b.link" target="_blank" color="blue" variant="outline" icon="i-lucide-external-link" class="rounded-md shrink-0">
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 border-t border-slate-200 scroll-mt-18">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Contact</h2>
              <p class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-8 leading-tight">
                Get in Touch With Our Legal Team
              </p>
              <p class="text-lg text-slate-600 mb-12 leading-relaxed">
                Have a legal question or need to schedule a consultation? We are here to help. Reach out via phone or the inquiry form, and our associates will get back to you.
              </p>

              <div class="space-y-8">
                <div v-if="phone" class="flex items-start">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-600" />
                  </div>
                  <div class="ml-5">
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Phone</p>
                    <a :href="`tel:${phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>
                <div v-if="email" class="flex items-start">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-blue-600" />
                  </div>
                  <div class="ml-5">
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Email</p>
                    <a :href="`mailto:${email}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ email }}</a>
                  </div>
                </div>
                <div class="flex items-start">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-building-2" class="size-6 text-blue-600" />
                  </div>
                  <div class="ml-5">
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Address</p>
                    <p class="text-lg font-medium text-slate-900 leading-snug">{{ address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl shadow-xl border border-slate-200 p-8 sm:p-12">
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg outline-hidden focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all"
                      placeholder="Your name">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg outline-hidden focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all"
                      placeholder="email@example.com">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg outline-hidden focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all"
                    placeholder="+92 XXX XXXXXXX">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required rows="5" maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg outline-hidden focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition-all resize-none"
                    placeholder="Briefly describe your legal matter..."></textarea>
                </div>

                <div class="pt-2">
                  <UButton type="submit" block size="xl" color="blue" variant="solid" :loading="formStatus === 'sending'" 
                    class="rounded-lg font-bold py-4 shadow-lg shadow-blue-900/10">
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Inquiry' }}
                  </UButton>
                  <p class="mt-4 text-xs text-slate-400 text-center">
                    This form will open your default email application with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="mt-6 p-4 bg-green-50 border border-green-200 rounded-lg text-green-700 text-center animate-in fade-in slide-in-from-top-2" aria-live="polite">
                  <p class="font-bold mb-1">Inquiry Prepared!</p>
                  <p class="text-sm">Your email app should have opened. If not, please email us directly at {{ email || 'the provided address' }}.</p>
                </div>
                <div v-if="formError" class="mt-6 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700 text-center" aria-live="polite">
                  {{ formError }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-slate-800">
          <div class="lg:col-span-1">
            <span class="text-xl font-serif font-bold text-white mb-6 block">{{ title }}</span>
            <p class="text-sm leading-relaxed mb-6">
              Expert legal advocates in Lahore, specializing in complex litigation and professional legal services across the Punjab region.
            </p>
            <div class="flex space-x-4">
              <!-- No verified social links, omit -->
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="phone" class="flex items-start">
                <UIcon name="i-lucide-phone" class="size-4 mr-3 shrink-0" />
                {{ phone }}
              </li>
              <li v-if="email" class="flex items-start">
                <UIcon name="i-lucide-mail" class="size-4 mr-3 shrink-0" />
                {{ email }}
              </li>
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-3 shrink-0" />
                {{ address }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Service Area</h4>
            <ul class="space-y-4 text-sm">
              <li>Lahore High Court</li>
              <li>District & Session Courts</li>
              <li>Civil & Consumer Courts</li>
              <li>Banking & Corporate Tribunals</li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <span v-if="b.plus_code">Plus Code: {{ b.plus_code }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone || b.link" class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex gap-4 shadow-2xl animate-in slide-in-from-bottom-full duration-500">
      <UButton v-if="phone" :to="`tel:${phone}`" size="lg" color="blue" variant="solid" block class="grow font-bold py-3">
        Call Now
      </UButton>
      <UButton v-if="b.link" :to="b.link" target="_blank" size="lg" color="slate" variant="outline" block class="grow font-bold py-3">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Serif Font Handling - System fallback for luxury feel */
.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}

/* Scroll Offset for anchors */
.scroll-mt-18 {
  scroll-margin-top: 4.5rem;
}

/* Hide broken images */
img:not([src]), img[src=""] {
  visibility: hidden;
}

/* Accessibility: Focus visible styling */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}
</style>
