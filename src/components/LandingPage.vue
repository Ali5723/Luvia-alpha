<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";

import {
  ArrowRight,
  Play,
  Sparkles,
  Cpu,
  Terminal,
  ShieldCheck,
  Layers,
  Star,
  ChevronDown,
  ChevronUp,
  Tag,
  PhoneCall,
} from "lucide-vue-next";

import type { Course, FAQ, Testimonial, PlatformSettings } from "../types";

import { dbService } from "../lib/db";

interface Props {
  onSelectCourse: (courseId: string) => void;
  onStartLearning: () => void;
}

const props = defineProps<Props>();

// -------------------------
// State
// -------------------------

const courses = ref<Course[]>([]);
const faqs = ref<FAQ[]>([]);
const testimonials = ref<Testimonial[]>([]);
const platformSettings = ref<PlatformSettings | null>(null);

const activeFaq = ref<string | null>(null);
const hoveredCourseId = ref<string | null>(null);

// Voucher simulator

const vCode = ref("");
const couponFeedback = ref("");
const discountPercent = ref<number | null>(null);

// -------------------------
// Load landing data
// -------------------------

const loadLandingData = async () => {
  try {
    const [liveCourses, liveFaqs, liveTestimonials, liveSettings] =
      await Promise.all([
        dbService.getCourses(),
        dbService.getFaqs(),
        dbService.getTestimonials(),
        dbService.getSettings(),
      ]);

    courses.value = liveCourses;
    faqs.value = liveFaqs;
    testimonials.value = liveTestimonials;
    platformSettings.value = liveSettings;
  } catch (err) {
    console.error("Error loading dynamic landing assets:", err);
  }
};

onMounted(() => {
  loadLandingData();

  window.addEventListener("platformSettingsUpdated", loadLandingData);
});

onUnmounted(() => {
  window.removeEventListener("platformSettingsUpdated", loadLandingData);
});

// -------------------------
// Coupon validation
// -------------------------

const handleVerifyCoupon = async () => {
  if (!vCode.value.trim()) return;

  try {
    const voucher = await dbService.verifyVoucher(vCode.value.toUpperCase());

    if (voucher) {
      discountPercent.value = voucher.discountPercent;

      couponFeedback.value = `🎉 Code verified! ${voucher.discountPercent}% discount is active in your checkout drawer.`;
    } else {
      discountPercent.value = null;

      couponFeedback.value = "❌ Invalid or expired coupon code.";
    }
  } catch {
    discountPercent.value = null;

    couponFeedback.value = "❌ Verification exception.";
  }
};

// -------------------------
// Static data
// -------------------------

const stats = [
  {
    value: "14,000+",
    label: "Active Thinkers",
  },
  {
    value: "99.8%",
    label: "Completion Rate",
  },
  {
    value: "4.95 ★",
    label: "Average Feedback",
  },
  {
    value: "120+",
    label: "Digital Credentials",
  },
];

const trustedBrands = [
  "Apple",
  "Stripe",
  "Linear",
  "Notion",
  "Framer",
  "Arc",
  "Raycast",
  "Coursera",
  "Superhuman",
];

// -------------------------
// Categories
// -------------------------

