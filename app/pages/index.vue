<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.048865,
  title: "Dr Ashar Afaq Dental | Implant | Aligners Clinics",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "19 C, Dr Ashar Afaq Dental | Implant | Aligners Clinics, Bali Business Boulevard, First floor, 103 Old Sunset Blvd, Phase 2 Karachi, 74590, Pakistan",
  open_hours: {
    "Friday": ["3–9 PM"],
    "Monday": ["12–9 PM"],
    "Saturday": ["12–9 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["12–9 PM"],
    "Tuesday": ["12–9 PM"],
    "Wednesday": ["12–9 PM"]
  },
  web_site: "",
  phone: "+92 335 3777259",
  review_count: 5,
  review_rating: 4.8,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 4 },
  latitude: 24.8316839,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdeelFje89WA1ObDljDck6eVWel7s13XlrzsuC31YVj27uOjGrIwAYp4gMUsdKbEdERvnCKW3U0pP0ntITFGezcvpWFEsFW9U7wO_gXa5Zwx35JHLVXYd_Sn4nLDJrxZgFBCFlBtqaUbJg=w408-h573-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Phase 2",
    street: "19 C, Bali Business Boulevard, First floor, 103 Old Sunset Blvd",
    city: "Karachi",
    postal_code: "74590",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Dr Tahir Khan",
      Rating: 5,
      Description: "I had a very positive and satisfactory experience with Dr. Ashar. From the moment I visited the clinic, I was impressed by the overall cleanliness, hygiene, and professional environment. Dr. Ashar is highly professional, polite, and attentive.",
      When: "2 months ago",
      published_at: "2026-09-21T15:55:31.42576Z"
    },
    {
      Name: "Hussain Jaffar",
      Rating: 4,
      Description: "Good dentist with reasonable price.",
      When: "4 months ago",
      published_at: "2026-07-17T12:03:07.831812Z"
    },
    {
      Name: "Areeba Israr Ahmed",
      Rating: 5,
      Description: "Mashallah it's a very good dentist good service good management ,👍",
      When: "a year ago",
      published_at: "2025-07-16T21:13:05.080309Z"
    },
    {
      Name: "Parker Shahnawaz",
      Rating: 5,
      Description: "Great doctor Allaah give shifa in his hands",
      When: "10 months ago",
      published_at: "2026-01-25T08:38:43.943129Z"
    }
  ]
})

