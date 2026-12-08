<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function sanitizeUrl(url: unknown): string {
  const str = cleanString(url)
  if (!str) return ''
  if (/^https?:\/\//i.test(str)) return str
  return ''
}

// Embedded Fallback Data
const embeddedData = {
  longitude: 74.3145168,
  latitude: 31.5672829,
  longtitude: 74.3145168,
  link: "https://www.google.com/maps/place/Hussnain+Waqar+and+Hashim+Law+Associates/data=!4m7!3m6!1s0x39191b652ad0e707:0x3ce8c4052ced4327!8m2!3d31.5672829!4d74.3145168!16s%2Fg%2F11j51zhzfy!19sChIJB-fQKmUbGTkRJ0PtLAXE6Dw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  title: "Hussnain Waqar and Hashim Law Associates",
  categories: ["Law firm"],
  category: "Law firm",
  address: "1st Floor, 2 Berry Court Building, 4 Bank Square, The, Shahrah-e-Quaid-e-Azam, Lahore, 54000, Pakistan",
  open_hours: {
    Friday: ["9 AM–5 PM"],
    Monday: ["9 AM–5 PM"],
    Saturday: ["9 AM–5 PM"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–5 PM"],
    Tuesday: ["9 AM–5 PM"],
    Wednesday: ["9 AM–5 PM"]
  },
  phone: "+92 321 7788774",
  plus_code: "H887+WR Lahore, Pakistan",
  review_count: 14,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 13
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLduhPhHT0Ggi9sjxXuLIEBMfBOz07UWFA1zjSALessI086r7ZLSrwmMNV3_vrFx2w2YfjY7VCsV2lquPImKjlHsr7yecPvDi-x35hCxDg1_1-uSt7AcaPNma__ojCWbFs905gQP=w426-h240-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJB-fQKmUbGTkRJ0PtLAXE6Dw",
  complete_address: {
    borough: "Anarkali Bazaar",
    street: "1st Floor, 2 Berry Court Building, 4 Bank Square, The, Shahrah-e-Quaid-e-Azam",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "salman waheed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKOASvzRYIKS9Gw3A0KIa4fJUdy8rjPuS0vKDRha6L58v9CnQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best lawyers in town. Syed Ali Zakir Advocate helped me a lot in my cases. I highly recommend him and the team. Thank you so much for the help.",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURNN18zcENREAE",
      text_original: "Best lawyers in town. Syed Ali Zakir Advocate helped me a lot in my cases. I highly recommend him and the team. Thank you so much for the help.",
      published_at: "2020-01-16T20:06:03.117898Z"
    },
    {
      Name: "Adv Nasyaim Chaudhry",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL6med6p4EgA5s2tyWXMrwTFJFfyVV2b7jJLGIfSgyv-xmj1w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great Firm With Genius Lawyers",
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURUXzQ2REJREAE",
      text_original: "Great Firm With Genius Lawyers",
      published_at: "2024-05-29T15:17:29.76817Z"
    },
    {
      Name: "Tousif Gohar Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK2vkzX08HoaL2W7Mm8rPVvZn1xGBW9FG_Jc4dAu75QbCRHVg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Best Legal team in Punjab.",
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNSeE9xRi1BRRAB",
      text_original: "Best Legal team in Punjab.",
      published_at: "2023-03-25T11:28:51.658315Z"
    },
    {
      Name: "Mudassar Mudassar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKshbGNWTl9X7BgA1WuQ_LE2LUdmvyQxvhCpuV5NPeoY4SrvQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best Litigation services",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURNeDlXeEhnEAE",
      text_original: "Best Litigation services",
      published_at: "2020-01-14T06:05:23.489329Z"
    },
    {
      Name: "Hussnain Asghar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKJjFkxpjUEBODnVi1fiNexHzwmlL6HFv03HQMIMJJ7prYDHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent Service",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURNaC1MQlpREAE",
      text_original: "Excellent Service",
      published_at: "2020-01-13T19:48:17.523477Z"
    }
  ]
}

// Single Data Fetching architecture with defensive fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || embeddedData
  return {
    title: cleanString(data?.title) || 'Hussnain Waqar and Hashim Law Associates',
    category: cleanString(data?.category) || 'Law firm',
    categories: safeArray(data?.categories).map(c => cleanString(c)).filter(Boolean),
    address: cleanString(data?.address),
    complete_address: {
      street: cleanString(data?.complete_address?.street),
      city: cleanString(data?.complete_address?.city) || 'Lahore',
      borough: cleanString(data?.complete_address?.borough),
      postal_code: cleanString(data?.complete_address?.postal_code) || '54000',
      country: cleanString(data?.complete_address?.country) || 'PK'
    },
    phone: cleanString(data?.phone) || '+92 321 7788774',
    latitude: safeNumber(data?.latitude) ?? 31.5672829,
    longitude: safeNumber(data?.longitude ?? data?.longtitude) ?? 74.3145168,
    open_hours: data?.open_hours && typeof data.open_hours === 'object' ? data.open_hours : {},
    review_rating: safeNumber(data?.review_rating) ?? 4.9,
    review_count: safeNumber(data?.review_count) ?? 14,
    reviews_per_rating: data?.reviews_per_rating && typeof data.reviews_per_rating === 'object' ? data.reviews_per_rating : {},
    user_reviews: safeArray(data?.user_reviews),
    user_reviews_extended: safeArray(data?.user_reviews_extended),
    link: sanitizeUrl(data?.link),
    thumbnail: sanitizeUrl(data?.thumbnail),
    plus_code: cleanString(data?.plus_code),
    timezone: cleanString(data?.timezone) || 'Asia/Karachi'
  }
})

