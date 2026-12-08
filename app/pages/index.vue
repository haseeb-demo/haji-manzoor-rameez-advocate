<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * Haji Manzoor & Rameez Advocate - Landing Page
 * Nuxt 4 Single File Component
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback data from prompt for SSR/Initial Load
const staticData = {
  "longitude": 74.3927094,
  "latitude": 31.572862599999997,
  "title": "Haji Manzoor & Rameez Advocate",
  "category": "Law firm",
  "categories": ["Law firm"],
  "address": "17 Faisal park main road, opp. to rehmania mosque, Nabi Pura, Lahore, 54000, Pakistan",
  "phone": "+92 323 4209627",
  "review_count": 1,
  "review_rating": 5,
  "timezone": "Asia/Karachi",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLffwvDbHZZZjZezFRTYHGUVmeXhcBV5Yie1Ik-P7WMdTSRCAjuyel9VUm_z6lmQEfDi1zWIxzVVk8PNlYW4Gq3_TGKChvkCtap2hnfTy4ReZf0LMjy74XsYhuPsTp23VUJT-Zd9GA=w408-h725-k-no",
  "open_hours": {
    "Friday": ["9 AM–9 PM"],
    "Monday": ["9 AM–9 PM"],
    "Saturday": ["9 AM–9 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["9 AM–9 PM"],
    "Tuesday": ["9 AM–9 PM"],
    "Wednesday": ["9 AM–9 PM"]
  },
  "user_reviews": [
    {
      "Name": "yahya donom",
      "Rating": 5,
      "text_original": "Very old and trust able person",
      "published_at": "2023-08-08T15:31:04.866146Z"
    }
  ],
  "complete_address": {
    "borough": "Nabi Pura",
    "street": "17 Faisal park main road, opp. to rehmania mosque",
    "city": "Lahore",
    "postal_code": "54000",
    "country": "PK"
  }
}

const b = computed(() => live.value || staticData)

// SEO Metadata
const businessTitle = computed(() => b.value?.title || 'Haji Manzoor & Rameez Advocate')
const businessCategory = computed(() => b.value?.category || 'Law firm')
const businessLocation = computed(() => b.value?.complete_address?.city || 'Lahore')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessLocation.value}`,
  description: `Professional legal services provided by ${businessTitle.value} in ${businessLocation.value}. Trusted advocate for legal representation and consultation.`,
  ogTitle: `${businessTitle.value} - Legal Experts in Lahore`,
  ogDescription: `Dedicated legal support and advocacy in Lahore. Contact Haji Manzoor & Rameez Advocate for professional legal guidance.`,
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// State Management
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const now = new Date(new Date().toLocaleString('en-US', { timeZone: tz }))
    todayDay.value = days[now.getDay()]
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

// Helpers
const cleanString = (val: any): string => (typeof val === 'string' ? val.trim() : '')
const formatPhone = (val: any) => cleanString(val)
const formatPrice = (val: any) => cleanString(val)

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps?q=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  return ''
})

// Form Handling
const handleContactSubmit = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = "Your message has been prepared."
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    formMessage.value = "Please fill in all required fields."
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'advocate@example.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
    formMessage.value = "Your email application should have opened. If not, please contact us directly."
  }, 500)
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

// Service definitions based on category
const legalServices = [
  { title: 'Legal Consultation', desc: 'Expert legal advice tailored to your specific situation and needs.' },
  { title: 'Civil Litigation', desc: 'Professional representation in civil disputes and courtroom proceedings.' },
  { title: 'Criminal Defense', desc: 'Dedicated advocacy and legal defense services for criminal matters.' },
  { title: 'Legal Documentation', desc: 'Precise drafting and review of legal documents, contracts, and deeds.' }
]

const faqs = [
  { q: 'What are your office hours?', a: 'Our office is open Monday through Saturday from 9:00 AM to 9:00 PM. We are closed on Sundays.' },
  { q: 'Where is your law firm located?', a: 'We are located at 17 Faisal park main road, Nabi Pura, Lahore, Pakistan, conveniently situated opposite Rehmania Mosque.' },
  { q: 'How can I schedule a consultation?', a: 'You can contact us via phone at ' + b.value?.phone + ' or use our contact form to send an enquiry.' },
  { q: 'Do you offer online consultations?', a: 'Please contact our office directly to discuss available consultation methods including in-person and remote options.' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-900 scroll-smooth"
       :style="{
         '--brand': '#1e3a8a',
         '--brand-dark': '#172554',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e3a8a'
       }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <div class="flex-shrink-0">
            <a href="#" class="text-xl sm:text-2xl font-bold text-(--brand-ink) tracking-tight">
              {{ b?.title || 'Manzoor & Rameez' }}
            </a>
          </div>
          
          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
            <UButton :to="'tel:' + b?.phone" color="primary" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-2 rounded-lg">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button @click="toggleMenu" 
                    class="p-2 text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-none"
                    :aria-expanded="isMenuOpen"
                    aria-label="Toggle navigation menu">
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-150 ease-out"
                  enter-from-class="opacity-0 -translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-100 ease-in"
                  leave-from-class="opacity-100 translate-y-0"
                  leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-200 shadow-xl py-6 px-4">
          <nav class="flex flex-col space-y-4">
            <a href="#about" @click="closeMenu" class="text-lg font-medium text-slate-700">About</a>
            <a href="#services" @click="closeMenu" class="text-lg font-medium text-slate-700">Services</a>
            <a href="#reviews" @click="closeMenu" class="text-lg font-medium text-slate-700">Reviews</a>
            <a href="#contact" @click="closeMenu" class="text-lg font-medium text-slate-700">Contact</a>
            <UButton :to="'tel:' + b?.phone" block class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3 rounded-lg">
              Call Us
            </UButton>
          </nav>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 py-20 lg:py-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge color="primary" variant="soft" class="mb-4 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 font-semibold rounded-full uppercase tracking-wider text-xs">
                {{ b?.category || 'Law Firm' }} in {{ b?.complete_address?.city || 'Lahore' }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                {{ b?.title }}
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
                Dedicated legal advocacy and representation. With years of experience serving the community of Lahore, we provide trusted legal guidance across multiple practice areas.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="'tel:' + b?.phone" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg shadow-blue-900/10 transition-all hover:scale-105">
                  Request Consultation
                </UButton>
                <UButton href="#services" size="xl" variant="outline" class="border-slate-300 text-slate-700 hover:bg-slate-100 px-8 py-4 rounded-xl transition-all">
                  Our Services
                </UButton>
              </div>
              
              <!-- Review Badge -->
              <div v-if="b?.review_count" class="mt-10 flex items-center gap-3">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-slate-600 font-medium">
                  {{ b?.review_rating }} / 5 stars based on trusted feedback
                </span>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="hidden lg:block relative">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl bg-slate-200">
                <img v-if="b?.thumbnail" 
                     :src="b.thumbnail" 
                     :alt="b?.title" 
                     class="w-full h-full object-cover" 
                     loading="eager"
                     fetchpriority="high"
                     referrerpolicy="no-referrer" />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-slate-100 to-slate-200">
                  <UIcon name="i-lucide-scale" class="size-32 text-slate-300" />
                </div>
              </div>
              <!-- Decorative Elements -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100">
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Established Firm</p>
                    <p class="text-xs text-slate-500">Trusted in Lahore</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || '5.0' }}</p>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wide mt-1">Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Lahore</p>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wide mt-1">Location</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Legal</p>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wide mt-1">Expertise</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Mon-Sat</p>
              <p class="text-sm text-slate-500 font-medium uppercase tracking-wide mt-1">Opening Days</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8">Trusted Legal Counsel in Lahore</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Located in Nabi Pura, {{ b?.title }} is a well-established law firm dedicated to providing professional and ethical legal representation. We pride ourselves on our deep understanding of the local legal landscape and our commitment to our clients.
                </p>
                <p>
                  As noted by our clients, we are recognized for being highly reliable and experienced advocates. Whether you are seeking assistance with civil matters, criminal defense, or legal documentation, our firm offers a steady hand and expert guidance.
                </p>
                <div class="pt-4 grid sm:grid-cols-2 gap-4">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                    <span class="font-medium text-slate-900">Proven Expertise</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                    <span class="font-medium text-slate-900">Ethical Practice</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                    <span class="font-medium text-slate-900">Client Focused</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                    <span class="font-medium text-slate-900">Accessible Counsel</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <div class="relative bg-(--brand-soft) rounded-3xl p-8 aspect-video flex items-center justify-center overflow-hidden">
                <UIcon name="i-lucide-balance" class="size-48 text-white absolute -bottom-10 -right-10 opacity-20" />
                <div class="relative z-10 text-center max-w-sm">
                  <UIcon name="i-lucide-quote" class="size-12 text-(--brand-ink) mx-auto mb-6 opacity-40" />
                  <p class="text-xl italic font-medium text-slate-800 mb-4">
                    "Very old and trust able person"
                  </p>
                  <p class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest">— Verified Client Feedback</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Our Legal Services</h2>
            <p class="text-lg text-slate-600">
              We provide a comprehensive range of legal services to meet the diverse needs of individuals and businesses in Lahore.
            </p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in legalServices" :key="service.title" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="service.title === 'Civil Litigation' ? 'i-lucide-gavel' : 
                             service.title === 'Criminal Defense' ? 'i-lucide-shield-check' : 
                             service.title === 'Legal Documentation' ? 'i-lucide-file-text' : 'i-lucide-book-open'" 
                       class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">
                {{ service.desc }}
              </p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <p class="text-slate-500 italic mb-8">Not sure which service you need? Contact us for a preliminary discussion.</p>
            <UButton href="#contact" variant="outline" class="border-(--brand) text-(--brand-ink) hover:bg-(--brand-soft) px-10 py-3 rounded-lg font-bold">
              Inquire About Services
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Trusted by Our Community</h2>
              <p class="text-lg text-slate-600">
                We take pride in our reputation for reliability and legal excellence. Here's what our clients have to say about their experience with our firm.
              </p>
            </div>
            <div v-if="b?.review_count" class="bg-slate-50 p-6 rounded-2xl border border-slate-100 shrink-0">
              <div class="flex items-center gap-4">
                <p class="text-4xl font-black text-slate-900">{{ b.review_rating }}</p>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <p class="text-sm font-medium text-slate-500 mt-1">{{ b.review_count }} Trusted Review</p>
                </div>
              </div>
            </div>
          </div>

          <div v-if="b?.user_reviews?.length" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.user_reviews.slice(0, 6)" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div v-else class="size-12 rounded-full bg-slate-100 flex items-center justify-center font-bold text-slate-400">
                  {{ review.Name?.charAt(0) || 'U' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous' }}</p>
                  <p class="text-xs text-slate-400">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in Math.floor(review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic flex-grow">
                "{{ review.text_original || review.Description || 'Excellent professional service.' }}"
              </blockquote>
            </div>
          </div>
          
          <div v-else class="text-center py-12 bg-slate-50 rounded-2xl border border-dashed border-slate-200">
            <p class="text-slate-500">Reviews available soon. We strive for excellence in every case.</p>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Map & Address -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Office</h2>
              <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 mb-8">
                <div class="flex items-start gap-4 mb-6">
                  <div class="size-10 rounded-lg bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Our Address</p>
                    <p class="text-slate-600">{{ b?.address }}</p>
                    <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="inline-block mt-3 text-sm font-bold text-(--brand-ink) hover:underline">
                      Get Directions on Google Maps
                    </a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Phone</p>
                    <a :href="'tel:' + b?.phone" class="text-slate-600 hover:text-(--brand-ink)">{{ b?.phone }}</a>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="mapEmbedUrl" class="aspect-video w-full rounded-3xl overflow-hidden shadow-sm bg-slate-200 border border-slate-100">
                <iframe :src="mapEmbedUrl" 
                        class="w-full h-full border-0" 
                        allowfullscreen="" 
                        loading="lazy" 
                        referrerpolicy="no-referrer-when-downgrade"></iframe>
              </div>
            </div>

            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Operating Hours</h2>
              <div class="bg-white rounded-3xl shadow-sm border border-slate-100 overflow-hidden">
                <div class="p-8 border-b border-slate-100 bg-slate-50/50">
                  <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Weekly Schedule</p>
                  <p class="text-slate-600">Our office is available for consultations during the following hours.</p>
                </div>
                <div class="p-8">
                  <div class="space-y-4">
                    <div v-for="(hours, day) in b?.open_hours" :key="day" 
                         class="flex justify-between items-center py-1"
                         :class="{'opacity-100 font-bold text-(--brand-ink)': todayDay === day, 'opacity-70': todayDay !== day}">
                      <div class="flex items-center gap-3">
                        <UIcon v-if="todayDay === day" name="i-lucide-clock" class="size-4" />
                        <span>{{ day }}</span>
                      </div>
                      <span>{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                    </div>
                  </div>
                  <div class="mt-8 pt-8 border-t border-slate-100">
                    <div class="flex items-center gap-4 text-sm text-slate-500 bg-amber-50 p-4 rounded-xl text-amber-800">
                      <UIcon name="i-lucide-info" class="size-5" />
                      <p>Hours may vary on public holidays. Please call ahead to confirm availability.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-6">Frequently Asked Questions</h2>
            <p class="text-lg text-slate-600">Quick answers to common questions about our legal firm and services.</p>
          </div>
          
          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold text-slate-900 hover:bg-slate-50 transition-colors">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[2.5rem] overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <!-- Contact Info -->
              <div class="p-12 lg:p-20 text-white flex flex-col justify-center">
                <h2 class="text-4xl font-bold mb-8">Let's Discuss Your Case</h2>
                <p class="text-xl text-slate-400 mb-12 leading-relaxed">
                  Have a legal question or need representation? Reach out to our firm today. We offer professional consultation to understand your needs.
                </p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Call Us Directly</p>
                      <a :href="'tel:' + b?.phone" class="text-2xl font-bold hover:text-blue-400 transition-colors">{{ b?.phone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Email Our Office</p>
                      <p class="text-2xl font-bold">{{ b?.emails?.[0] || 'info@advocate.com' }}</p>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-building-2" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Visit Lahore Office</p>
                      <p class="text-lg text-slate-300">{{ b?.address }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white p-12 lg:p-20">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="contactForm.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                    <input id="name" v-model="contactForm.name" type="text" required maxlength="100"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all"
                           placeholder="Your name" />
                  </div>
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                      <input id="email" v-model="contactForm.email" type="email" required maxlength="254"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all"
                             placeholder="email@example.com" />
                    </div>
                    <div>
                      <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                      <input id="phone" v-model="contactForm.phone" type="tel" maxlength="30"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all"
                             placeholder="+92 ..." />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help? *</label>
                    <textarea id="message" v-model="contactForm.message" required maxlength="2000" rows="5"
                              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-none transition-all resize-none"
                              placeholder="Describe your legal enquiry..."></textarea>
                  </div>

                  <div v-if="formStatus === 'success' || formStatus === 'error'" 
                       :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border-emerald-100' : 'bg-rose-50 text-rose-800 border-rose-100'"
                       class="p-4 rounded-xl border text-sm font-medium animate-in fade-in slide-in-from-top-1"
                       aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <p class="text-xs text-slate-400 italic">
                    This form will open your email application with your message ready to send.
                  </p>

                  <button type="submit" 
                          :disabled="formStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-blue-900/10 transition-all disabled:opacity-50">
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-28 md:pb-20 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <a href="#" class="text-2xl font-bold text-(--brand-ink) mb-6 inline-block">
              {{ b?.title }}
            </a>
            <p class="text-slate-500 max-w-sm text-pretty leading-relaxed mb-8">
              A trusted law firm in Lahore, Pakistan, committed to legal excellence and ethical representation. We serve our community with dedication and professional expertise.
            </p>
            <div class="flex gap-4">
              <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-slate-200 flex items-center justify-center text-slate-600 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a :href="'tel:' + b?.phone" class="size-10 rounded-full bg-slate-200 flex items-center justify-center text-slate-600 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <p class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Explore</p>
            <nav class="flex flex-col space-y-4">
              <a href="#about" class="text-slate-500 hover:text-(--brand-ink)">About Our Firm</a>
              <a href="#services" class="text-slate-500 hover:text-(--brand-ink)">Legal Services</a>
              <a href="#reviews" class="text-slate-500 hover:text-(--brand-ink)">Client Reviews</a>
              <a href="#location" class="text-slate-500 hover:text-(--brand-ink)">Office Location</a>
            </nav>
          </div>

          <div>
            <p class="font-bold text-slate-900 uppercase tracking-widest text-xs mb-6">Contact</p>
            <div class="space-y-4">
              <p class="text-slate-500 flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-1" />
                {{ b?.address }}
              </p>
              <p class="text-slate-500 flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ b?.phone }}
              </p>
              <p class="text-slate-500 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0" />
                Mon – Sat: 9 AM – 9 PM
              </p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</p>
          <div class="flex gap-6">
            <span class="hover:text-slate-600 cursor-default">Professional Legal Services</span>
            <span class="hover:text-slate-600 cursor-default">Lahore, PK</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/80 backdrop-blur-md border-t border-slate-200 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton :to="'tel:' + b?.phone" size="lg" block class="bg-(--brand) text-white font-bold h-12">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call
        </UButton>
        <UButton :href="googleMapsUrl" target="_blank" size="lg" block variant="outline" class="border-(--brand) text-(--brand-ink) font-bold h-12">
          <UIcon name="i-lucide-map-pin" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-up {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

.animate-slide-up {
  animation: slide-up 0.6s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  .animate-fade-in, .animate-slide-up {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>