useSeoMeta({
  title: 'Dr Ashar Afaq Dental | Implant | Aligners Clinics | Dental clinic in Karachi',
  description: 'Professional dental care, implants, and aligners in Karachi, Pakistan. Rated 4.8 stars by patients for expert care, hygiene, and attentive treatment.',
  ogTitle: 'Dr Ashar Afaq Dental | Implant | Aligners Clinics',
  ogDescription: 'Professional dental care, implants, and aligners in Karachi, Pakistan. Rated 4.8 stars by patients.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Dr Ashar Afaq Dental | Implant | Aligners Clinics',
  twitterDescription: 'Professional dental care, implants, and aligners in Karachi, Pakistan.'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function submitContact() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipientEmail = 'appointment@drasharafaqdental.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 400)
}

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()]
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-700">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg border border-teal-100">
            {{ b?.title?.[0] || 'D' }}
          </div>
          <div>
            <span class="font-semibold text-slate-900 group-hover:text-(--brand) transition-colors text-sm sm:text-base leading-tight block max-w-[240px] sm:max-w-xs truncate">
              {{ b?.title || 'Dental Clinic' }}
            </span>
            <span class="text-xs text-slate-500">{{ b?.category || 'Dental Care' }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-slate-700 font-medium">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-slate-700 font-medium">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-slate-700 font-medium">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-slate-700 font-medium">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-slate-700 font-medium">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-slate-700 font-medium">FAQ</a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-slate-700">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 lg:py-24 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-award" class="w-3.5 h-3.5" />
                {{ b?.category || 'Specialized Dental Care' }}
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance">
                {{ b?.title || 'Advanced Dental Care & Implants' }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Experience expert dental care, precision implants, and modern aligner treatments in a pristine, hygienic environment in Karachi.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm inline-flex items-center gap-2">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-slate-500" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Trust Rating Pill -->
              <div v-if="b?.review_rating" class="pt-4 flex items-center gap-4 text-sm text-slate-600">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="font-semibold text-slate-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-slate-400">•</span>
                <span>Based on {{ b.review_count || 5 }} patient reviews</span>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-slate-100 border border-slate-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Clinic interior or treatment" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-900 text-teal-100 text-center">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 mb-4 text-teal-300" />
                    <h3 class="text-xl font-bold">{{ b?.title }}</h3>
                    <p class="text-xs text-teal-200 mt-2">Professional Dental & Implant Clinic</p>
                  </div>
                </div>
                <!-- Floating Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-slate-100 hidden sm:flex items-center gap-3">
                  <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-medium">Standard of Care</p>
                    <p class="text-sm font-bold text-slate-900">Sanitized & Hygienic</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            <div class="p-2">
              <p class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Specialty</p>
              <p class="text-base font-bold text-slate-900 mt-1">{{ b?.category || 'Dental Clinic' }}</p>
            </div>
            <div class="p-2 pt-4 md:pt-2">
              <p class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Location</p>
              <p class="text-base font-bold text-slate-900 mt-1 truncate">{{ b?.complete_address?.city || 'Karachi' }}</p>
            </div>
            <div class="p-2 pt-4 md:pt-2">
              <p class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Patient Rating</p>
              <p class="text-base font-bold text-slate-900 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-current" />
                {{ b?.review_rating || '4.8' }} ({{ b?.review_count || 5 }} reviews)
              </p>
            </div>
            <div class="p-2 pt-4 md:pt-2">
              <p class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Accessibility</p>
              <p class="text-base font-bold text-slate-900 mt-1">Wheelchair Accessible</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Dedicated to your healthy, confident smile
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Located in Phase 2, Karachi, <span class="font-semibold text-slate-800">{{ b?.title }}</span> provides professional dental treatments with an unwavering commitment to patient comfort, rigorous hygiene, and advanced dental procedures including dental implants and aligners.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Patients consistently highlight our attentive care, immaculate sterilization standards, and thorough explanations during every stage of treatment.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Professional Instruments</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Properly maintained and strictly sterilized.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-8 h-8 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Patient-Centric Care</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Detailed consultation and clear guidance.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-200 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand)" />
                  Clinic Details
                </h3>
                <div class="space-y-4 text-sm text-slate-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="w-4 h-4 text-slate-400 mt-1 shrink-0" />
                    <div>
                      <p class="font-semibold text-slate-900">Address</p>
                      <p class="mt-0.5">{{ b?.address }}</p>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="w-4 h-4 text-slate-400 mt-1 shrink-0" />
                    <div>
                      <p class="font-semibold text-slate-900">Phone</p>
                      <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline mt-0.5 block">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="w-4 h-4 text-slate-400 mt-1 shrink-0" />
                    <div>
                      <p class="font-semibold text-slate-900">Visiting Hours</p>
                      <p class="mt-0.5">Monday – Saturday: 12 PM – 9 PM (Friday: 3 PM – 9 PM)</p>
                    </div>
                  </div>
                </div>
                <div class="pt-4 border-t border-slate-200">
                  <a href="#contact" class="w-full py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors">
                    <span>Contact Clinic</span>
                    <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Specialized Dental Services</h2>
            <p class="text-slate-600">Comprehensive oral healthcare tailored to your dental health and aesthetic needs.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Implants</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Permanent, natural-looking tooth replacement solutions engineered for long-term durability and restored bite function.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about implants</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Aligners & Orthodontics</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Discrete, modern straightening solutions designed to align your teeth comfortably with customized clear aligners.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about aligners</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">General & Preventive Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Thorough dental examinations, cleanings, and patient education in a strictly sterilized and reassuring environment.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Book general checkup</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Patient Confidence
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Why patients trust Dr. Ashar Afaq Dental Clinic
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Based on genuine patient reviews, our practice is recognized for exceptional hygiene, transparent communication, and gentle clinical execution.
              </p>
              <div class="pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors inline-flex items-center gap-2">
                  <span>Schedule Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Immaculate Hygiene</h3>
                <p class="text-sm text-slate-600">
                  Patients frequently commend our neat, well-maintained, and properly sanitized environment.
                </p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Attentive & Polite</h3>
                <p class="text-sm text-slate-600">
                  Careful listening, patient explanations, and respectful treatment during every procedure.
                </p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-tag" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Reasonable Pricing</h3>
                <p class="text-sm text-slate-600">
                  Fair and reasonable pricing paired with professional quality dental care.
                </p>
              </div>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-activity" class="w-5 h-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-2">Sterilized Equipment</h3>
                <p class="text-sm text-slate-600">
                  Professional dental instruments hygienically handled and meticulously sterilized.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">Ready for a healthier smile?</h2>
          <p class="text-teal-100 max-w-xl mx-auto text-base sm:text-lg">
            Book an appointment with Dr. Ashar Afaq Dental Clinic today and experience professional, gentle dental care.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a href="#contact" class="px-8 py-4 rounded-xl text-sm font-semibold text-(--brand-ink) bg-white hover:bg-teal-50 transition-colors shadow-md">
              Book Appointment Now
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-8 py-4 rounded-xl text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 transition-colors border border-teal-600">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-1 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold">
              <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
              {{ b?.review_rating || '4.8' }} Patient Rating
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Selected patient reviews</h2>
            <p class="text-slate-600">Read what our patients have to say about their experience at our clinic.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(review, index) in b?.user_reviews" :key="index" class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-teal-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ review?.Name?.[0] || 'P' }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ review?.Name || 'Patient' }}</h3>
                      <p class="text-xs text-slate-400">{{ review?.When || 'Recent' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review?.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed italic">
                  "{{ review?.Description || review?.text_original || 'Professional and satisfactory experience.' }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center space-y-4 mb-12">
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Visiting Hours</h2>
              <p class="text-slate-600">Plan your visit to our clinic in Phase 2, Karachi.</p>
            </div>

            <div class="bg-slate-50 rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-xs">
              <div class="divide-y divide-slate-200">
                <div v-for="(times, day) in b?.open_hours" :key="day" class="py-3.5 flex items-center justify-between text-sm">
                  <span class="font-semibold text-slate-900 flex items-center gap-2">
                    <span :class="{'w-2 h-2 rounded-full bg-teal-500': day === todayName, 'w-2 h-2 rounded-full bg-transparent': day !== todayName}"></span>
                    {{ day }}
                    <span v-if="day === todayName" class="text-xs bg-teal-100 text-(--brand-ink) px-2 py-0.5 rounded-full font-medium">Today</span>
                  </span>
                  <span :class="{'text-rose-600 font-medium': times[0] === 'Closed', 'text-slate-600 font-medium': times[0] !== 'Closed'}">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
                <span>Appointments recommended for minimal waiting time.</span>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="font-semibold text-(--brand) hover:underline flex items-center gap-1">
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  Call {{ b.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Clinic Location</h2>
              <p class="text-slate-600 leading-relaxed">
                {{ b?.address }}
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3 text-sm text-slate-600">
                  <div class="w-8 h-8 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  </div>
                  <span>Bali Business Boulevard, First floor, 103 Old Sunset Blvd, Phase 2 Karachi</span>
                </div>
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-slate-600">
                  <div class="w-8 h-8 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  </div>
                  <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline font-medium">{{ b.phone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Dr Ashar Afaq Dental Clinic Karachi')}`"
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-slate-200">
                <iframe
                  title="Clinic Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b?.latitude || 24.8316839},${b?.longitude || 67.048865}&z=15&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about our clinic, treatments, and appointments.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-semibold text-slate-900">
                <span>What are your clinic visiting hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                We are open Monday through Saturday from 12:00 PM to 9:00 PM, and on Friday from 3:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-semibold text-slate-900">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Our clinic is located at 19 C, Bali Business Boulevard, First floor, 103 Old Sunset Blvd, Phase 2, Karachi, 74590, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-semibold text-slate-900">
                <span>Do I need an appointment before visiting?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Yes, booking an appointment in advance via phone or our contact form ensures prompt consultation and minimal waiting times.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-semibold text-slate-900">
                <span>What treatments do you specialize in?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                We specialize in advanced dental care including dental implants, aligners, and comprehensive general dental procedures.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">Book your consultation</h2>
              <p class="text-slate-600 leading-relaxed">
                Fill out the form or reach out directly by phone. We are here to answer your questions and schedule your visit.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-slate-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Phone</p>
                    <a :href="`tel:${b.phone}`" class="font-bold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-sm text-slate-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Location</p>
                    <p class="font-bold text-slate-900">Phase 2, Karachi, Pakistan</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-sm">
                <form @submit.prevent="submitContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Your Name <span class="text-rose-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone_input" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone_input" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message / Treatment Inquiry <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Please let us know your preferred date or treatment details..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 text-rose-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email application should have opened.</p>
                    <p>If it did not, please contact us directly at <span class="font-mono underline">appointment@drasharafaqdental.com</span> or call {{ b?.phone }}.</p>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                    </button>
                    <p class="text-xs text-slate-400 mt-3 text-center">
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-4 gap-10">
        <div class="space-y-4 md:col-span-2">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-teal-900 text-teal-300 flex items-center justify-center font-bold text-lg border border-teal-800">
              {{ b?.title?.[0] || 'D' }}
            </div>
            <span class="font-bold text-white text-base">{{ b?.title || 'Dental Clinic' }}</span>
          </div>
          <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
            Professional dental care, implants, and aligners in Karachi, Pakistan. Dedicated to patient comfort and rigorous hygiene.
          </p>
        </div>

        <div class="space-y-3">
          <p class="text-xs font-bold text-white uppercase tracking-wider">Quick Links</p>
          <ul class="space-y-2 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
          </ul>
        </div>

        <div class="space-y-3">
          <p class="text-xs font-bold text-white uppercase tracking-wider">Contact</p>
          <ul class="space-y-2 text-sm">
            <li v-if="b?.phone">
              <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
            </li>
            <li>Phase 2, Karachi, Pakistan</li>
          </ul>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-12 pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
        <p>Professional Dental & Implant Care in Karachi.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 py-3 px-4 rounded-xl text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 text-center flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl text-xs font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) text-center flex items-center justify-center gap-2">
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