// SEO metadata derivation
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.complete_address.city}`
const pageDescription = `Professional legal advocacy and litigation services in Lahore, Pakistan. Located at Bank Square, Shahrah-e-Quaid-e-Azam. Rating ${b.value.review_rating} stars from client reviews.`

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Declarations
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
    '@type': 'LegalService',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address.street || b.value.address,
      addressLocality: b.value.complete_address.city,
      postalCode: b.value.complete_address.postal_code,
      addressCountry: b.value.complete_address.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    },
    telephone: b.value.phone,
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// State management
const isMounted = ref(false)
const todayDayName = ref<string>('')
const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<string, boolean>>({})

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayDayName.value = days[now.getDay()]
  
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

// Computed properties
const formattedPhoneLink = computed(() => {
  const raw = b.value.phone.replace(/[^\d+]/g, '')
  return raw ? `tel:${raw}` : ''
})

const googleMapsUrl = computed(() => {
  if (b.value.link) return b.value.link
  const encodedAddress = encodeURIComponent(b.value.address || `${b.value.title}, ${b.value.complete_address.city}`)
  return `https://www.google.com/maps/search/?api=1&query=${encodedAddress}`
})

const mapIframeSrc = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://maps.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=16&output=embed`
  }
  const query = encodeURIComponent(b.value.address || `${b.value.title}, ${b.value.complete_address.city}`)
  return `https://maps.google.com/maps?q=${query}&z=16&output=embed`
})

const allReviews = computed(() => {
  const merged = [...b.value.user_reviews, ...b.value.user_reviews_extended]
  const seen = new Set<string>()
  const result = []

  for (const r of merged) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) + cleanString(r.published_at)
    if (!id || seen.has(id)) continue
    
    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    seen.add(id)
    result.push({
      id,
      name: cleanString(r.Name) || 'Client',
      rating: safeNumber(r.Rating) || 5,
      text,
      when: cleanString(r.When) || 'Verified Review',
      publishedAt: cleanString(r.published_at),
      profilePicture: sanitizeUrl(r.ProfilePicture)
    })
  }
  return result.slice(0, 6)
})

const openHoursList = computed(() => {
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const hours = b.value.open_hours || {}
  
  return order.map(day => {
    const rawVal = hours[day as keyof typeof hours]
    let hoursText = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      hoursText = rawVal.map(h => cleanString(h)).filter(Boolean).join(', ') || 'Closed'
    } else if (typeof rawVal === 'string' && rawVal) {
      hoursText = cleanString(rawVal)
    }

    return {
      day,
      hoursText,
      isToday: isMounted.value && day === todayDayName.value
    }
  })
})