const categories = computed(() => [
  {
    title: "Design Engineering",

    count: `${
      courses.value.filter(
        (c) =>
          c.category.toLowerCase().includes("design") ||
          c.category.toLowerCase().includes("engine"),
      ).length
    } Blueprint(s)`,

    icon: Cpu,

    desc: "Spring physics, hardware acceleration, gesture mechanics.",
  },

  {
    title: "Interactive Code",

    count: `${
      courses.value.filter(
        (c) =>
          c.category.toLowerCase().includes("code") ||
          c.category.toLowerCase().includes("react"),
      ).length
    } Blueprint(s)`,

    icon: Terminal,

    desc: "Translating visual motion formulas into production React.",
  },

  {
    title: "Systems Architecting",

    count: `${
      courses.value.filter((c) => c.category.toLowerCase().includes("system"))
        .length
    } Blueprint(s)`,

    icon: ShieldCheck,

    desc: "Establishing unified guidelines, variables, and specs.",
  },

  {
    title: "Product Design",

    count: "1 Available",

    icon: Layers,

    desc: "Spatial grids, advanced typography hierarchy, negative space.",
  },
]);
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white transition-colors duration-300 overflow-x-hidden font-sans"
  >
    <!-- Animated Background -->

    <div
      class="absolute top-0 left-1/2 -translate-x-1/2 w-full max-w-7xl h-150 pointer-events-none overflow-hidden z-0 opacity-40 dark:opacity-30"
    >
      <div
        class="absolute top-[-10%] left-[10%] w-87.5 h-87.5 rounded-full bg-blue-500/30 blur-[100px]"
      />

      <div
        class="absolute top-[15%] right-[5%] w-100 h-100 rounded-full bg-purple-500/20 blur-[120px]"
      />

      <div
        class="absolute top-[30%] left-[25%] w-75 h-75 rounded-full bg-cyan-400/20 blur-[80px]"
      />
    </div>

    <!-- HERO -->

    <section
      class="relative z-10 max-w-7xl mx-auto px-6 pt-16 pb-20 lg:pt-24 lg:pb-32 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center"
    >
      <div class="lg:col-span-7 space-y-8 text-left">
        <div
          class="inline-flex items-center space-x-2 px-3 py-1 bg-blue-500/10 dark:bg-blue-400/10 border border-blue-500/20 rounded-full text-xs font-mono font-bold text-blue-700 dark:text-cyan-400 tracking-wide animate-pulse"
        >
          <Sparkles class="w-3.5 h-3.5" />

          <span> A NEW ERA OF DESIGN ACCREDITATION </span>
        </div>

        <h1
          class="font-display text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight leading-[1.05]"
        >
          {{
            platformSettings?.heroTitle || "Where Code meets Visual Mastery."
          }}
        </h1>

        <p
          class="text-lg text-slate-600 dark:text-slate-400 max-w-xl font-light leading-relaxed"
        >
          {{
            platformSettings?.heroSubtitle ||
            "Forget ordinary templates. Imprint Apple-grade interactions, advanced spring physics, spatial layout grids, and pristine micro-interactions directly into your muscle memory."
          }}
        </p>

        <!-- Hero Actions -->

        <div
          class="flex flex-col sm:flex-row items-stretch sm:items-center space-y-3 sm:space-y-0 sm:space-x-4 pt-4"
        >
          <button
            @click="props.onStartLearning"
            class="group relative flex items-center justify-center space-x-2 px-8 py-4 bg-linear-to-r from-blue-600 via-purple-600 to-indigo-600 hover:from-blue-500 hover:to-indigo-500 text-white rounded-2xl font-semibold shadow-lg hover:shadow-xl transition-all duration-300 hover:-translate-y-0.5"
          >
            <span> Start Learning </span>

            <ArrowRight
              class="w-5 h-5 group-hover:translate-x-1 transition-transform"
            />
          </button>

          <a
            href="#courses-showcase"
            class="flex items-center justify-center space-x-2 px-8 py-4 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-800 dark:text-slate-200 rounded-2xl font-semibold border border-slate-200 dark:border-slate-800 transition-all"
          >
            <Play class="w-4 h-4 text-blue-600" />

            <span> Browse Courses </span>
          </a>
        </div>

        <!-- Stats -->

        <div
          class="grid grid-cols-2 md:grid-cols-4 gap-6 pt-10 border-t border-slate-200/50 dark:border-slate-800/40"
        >
          <div v-for="(st, index) in stats" :key="index">
            <span class="block font-display text-2xl md:text-3xl font-bold">
              {{ st.value }}
            </span>

            <span
              class="block text-xs text-slate-500 dark:text-slate-400 font-mono mt-1 uppercase tracking-wide"
            >
              {{ st.label }}
            </span>
          </div>
        </div>
      </div>

      <!-- Floating Logo -->

      <div
        class="lg:col-span-5 flex justify-center items-center relative py-12"
      >
        <div
          class="absolute w-72 h-72 rounded-full bg-linear-to-r from-blue-600 to-purple-600 blur-[80px] opacity-40 animate-pulse"
        />

        <div
          class="relative w-80 h-80 flex items-center justify-center bg-white/10 dark:bg-slate-900/40 backdrop-blur-md rounded-3xl border border-white/20 shadow-2xl overflow-hidden group"
        >
          <div
            class="absolute inset-0 bg-linear-to-tr from-blue-500/10 via-purple-500/5 to-cyan-500/10"
          />

          <div
            class="relative flex flex-col items-center justify-center w-48 h-48 rounded-4xl bg-linear-to-tr from-white/20 to-white/10 dark:from-slate-950/30 dark:to-slate-900/50 border border-white/30 shadow-inner transition-transform duration-700 hover:scale-105 group-hover:rotate-6"
          >
            <div
              class="flex items-center justify-center w-full h-full bg-white dark:bg-slate-950 rounded-[1.8rem] relative shadow-lg"
            >
              <span
                class="font-display font-extrabold text-9xl bg-linear-to-tr from-blue-600 via-purple-600 to-cyan-400 bg-clip-text text-transparent"
              >
                {{ (platformSettings?.platformName || "Luvia").charAt(0) }}
              </span>

              <div
                class="absolute top-4 right-4 w-2 h-2 rounded-full bg-cyan-400 animate-ping"
              />

              <div
                class="absolute bottom-6 left-6 w-1.5 h-1.5 rounded-full bg-purple-500 animate-bounce"
              />
            </div>
          </div>

          <div
            class="absolute bottom-4 left-4 right-4 p-3 bg-white/80 dark:bg-slate-950/80 backdrop-blur-md rounded-2xl border text-center"
          >
            <span
              class="text-[10px] font-mono tracking-widest text-slate-500 uppercase font-bold block"
            >
              PLATFORM RECONSTRUCTED V2.16
            </span>

            <span
              class="text-xs font-semibold text-blue-600 dark:text-cyan-400 block"
            >
              100% Secure Client Node
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- Trusted Brands -->

    <section
      class="py-12 bg-white dark:bg-slate-950 border-y border-slate-100 dark:border-slate-900 overflow-hidden"
    >
      <div class="max-w-7xl mx-auto px-6">
        <p
          class="text-center text-xs font-mono font-bold tracking-widest text-slate-400 uppercase mb-8"
        >
          TRUSTED BY PRODUCT BUILDERS FROM LEADING SAAS COMPANIES
        </p>

        <div class="flex items-center justify-center overflow-hidden">
          <div
            class="flex space-x-12 animate-infinite-scroll whitespace-nowrap"
          >
            <div
              v-for="(brand, index) in [...trustedBrands, ...trustedBrands]"
              :key="index"
              class="flex items-center space-x-2 font-display text-lg font-bold text-slate-400"
            >
              <div class="w-1.5 h-1.5 rounded-full bg-blue-500" />

              <span>
                {{ brand }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Categories -->

    <section class="py-20 max-w-7xl mx-auto px-6">
      <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
        <span
          class="text-xs font-mono font-bold tracking-widest text-blue-600 dark:text-cyan-400 uppercase"
        >
          EXPERTISE SECTORS
        </span>

        <h2 class="font-display text-3xl md:text-4xl font-bold">
          Structured Knowledge Landscapes
        </h2>

        <p class="text-slate-500 dark:text-slate-400 font-light">
          Break free from fragmented tutorials. Transition through architectural
          modules developed by veteran designers.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="(cat, index) in categories"
          :key="index"
          class="p-6 bg-white dark:bg-slate-900 rounded-3xl border border-slate-100 dark:border-slate-800/40 hover:border-blue-500/50 transition-all cursor-pointer"
        >
          <div
            class="w-12 h-12 rounded-2xl bg-slate-50 dark:bg-slate-800 flex items-center justify-center text-blue-600 dark:text-cyan-400 mb-5"
          >
            <component :is="cat.icon" class="w-6 h-6" />
          </div>

          <h3 class="font-display font-bold text-lg mb-2">
            {{ cat.title }}
          </h3>

          <p
            class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed mb-4"
          >
            {{ cat.desc }}
          </p>

          <span
            class="font-mono text-[10px] font-bold text-slate-400 uppercase"
          >
            {{ cat.count }}
          </span>
        </div>
      </div>
    </section>

    <!-- Featured Courses -->

    <section
      id="courses-showcase"
      class="py-20 bg-white/40 dark:bg-slate-900/10 border-y border-slate-100 dark:border-slate-900/40"
    >
      <div class="max-w-7xl mx-auto px-6">
        <div
          class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6"
        >
          <div class="space-y-3">
            <span
              class="text-xs font-mono font-bold tracking-widest text-blue-600 dark:text-cyan-400 uppercase"
            >
              CURATED EXPERIENCES
            </span>

            <h2 class="font-display text-3xl md:text-4xl font-bold">
              Active Learning Blueprints
            </h2>

            <p class="text-slate-500 dark:text-slate-400 font-light max-w-xl">
              Deep, immersive certification modules featuring high-resolution
              interactive screens and direct evaluation.
            </p>
          </div>

          <button
            @click="props.onStartLearning"
            class="flex items-center space-x-2 text-sm font-bold text-blue-600 dark:text-cyan-400"
          >
            <span> Explore full syllabus </span>

            <ArrowRight class="w-4 h-4" />
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          <div
            v-for="course in courses"
            :key="course.id"
            @click="props.onSelectCourse(course.id)"
            @mouseenter="hoveredCourseId = course.id"
            @mouseleave="hoveredCourseId = null"
            class="group relative flex flex-col bg-white dark:bg-slate-900 rounded-3xl border overflow-hidden shadow-sm hover:shadow-2xl transition-all duration-500 cursor-pointer"
          >
            <!-- Image -->

            <div class="relative h-64 overflow-hidden">
              <img
                :src="course.coverImage"
                :alt="course.title"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
              />

              <div
                class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-950/20 to-transparent"
              />

              <div class="absolute top-4 left-4 flex space-x-2">
                <span
                  class="px-3 py-1 bg-white/20 backdrop-blur-md rounded-full text-[10px] font-mono text-white uppercase"
                >
                  {{ course.category }}
                </span>

                <span
                  class="px-3 py-1 bg-amber-500/30 backdrop-blur-md rounded-full text-[10px] font-mono text-white uppercase"
                >
                  {{ course.difficulty }}
                </span>
              </div>

              <div
                class="absolute bottom-4 left-4 right-4 flex justify-between items-end"
              >
                <div class="flex items-center space-x-2 text-white">
                  <div
                    class="w-8 h-8 rounded-full bg-slate-800 flex items-center justify-center text-xs"
                  >
                    {{ course.instructor?.name?.charAt(0) || "L" }}
                  </div>

                  <div>
                    <span class="block text-xs font-semibold">
                      {{ course.instructor?.name || "Lead Architect" }}
                    </span>

                    <span class="block text-[9px] text-slate-300 font-mono">
                      INSTRUCTOR
                    </span>
                  </div>
                </div>

                <div
                  class="bg-white/25 backdrop-blur-md px-3 py-1 rounded-xl text-xs text-white"
                >
                  {{ course.duration }}
                </div>
              </div>
            </div>

            <!-- Card body -->

            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div>
                <div
                  class="flex items-center space-x-2 text-amber-500 font-mono text-xs font-bold mb-2"
                >
                  <Star class="w-4 h-4 fill-current" />

                  <span> 4.95 FEEDBACK RATING </span>
                </div>

                <h3 class="font-display font-bold text-xl">
                  {{ course.title }}
                </h3>

                <p class="text-slate-500 dark:text-slate-400 text-xs mt-2">
                  {{ course.subtitle }}
                </p>
              </div>

              <div class="flex items-center justify-between pt-4 border-t">
                <div>
                  <span
                    class="block text-[10px] font-mono text-slate-400 uppercase"
                  >
                    TUITION COST
                  </span>

                  <span class="block font-display text-2xl font-bold">
                    ${{ course.price }}
                  </span>
                </div>

                <button
                  class="flex items-center space-x-2 px-5 py-2.5 bg-slate-50 dark:bg-slate-800 rounded-xl text-xs font-bold"
                >
                  <span> Syllabus details </span>

                  <ArrowRight class="w-3.5 h-3.5" />
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Coupon -->

    <section class="py-16 max-w-3xl mx-auto px-6">
      <div class="p-6 bg-white dark:bg-slate-900 rounded-3xl border space-y-4">
        <div
          class="flex items-center space-x-2 text-blue-600 dark:text-cyan-400"
        >
          <Tag class="w-5 h-5" />

          <span class="font-mono text-xs font-bold">
            SECURE PROMO VALIDATION GATEWAY
          </span>
        </div>

        <h3 class="font-display font-bold">Verify Dynamic Vouchers</h3>

        <p class="text-xs text-slate-500">
          Got an invitation code or discount? Run it here.
        </p>

        <form @submit.prevent="handleVerifyCoupon" class="flex gap-2">
          <input
            v-model="vCode"
            placeholder="e.g. LUVIA20"
            class="flex-1 px-4 py-2.5 bg-slate-50 dark:bg-slate-950 rounded-xl text-xs font-mono"
          />

          <button
            class="px-6 py-2.5 bg-slate-950 dark:bg-white text-white dark:text-slate-950 rounded-xl text-xs font-bold"
          >
            Verify
          </button>
        </form>

        <p v-if="couponFeedback" class="text-xs font-semibold">
          {{ couponFeedback }}
        </p>
      </div>
    </section>

    <!-- FAQ -->

    <section class="py-20 bg-white/40 dark:bg-slate-900/10">
      <div class="max-w-4xl mx-auto px-6">
        <h2 class="font-display text-3xl font-bold text-center mb-12">
          Frequently Asked Queries
        </h2>

        <div class="space-y-4">
          <div
            v-for="faq in faqs"
            :key="faq.id"
            class="bg-white dark:bg-slate-900 rounded-2xl border overflow-hidden"
          >
            <button
              @click="activeFaq = activeFaq === faq.id ? null : faq.id"
              class="w-full flex justify-between p-6 font-semibold"
            >
              <span>
                {{ faq.question }}
              </span>

              <ChevronUp v-if="activeFaq === faq.id" class="w-5 h-5" />

              <ChevronDown v-else class="w-5 h-5" />
            </button>

            <div
              v-if="activeFaq === faq.id"
              class="px-6 pb-6 text-xs text-slate-500"
            >
              {{ faq.answer }}
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- WhatsApp CTA -->

    <section
      v-if="platformSettings?.whatsappNumber"
      class="py-12 max-w-5xl mx-auto rounded-3xl bg-blue-600/10 px-6 flex flex-col md:flex-row justify-between items-center gap-6"
    >
      <div>
        <h4 class="font-display font-bold">
          Have individual tuition questions?
        </h4>
      </div>

      <a
        :href="`https://wa.me/${platformSettings.whatsappNumber.replace(/[^0-9]/g, '')}`"
        target="_blank"
        class="px-5 py-3 bg-slate-900 dark:bg-white text-white dark:text-slate-950 rounded-xl text-xs font-bold"
      >
        <PhoneCall class="inline w-4 h-4 mr-2" />

        Chat via WhatsApp
      </a>
    </section>

    <!-- Bottom CTA -->

    <section class="py-20 bg-slate-950 text-white text-center">
      <h2 class="font-display text-4xl font-bold">
        Stop Consuming.
        <br />

        <span
          class="bg-linear-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent"
        >
          Start Crafting.
        </span>
      </h2>

      <button
        @click="props.onStartLearning"
        class="mt-8 px-8 py-4 bg-linear-to-r from-blue-600 to-cyan-500 rounded-2xl font-semibold"
      >
        Initialize My Access

        <ArrowRight class="inline ml-2" />
      </button>
    </section>

    <footer class="py-12 bg-white dark:bg-slate-950 border-t text-xs">
      <div class="max-w-7xl mx-auto px-6 text-center">
        <span class="font-bold">
          {{ platformSettings?.platformName || "Luvia" }}
          Platforms
        </span>

        <div class="mt-4">
          © 2026
          {{ platformSettings?.platformName || "LUVIA" }}
          INC. ALL RIGHTS RESERVED.
        </div>
      </div>
    </footer>
  </div>
</template>