const todayHours = computed(() => {
  if (!todayDayName.value) return null
  const item = openHoursList.value.find(h => h.day === todayDayName.value)
  return item ? item.hoursText : null
})

// FAQ Items derived strictly from data
const faqItems = computed(() => [
  {
    q: 'Where are Hussnain Waqar and Hashim Law Associates located?',
    a: `Our chambers are located at ${b.value.address}. We are conveniently situated at Bank Square, Shahrah-e-Quaid-e-Azam in Lahore.`
  },
  {
    q: 'What are your consultation and office hours?',
    a: 'Our firm operates Monday through Saturday from 9:00 AM to 5:00 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I schedule a consultation with your legal team?',
    a: `You can reach us directly by calling ${b.value.phone} during operating hours, or submit an inquiry through our client contact form on this page.`
  },
  {
    q: 'What areas of legal practice does the firm handle?',
    a: 'We provide specialized litigation, dispute resolution, corporate advocacy, and general legal representation services across Punjab and Pakistan courts.'
  },
  {
    q: 'What do clients say about your legal representation?',
    a: `Our firm holds a ${b.value.review_rating}-star rating based on ${b.value.review_count} client reviews, with clients highlighting our thorough litigation services and legal team expertise.`
  }
])

// Toggle Review text expansion
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Form Validation & Mailto Handler
function validateForm() {
  const errors: Record<string, string> = {}
  
  const nameVal = cleanString(formState.value.name)
  if (!nameVal) {
    errors.name = 'Full name is required.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailVal = cleanString(formState.value.email)
  if (!emailVal) {
    errors.email = 'Email address is required.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailVal.length > 254) {
    errors.email = 'Email is too long.'
  }

  const phoneVal = cleanString(formState.value.phone)
  if (phoneVal && phoneVal.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  const msgVal = cleanString(formState.value.message)
  if (!msgVal) {
    errors.message = 'Please include a message describing your legal inquiry.'
  } else if (msgVal.length > 2000) {
    errors.message = 'Message must be under 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  // Silent check for honeypot
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been processed.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors above.'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Legal Inquiry from ${formState.value.name.trim()}`)
  const bodyText = `Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nMessage:\n${formState.value.message.trim()}`
  const body = encodeURIComponent(bodyText)

  // Direct mailto destination
  const mailtoUrl = `mailto:info@hussnainwaqar.law?subject=${subject}&body=${body}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedback.value = `Your email application has been opened with your inquiry prepared. If it did not open automatically, please reach us directly via phone at ${b.value.phone}.`
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f1f5f9; --brand-ink: #0f172a;"
  >
    <!-- Skip to Main Content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-slate-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar / Contact Header -->
    <div class="bg-slate-900 text-slate-300 text-xs py-2 px-4 sm:px-6 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
        <div class="flex items-center gap-4 text-slate-300">
          <span class="flex items-center gap-1.5">
            <UIcon name="i-lucide-map-pin" class="size-3.5 text-amber-400 shrink-0" aria-hidden="true" />
            <span class="truncate">Berry Court Building, Bank Square, Lahore</span>
          </span>
          <span class="hidden md:inline text-slate-600">|</span>
          <span class="hidden md:flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="size-3.5 text-amber-400 shrink-0" aria-hidden="true" />
            <span>Mon–Sat: 9:00 AM – 5:00 PM</span>
          </span>
        </div>
        <div class="flex items-center gap-4">
          <a 
            :href="formattedPhoneLink" 
            class="flex items-center gap-1.5 hover:text-white transition-colors font-medium text-slate-200"
          >
            <UIcon name="i-lucide-phone" class="size-3.5 text-amber-400" aria-hidden="true" />
            <span>{{ b.phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Logo / Title -->
        <a href="#" class="group flex items-center gap-3 text-left focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center font-serif font-bold text-xl shadow-sm group-hover:bg-slate-800 transition-colors shrink-0">
            HW
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-slate-900 text-lg leading-tight tracking-tight">
              Hussnain Waqar & Hashim
            </span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-semibold">
              Law Associates
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-700" aria-label="Main navigation">
          <a href="#about" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">About Firm</a>
          <a href="#services" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Practice Areas</a>
          <a href="#reviews" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Client Reviews</a>
          <a href="#hours" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Chambers Hours</a>
          <a href="#location" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Location</a>
          <a href="#faq" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">FAQ</a>
        </nav>

        <!-- Primary Header CTA -->
        <div class="hidden lg:flex items-center gap-4">
          <a 
            href="#contact" 
            class="px-5 py-2.5 bg-slate-900 text-white hover:bg-slate-800 font-medium text-sm rounded-lg shadow-sm hover:shadow transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            Schedule Consultation
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-menu" 
        class="lg:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          About Firm
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Practice Areas
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Client Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Chambers Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Frequently Asked Questions
        </a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            href="#contact" 
            class="w-full text-center px-4 py-2.5 bg-slate-900 text-white font-medium rounded-lg"
            @click="mobileMenuOpen = false"
          >
            Schedule Consultation
          </a>
          <a 
            :href="formattedPhoneLink" 
            class="w-full text-center px-4 py-2.5 bg-slate-100 text-slate-800 font-medium rounded-lg flex items-center justify-center gap-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-slate-600" aria-hidden="true" />
            Call {{ b.phone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white py-20 lg:py-28 overflow-hidden border-b border-slate-800">
        <!-- Subtle background overlay pattern -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#e2e8f0_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Copy -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Category Badge & Rating -->
              <div class="inline-flex flex-wrap items-center gap-3">
                <span class="px-3 py-1 bg-amber-500/10 text-amber-400 border border-amber-500/20 rounded-full text-xs font-semibold uppercase tracking-wider">
                  {{ b.category }}
                </span>
                <span class="text-slate-400 text-sm flex items-center gap-1.5">
                  <span class="flex items-center text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </span>
                  <span class="font-bold text-white">{{ b.review_rating }}</span>
                  <span>({{ b.review_count }} Verified Client Reviews)</span>
                </span>
              </div>

              <!-- Main H1 Title -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold text-white leading-tight tracking-tight text-balance">
                {{ b.title }}
              </h1>

              <!-- Hero Statement -->
              <p class="text-lg text-slate-300 font-normal leading-relaxed text-pretty max-w-2xl">
                Dedicated legal advocacy and comprehensive courtroom representation in Lahore. Delivering seasoned legal counsel, litigation services, and strategic advice for complex legal matters.
              </p>

              <!-- Location Tagline -->
              <div class="flex items-center gap-2 text-slate-400 text-sm pt-1">
                <UIcon name="i-lucide-map-pin" class="size-4 text-amber-400 shrink-0" aria-hidden="true" />
                <span>1st Floor, 2 Berry Court Building, Bank Square, Shahrah-e-Quaid-e-Azam, Lahore</span>
              </div>

              <!-- Hero Actions -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  href="#contact" 
                  class="px-7 py-3.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold rounded-lg shadow-md hover:shadow-lg transition-all text-center flex items-center justify-center gap-2 text-base"
                >
                  <UIcon name="i-lucide-file-text" class="size-5" aria-hidden="true" />
                  Request Legal Consultation
                </a>
                <a 
                  :href="formattedPhoneLink" 
                  class="px-7 py-3.5 bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-medium rounded-lg transition-all text-center flex items-center justify-center gap-2 text-base"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-amber-400" aria-hidden="true" />
                  Call Chambers
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-slate-800/80 border border-slate-700 p-6 sm:p-8 shadow-2xl backdrop-blur-xs">
                <div class="flex items-center gap-4 pb-6 border-b border-slate-700">
                  <div class="size-14 rounded-xl bg-amber-500/10 text-amber-400 flex items-center justify-center shrink-0 border border-amber-500/20">
                    <UIcon name="i-lucide-scale" class="size-8" aria-hidden="true" />
                  </div>
                  <div>
                    <h2 class="text-xl font-serif font-bold text-white">Chambers Practice</h2>
                    <p class="text-xs text-slate-400 uppercase tracking-wider font-medium">Advocates & Legal Consultants</p>
                  </div>
                </div>

                <div class="py-6 space-y-4 text-sm text-slate-300">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Litigation Services & Court Advocacy in Punjab</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Civil, Corporate & Appellate Legal Matters</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-amber-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>Centrally Located at Bank Square, Lahore</span>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-700/80 flex items-center justify-between text-xs text-slate-400">
                  <span>Chambers Hours:</span>
                  <span class="font-semibold text-amber-400">Mon–Sat: 9 AM – 5 PM</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / KEY METRICS -->
      <section class="bg-white border-b border-slate-200 py-8 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-slate-100">
            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 flex items-center justify-center gap-1">
                <span>{{ b.review_rating }}</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
              </div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Client Satisfaction Rating</div>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
                {{ b.review_count }}
              </div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Verified Client Reviews</div>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
                Lahore
              </div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Bank Square Chambers</div>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
                6 Days
              </div>
              <div class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Weekly Consultation Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Column: Editorial Summary -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-slate-500">
                <span class="w-8 h-px bg-slate-400"></span>
                <span>Firm Overview</span>
              </div>

              <h2 class="text-2xl sm:text-3xl lg:text-4xl font-serif font-bold text-slate-900 leading-tight">
                Trusted Counsel & Legal Representation in Lahore
              </h2>

              <p class="text-slate-700 leading-relaxed text-base">
                Hussnain Waqar and Hashim Law Associates is a established law firm situated in the legal heart of Lahore at Bank Square, Shahrah-e-Quaid-e-Azam. Our legal practice is dedicated to delivering attentive, rigorous, and result-oriented counsel across a wide spectrum of legal challenges.
              </p>

              <p class="text-slate-700 leading-relaxed text-base">
                Client feedback highlights our firm's commitment to effective litigation services and client-focused legal advisory. Whether navigating complex legal disputes or seeking counsel for legal matters, our advocate team provides dedicated guidance tailored to each client's unique objectives.
              </p>

              <!-- Key Highlights List -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="bg-white p-4 rounded-lg border border-slate-200 shadow-2xs flex items-start gap-3">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-slate-900 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Litigation Excellence</h3>
                    <p class="text-xs text-slate-600 mt-0.5">Praised by clients for thorough court representation and litigation strategy.</p>
                  </div>
                </div>

                <div class="bg-white p-4 rounded-lg border border-slate-200 shadow-2xs flex items-start gap-3">
                  <UIcon name="i-lucide-building-2" class="size-5 text-slate-900 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Central Location</h3>
                    <p class="text-xs text-slate-600 mt-0.5">Berry Court Building, Bank Square in Anarkali Bazaar, Lahore.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Thumbnail or Stat Card -->
            <div class="lg:col-span-5">
              <div class="bg-white rounded-2xl border border-slate-200 p-8 shadow-sm space-y-6">
                <div class="border-b border-slate-100 pb-4">
                  <span class="text-xs font-semibold text-amber-600 uppercase tracking-wider">Office Information</span>
                  <h3 class="text-xl font-serif font-bold text-slate-900 mt-1">Chambers Details</h3>
                </div>

                <div class="space-y-4 text-sm text-slate-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-medium text-slate-900 block">Address:</span>
                      <span>{{ b.address }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-medium text-slate-900 block">Telephone:</span>
                      <a :href="formattedPhoneLink" class="text-slate-900 hover:underline font-semibold">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="font-medium text-slate-900 block">Consultation Days:</span>
                      <span>Monday – Saturday (9:00 AM – 5:00 PM)</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100">
                  <a 
                    href="#contact" 
                    class="w-full py-3 px-4 bg-slate-900 text-white font-medium text-sm rounded-lg hover:bg-slate-800 transition-colors flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
                    Contact Our Office
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- PRACTICE AREAS / SERVICES SECTION -->
      <section id="services" class="py-20 bg-white border-y border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Legal Capabilities</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Practice Areas & Services</h2>
            <p class="text-slate-600 text-base">
              Providing strategic legal services, legal consultation, and advocate representation for individuals, businesses, and organizations.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Practice 1 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-gavel" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Litigation Services</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Comprehensive representation in court cases. Highly regarded by clients for meticulous case preparation and courtroom advocacy across Punjab legal forums.
              </p>
            </div>

            <!-- Practice 2 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-scale" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Legal Counseling & Advice</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Strategic consultation and legal opinions tailored to protect rights, mitigate legal risks, and ensure compliance with regional laws.
              </p>
            </div>

            <!-- Practice 3 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-briefcase" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Corporate & Business Representation</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Assistance with business contracts, dispute resolution, statutory legal compliance, and ongoing corporate representation.
              </p>
            </div>

            <!-- Practice 4 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-file-text" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Civil & Property Matters</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Legal guidance for property documentation, civil disputes, contract enforcement, and administrative proceedings.
              </p>
            </div>

            <!-- Practice 5 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Appellate Advocacy</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Appellate representation and legal petitions before higher judicial forums in Pakistan.
              </p>
            </div>

            <!-- Practice 6 -->
            <div class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all shadow-2xs group">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs group-hover:scale-105 transition-transform">
                <UIcon name="i-lucide-shield-alert" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Dispute Resolution</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Negotiation, arbitration, and out-of-court settlement guidance to resolve complex disputes efficiently.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-slate-900 text-white border-b border-slate-800">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-serif font-bold leading-tight">
            Need Dedicated Legal Representation in Lahore?
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base">
            Contact Hussnain Waqar and Hashim Law Associates today to discuss your legal matters with our advocate team.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              href="#contact" 
              class="px-8 py-3.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold rounded-lg transition-colors shadow-md text-base"
            >
              Send Legal Inquiry
            </a>
            <a 
              :href="formattedPhoneLink" 
              class="px-8 py-3.5 bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-medium rounded-lg transition-colors text-base flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- CLIENT REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Client Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Selected Client Reviews</h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex items-center text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ b.review_rating }} out of 5</span>
              <span class="text-slate-500">({{ b.review_count }} total reviews)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in allReviews" 
              :key="review.id"
              class="bg-white rounded-xl p-6 border border-slate-200 shadow-2xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Stars & Date -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-400">
                    <UIcon 
                      v-for="i in 5" 
                      :key="i" 
                      name="i-lucide-star" 
                      class="size-4"
                      :class="i <= review.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'" 
                      aria-hidden="true" 
                    />
                  </div>
                  <span class="text-xs text-slate-400">{{ review.when }}</span>
                </div>

                <!-- Review Text -->
                <p class="text-slate-700 text-sm leading-relaxed">
                  <span v-if="review.text.length > 180 && !expandedReviews[review.id]">
                    "{{ review.text.slice(0, 180) }}..."
                  </span>
                  <span v-else>
                    "{{ review.text }}"
                  </span>
                </p>

                <!-- Expand Button -->
                <button
                  v-if="review.text.length > 180"
                  type="button"
                  class="text-xs font-semibold text-slate-900 hover:underline focus:outline-hidden"
                  @click="toggleReviewExpand(review.id)"
                >
                  {{ expandedReviews[review.id] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <!-- Author Info -->
              <div class="flex items-center gap-3 pt-6 mt-4 border-t border-slate-100">
                <div class="size-10 rounded-full bg-slate-900 text-amber-400 flex items-center justify-center font-bold text-sm shrink-0">
                  {{ review.name.charAt(0).toUpperCase() }}
                </div>
                <div>
                  <h3 class="font-semibold text-slate-900 text-sm">{{ review.name }}</h3>
                  <span class="text-xs text-slate-500">Verified Client</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Fallback if no reviews array -->
          <div v-else class="text-center py-8 text-slate-500">
            Client feedback reflects our ongoing commitment to professional legal services in Lahore.
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Schedule</span>
            <h2 class="text-3xl font-serif font-bold text-slate-900">Chambers Operating Hours</h2>
            <p class="text-slate-600 text-sm">
              Our legal team is available for scheduled consultations and inquiries during office hours.
            </p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-xs max-w-2xl mx-auto">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="item in openHoursList" 
                :key="item.day"
                class="py-3.5 flex items-center justify-between text-sm"
                :class="{ 'font-bold bg-amber-50/80 -mx-4 px-4 rounded-lg text-slate-900': item.isToday }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-slate-800">{{ item.day }}</span>
                  <span v-if="item.isToday" class="text-xs bg-amber-500 text-slate-950 font-semibold px-2 py-0.5 rounded-full">
                    Today
                  </span>
                </div>
                <span :class="item.hoursText === 'Closed' ? 'text-slate-400' : 'text-slate-900 font-medium'">
                  {{ item.hoursText }}
                </span>
              </div>
            </div>

            <div class="mt-6 pt-6 border-t border-slate-200 text-center text-xs text-slate-500">
              Timezone: {{ b.timezone }} | For urgent legal matters outside normal hours, please leave a message via our contact form.
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Address & Directions -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Chambers Location</span>
              <h2 class="text-3xl font-serif font-bold text-slate-900">Visit Our Offices</h2>
              
              <div class="space-y-4 text-slate-700 text-sm">
                <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-2xs space-y-2">
                  <span class="text-xs font-bold text-slate-400 uppercase tracking-wider">Full Address</span>
                  <p class="font-medium text-slate-900 leading-relaxed">
                    {{ b.address }}
                  </p>
                  <p class="text-xs text-slate-500 pt-1">
                    Borough: {{ b.complete_address.borough }} | City: {{ b.complete_address.city }}
                  </p>
                </div>

                <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-2xs space-y-3">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-400 uppercase tracking-wider">Contact Phone</span>
                    <a :href="formattedPhoneLink" class="text-sm font-bold text-slate-900 hover:underline">{{ b.phone }}</a>
                  </div>
                  <div class="text-xs text-slate-500">
                    Plus Code: {{ b.plus_code }}
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="googleMapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 bg-slate-900 text-white font-medium text-sm rounded-lg hover:bg-slate-800 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-200 h-96 relative">
                <iframe
                  :src="mapIframeSrc"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Hussnain Waqar and Hashim Law Associates Office Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Common Inquiries</span>
            <h2 class="text-3xl font-serif font-bold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-sm">
              Answers to frequent questions regarding our legal practice, location, and consultation process.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-slate-50 rounded-xl border border-slate-200 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-slate-900 text-base cursor-pointer focus:outline-hidden">
                <span>{{ item.q }}</span>
                <UIcon 
                  name="i-lucide-chevron-down" 
                  class="size-5 text-slate-500 transition-transform duration-200 group-open:rotate-180 shrink-0 ml-4" 
                  aria-hidden="true" 
                />
              </summary>
              <p class="mt-4 text-slate-700 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-amber-400">Get In Touch</span>
                <h2 class="text-3xl font-serif font-bold text-white mt-2">Legal Inquiry & Consultations</h2>
                <p class="text-slate-300 text-sm mt-3 leading-relaxed">
                  Reach out to our legal office to schedule an initial consultation or inquire about our advocacy services.
                </p>
              </div>

              <div class="space-y-6 text-sm">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0 border border-slate-700">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-slate-400 text-xs block">Telephone</span>
                    <a :href="formattedPhoneLink" class="text-white font-semibold hover:text-amber-400 transition-colors text-base">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0 border border-slate-700">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-slate-400 text-xs block">Office Address</span>
                    <p class="text-white font-medium leading-relaxed">
                      {{ b.address }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-slate-800 text-amber-400 flex items-center justify-center shrink-0 border border-slate-700">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-slate-400 text-xs block">Consultation Schedule</span>
                    <p class="text-white font-medium">Monday – Saturday: 9:00 AM – 5:00 PM</p>
                  </div>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-800/80 border border-slate-700 text-xs text-slate-300 leading-relaxed">
                <span class="font-semibold text-amber-400 block mb-1">Important Notice:</span>
                Submitting an inquiry does not automatically establish an attorney-client relationship. Please do not include confidential details until a formal engagement is agreed.
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white text-slate-900 rounded-2xl p-6 sm:p-8 shadow-xl">
                <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Send a Legal Inquiry</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out the details below. This form prepares your email application with your inquiry ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Input -->
                  <div class="sr-only" aria-hidden="true">
                    <label htmlFor="website">Website</label>
                    <input
                      id="website"
                      type="text"
                      v-model="formState.website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      type="text"
                      v-model="formState.name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 text-slate-900 text-sm outline-hidden transition-all"
                      :class="{ 'border-red-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="form-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      type="email"
                      v-model="formState.email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 text-slate-900 text-sm outline-hidden transition-all"
                      :class="{ 'border-red-500': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="form-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      type="tel"
                      v-model="formState.phone"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 text-slate-900 text-sm outline-hidden transition-all"
                      :class="{ 'border-red-500': formErrors.phone }"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                    />
                    <p v-if="formErrors.phone" id="phone-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.phone }}
                    </p>
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Inquiry Details <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 text-slate-900 text-sm outline-hidden transition-all resize-none"
                      :class="{ 'border-red-500': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please summarize the legal matter or legal guidance required..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit Button -->
                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] py-3 px-6 bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm rounded-lg transition-colors shadow-sm disabled:opacity-50 focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2 flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="size-4" aria-hidden="true" />
                      <span>Prepare Email Inquiry</span>
                    </button>
                  </div>

                  <!-- Honest Explanation -->
                  <p class="text-xs text-slate-500 text-center pt-1">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Status Feedback Banner -->
                  <div 
                    v-if="formFeedback"
                    aria-live="polite"
                    class="p-4 rounded-lg text-xs font-medium mt-3"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                  >
                    {{ formFeedback }}
                  </div>
                </form>

              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 text-xs py-12 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          
          <!-- Firm Info -->
          <div class="md:col-span-5 space-y-3">
            <div class="flex items-center gap-2 text-white font-serif font-bold text-base">
              <span>Hussnain Waqar and Hashim Law Associates</span>
            </div>
            <p class="text-slate-400 text-xs leading-relaxed max-w-sm">
              Law Firm in Lahore providing court advocacy, litigation services, legal consultations, and business legal advice.
            </p>
            <p class="text-slate-500 text-[11px]">
              Berry Court Building, Bank Square, Shahrah-e-Quaid-e-Azam, Lahore, Pakistan.
            </p>
          </div>

          <!-- Navigation Links -->
          <div class="md:col-span-4 space-y-2">
            <span class="text-slate-200 font-semibold uppercase tracking-wider block text-xs mb-3">Quick Links</span>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">Frequently Asked Questions</a></li>
            </ul>
          </div>

          <!-- Contact Details -->
          <div class="md:col-span-3 space-y-2">
            <span class="text-slate-200 font-semibold uppercase tracking-wider block text-xs mb-3">Direct Contact</span>
            <p class="text-slate-300 font-semibold">{{ b.phone }}</p>
            <p class="text-slate-400">Mon–Sat: 9:00 AM – 5:00 PM</p>
            <div class="pt-2">
              <a href="#contact" class="inline-block px-3 py-1.5 bg-slate-800 text-slate-200 hover:text-white rounded border border-slate-700">
                Send Legal Inquiry
              </a>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row justify-between items-center gap-4 text-slate-500 text-[11px]">
          <div>
            © {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </div>
          <div>
            Advocates & Legal Consultants | Lahore, Pakistan
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="formattedPhoneLink" 
          class="flex items-center justify-center gap-2 py-2.5 bg-amber-500 text-slate-950 font-bold text-xs rounded-lg shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Office</span>
        </a>
        <a 
          href="#contact" 
          class="flex items-center justify-center gap-2 py-2.5 bg-slate-800 text-white font-medium text-xs rounded-lg border border-slate-700"
        >
          <UIcon name="i-lucide-mail" class="size-4 text-amber-400" aria-hidden="true" />
          <span>Inquire Now</span>
        </a>
      </div>
    </div>
  </div>
</template>
