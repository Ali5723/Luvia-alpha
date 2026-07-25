<script setup lang="ts">
import { ref } from "vue";
import {
  Sparkles,
  ArrowRight,
  User,
  Mail,
  MessageSquare,
  Globe,
  CheckCircle,
} from "lucide-vue-next";

import { dbService } from "../lib/db";
import type { PlatformSettings } from "../types";

interface Props {
  onSetupComplete: () => void;
}

const props = defineProps<Props>();

// Wizard state
const step = ref<1 | 2 | 3>(1);
const isLoading = ref(false);
const error = ref("");

// Step 1
const adminName = ref("");
const adminEmail = ref("");

// Step 2
const platformName = ref("Luvia");
const platformDescription = ref(
  "Minimalist Educational SaaS for elite software creatives.",
);

const whatsappNumber = ref("+1 (555) 019-2834");

const heroTitle = ref("Deconstruct High-End Interface Engineering");

const heroSubtitle = ref(
  "Immersive, physics-based courses breaking down secret motion guidelines and spatial layout design systems.",
);

// Step 3
const courseTitle = ref("Advanced Interaction Design & Spring Physics");

const courseSubtitle = ref(
  "Learn the secret animation rules used by Apple, Linear, and Stripe.",
);

const coursePrice = ref("199");

const courseDifficulty = ref<"Beginner" | "Intermediate" | "Advanced">(
  "Advanced",
);

const courseCategory = ref("Design Engineering");

const courseDuration = ref("12h 45m");

const courseDescription = ref(
  "Deconstruct Framer, Linear, and macOS custom spring dynamics, micro-interactions, and responsive sizing.",
);

const outcomes = ref<string[]>([
  "Master spring stiffness and damping ratios",
  "Design hardware-accelerated fluid UI transitions",
]);

const newOutcome = ref("");

function addOutcome() {
  const value = newOutcome.value.trim();

  if (value && !outcomes.value.includes(value)) {
    outcomes.value.push(value);
    newOutcome.value = "";
  }
}

function removeOutcome(index: number) {
  outcomes.value.splice(index, 1);
}

function handleNextStep() {
  error.value = "";

  if (step.value === 1) {
    if (!adminName.value.trim() || !adminEmail.value.trim()) {
      error.value = "Super Admin name and secure email are strictly required.";
      return;
    }

    if (!adminEmail.value.includes("@")) {
      error.value = "Please input a valid administrative email.";
      return;
    }

    step.value = 2;
    return;
  }

  if (step.value === 2) {
    if (
      !platformName.value.trim() ||
      !heroTitle.value.trim() ||
      !whatsappNumber.value.trim()
    ) {
      error.value = "Platform identity configuration requires all fields.";
      return;
    }

    step.value = 3;
  }
}

async function handleFinalizeSetup() {
  error.value = "";
  isLoading.value = true;

  try {
    const adminProfile = await dbService.signUp(
      adminEmail.value,
      adminName.value,
      "admin",
    );

    const settings: PlatformSettings = {
      platformName: platformName.value,
      platformDescription: platformDescription.value,
      whatsappNumber: whatsappNumber.value,
      heroTitle: heroTitle.value,
      heroSubtitle: heroSubtitle.value,
      bannerMessage: `🎉 Welcome to ${platformName.value}! Custom enrollment is now live.`,
    };

    await dbService.updateSettings(settings);

    if (courseTitle.value.trim()) {
      const createdCourse = await dbService.createCourse({
        title: courseTitle.value,
        subtitle: courseSubtitle.value,
        duration: courseDuration.value,

        xpReward: 1200,

        coverImage:
          "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=1200",

        category: courseCategory.value,

        description: courseDescription.value,

        outcomes: outcomes.value,

        requirements: [
          "Basic familiarity with React and Tailwind CSS",
          "An appetite for pixel-perfection",
        ],

        price: Number(coursePrice.value),

        difficulty: courseDifficulty.value,

        instructorId: adminProfile.id,
      });

      await dbService.createLesson(createdCourse.id, {
        title: "Deconstructing Apple & Linear Motion Mechanics",

        duration: "14:20",

        videoUrl:
          "https://storage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4",

        isLocked: false,

        xp: 150,

        attachments: [
          {
            name: "Linear Animation Specs.pdf",

            size: "2.4 MB",

            url: "#",
          },
        ],

        transcript: [
          {
            time: "0:05",

            text: "Welcome to your premium dashboard environment.",
          },
          {
            time: "1:12",

            text: "Today, we deconstruct why physical springs feel faster than standard easing.",
          },
        ],
      });
    }

    isLoading.value = false;
    props.onSetupComplete();
  } catch (err: any) {
    isLoading.value = false;

    error.value =
      err.message || "An error occurred during system provisioning.";
  }
}
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-950 text-white flex flex-col justify-center items-center p-6 overflow-hidden"
  >
    <!-- Background blobs -->
    <div
      class="absolute top-1/4 left-1/4 w-125 h-125 rounded-full bg-blue-600/10 blur-[130px] pointer-events-none animate-pulse"
    />

    <div
      class="absolute bottom-1/4 right-1/4 w-125 h-125 rounded-full bg-purple-600/10 blur-[130px] pointer-events-none animate-pulse"
      style="animation-delay: 3s"
    />

    <div
      class="relative z-10 w-full max-w-2xl bg-slate-900/40 backdrop-blur-3xl border border-white/10 rounded-3xl p-8 lg:p-12 shadow-2xl space-y-8"
    >
      <!-- Header -->
      <div
        class="flex items-center justify-between border-b border-white/5 pb-6"
      >
        <div class="flex items-center space-x-3 text-left">
          <div
            class="p-2 bg-linear-to-tr from-blue-600 via-purple-600 to-cyan-400 rounded-xl"
          >
            <Sparkles class="w-5 h-5 text-white animate-pulse" />
          </div>

          <div>
            <span
              class="block text-[10px] font-mono tracking-widest text-cyan-400 font-bold"
            >
              LUVIA PROTOCOL INITIALIZATION
            </span>

            <h1 class="font-display text-xl font-bold tracking-tight">
              Enterprise Setup Wizard
            </h1>
          </div>
        </div>

        <div
          class="flex items-center space-x-1.5 font-mono text-xs text-slate-400 bg-slate-950 px-3 py-1.5 rounded-xl border border-white/5"
        >
          <span :class="step === 1 ? 'text-white font-bold' : ''"> 01 </span>

          <span>/</span>

          <span :class="step === 2 ? 'text-white font-bold' : ''"> 02 </span>

          <span>/</span>

          <span :class="step === 3 ? 'text-white font-bold' : ''"> 03 </span>
        </div>
      </div>

      <!-- Error -->
      <div
        v-if="error"
        class="p-4 bg-rose-500/10 border border-rose-500/20 text-rose-400 text-xs rounded-xl text-left"
      >
        {{ error }}
      </div>

      <!-- STEP 1 -->
      <div v-if="step === 1" class="space-y-6 text-left">
        <div>
          <h2 class="font-display text-lg font-bold">
            Establish Administrator Identity
          </h2>

          <p class="text-xs text-slate-400 mt-1 font-light">
            As the first user on this Luvia deployment, your account is
            automatically provisioned with the highest Super Admin security
            clearance.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Name -->
          <div class="space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              SUPER ADMIN NAME
            </label>

            <div class="relative">
              <span
                class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-500"
              >
                <User class="w-4 h-4" />
              </span>

              <input
                v-model="adminName"
                type="text"
                placeholder="e.g. Alex Mercer"
                class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs placeholder:text-slate-600 focus:outline-none focus:border-cyan-400 transition-all"
              />
            </div>
          </div>

          <!-- Email -->
          <div class="space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              SECURE ADMINISTRATIVE EMAIL
            </label>

            <div class="relative">
              <span
                class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-500"
              >
                <Mail class="w-4 h-4" />
              </span>

              <input
                v-model="adminEmail"
                type="email"
                placeholder="admin@luviaclass.com"
                class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs placeholder:text-slate-600 focus:outline-none focus:border-cyan-400 transition-all"
              />
            </div>
          </div>
        </div>

        <button
          @click="handleNextStep"
          class="w-full py-3.5 bg-blue-600 hover:bg-blue-500 text-white rounded-xl text-xs font-bold uppercase tracking-wider flex items-center justify-center space-x-2 transition-colors cursor-pointer"
        >
          <span> Next: Customize Branding </span>

          <ArrowRight class="w-4 h-4" />
        </button>
      </div>

      <!-- STEP 2 -->
      <div v-if="step === 2" class="space-y-6 text-left">
        <div>
          <h2 class="font-display text-lg font-bold">
            Customize Platform Persona
          </h2>

          <p class="text-xs text-slate-400 mt-1 font-light">
            Set up details that will populate the dynamic landing page and
            navigation headers.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Platform name -->
          <div class="space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              PLATFORM PUBLIC NAME
            </label>

            <div class="relative">
              <span
                class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-500"
              >
                <Globe class="w-4 h-4" />
              </span>

              <input
                v-model="platformName"
                type="text"
                class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400 transition-all"
              />
            </div>
          </div>

          <!-- Whatsapp -->
          <div class="space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              WHATSAPP SUPPORT NUMBER
            </label>

            <div class="relative">
              <span
                class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-500"
              >
                <MessageSquare class="w-4 h-4" />
              </span>

              <input
                v-model="whatsappNumber"
                type="text"
                class="w-full pl-10 pr-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400 transition-all"
              />
            </div>
          </div>

          <!-- Hero title -->
          <div class="md:col-span-2 space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              LANDING HERO HEADING
            </label>

            <input
              v-model="heroTitle"
              type="text"
              class="w-full px-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400 transition-all"
            />
          </div>

          <!-- Hero subtitle -->
          <div class="md:col-span-2 space-y-1">
            <label
              class="block text-[9px] font-mono text-slate-400 uppercase tracking-widest"
            >
              LANDING HERO SUBTITLE / MISSION
            </label>

            <textarea
              v-model="heroSubtitle"
              rows="2"
              class="w-full px-4 py-3 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400 transition-all resize-none"
            />
          </div>
        </div>

        <div class="flex space-x-4">
          <button
            @click="step = 1"
            class="px-6 py-3.5 bg-slate-900 border border-white/5 rounded-xl text-xs font-bold uppercase transition-all hover:bg-slate-800 cursor-pointer"
          >
            Back
          </button>

          <button
            @click="handleNextStep"
            class="flex-1 py-3.5 bg-blue-600 hover:bg-blue-500 text-white rounded-xl text-xs font-bold uppercase tracking-wider flex items-center justify-center space-x-2 transition-colors cursor-pointer"
          >
            <span> Next: Instantiate Syllabus </span>

            <ArrowRight class="w-4 h-4" />
          </button>
        </div>
      </div>

      <!-- STEP 3 -->
      <div v-if="step === 3" class="space-y-6 text-left">
        <div>
          <h2 class="font-display text-lg font-bold">
            Instantiate First Course Blueprint
          </h2>

          <p class="text-xs text-slate-400 mt-1 font-light">
            To guarantee immediate visual feedback, initialize Luvia with your
            first high-end education course. All content stays fully editable.
          </p>
        </div>

        <div class="space-y-4">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="md:col-span-2 space-y-1">
              <label
                class="block text-[9px] font-mono text-slate-400 uppercase"
              >
                COURSE TITLE
              </label>

              <input
                v-model="courseTitle"
                type="text"
                class="w-full px-3 py-2.5 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              />
            </div>

            <div class="space-y-1">
              <label
                class="block text-[9px] font-mono text-slate-400 uppercase"
              >
                TUITION FEE ($)
              </label>

              <input
                v-model="coursePrice"
                type="number"
                class="w-full px-3 py-2.5 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              />
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="space-y-1">
              <label
                class="block text-[9px] font-mono text-slate-400 uppercase"
              >
                DIFFICULTY
              </label>

              <select
                v-model="courseDifficulty"
                class="w-full px-3 py-2.5 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              >
                <option>Beginner</option>

                <option>Intermediate</option>

                <option>Advanced</option>
              </select>
            </div>

            <div class="space-y-1">
              <label
                class="block text-[9px] font-mono text-slate-400 uppercase"
              >
                CATEGORY
              </label>

              <input
                v-model="courseCategory"
                type="text"
                class="w-full px-3 py-2.5 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              />
            </div>

            <div class="space-y-1">
              <label
                class="block text-[9px] font-mono text-slate-400 uppercase"
              >
                DURATION
              </label>

              <input
                v-model="courseDuration"
                type="text"
                class="w-full px-3 py-2.5 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              />
            </div>
          </div>

          <!-- Outcomes -->
          <div class="space-y-2">
            <label class="block text-[9px] font-mono text-slate-400 uppercase">
              LEARNING OUTCOMES
            </label>

            <div class="flex space-x-2">
              <input
                v-model="newOutcome"
                type="text"
                placeholder="Add specific mastery point..."
                class="flex-1 px-3 py-2 bg-slate-950 border border-white/5 rounded-xl text-xs focus:outline-none focus:border-cyan-400"
              />

              <button
                @click="addOutcome"
                class="px-3 py-2 bg-slate-800 hover:bg-slate-700 rounded-xl text-xs font-mono font-bold uppercase cursor-pointer"
              >
                Add
              </button>
            </div>

            <div class="flex flex-wrap gap-1.5 pt-1">
              <div
                v-for="(out, index) in outcomes"
                :key="index"
                class="flex items-center space-x-1 px-2.5 py-1 bg-slate-950 border border-white/5 text-[10px] rounded-lg"
              >
                <span class="text-slate-300">
                  {{ out }}
                </span>

                <button
                  @click="removeOutcome(index)"
                  class="text-slate-500 hover:text-white cursor-pointer"
                >
                  x
                </button>
              </div>
            </div>
          </div>
        </div>

        <div class="flex space-x-4 pt-4">
          <button
            :disabled="isLoading"
            @click="step = 2"
            class="px-6 py-3.5 bg-slate-900 border border-white/5 rounded-xl text-xs font-bold uppercase transition-all hover:bg-slate-800 cursor-pointer"
          >
            Back
          </button>

          <button
            :disabled="isLoading"
            @click="handleFinalizeSetup"
            class="flex-1 py-3.5 bg-linear-to-r from-blue-600 via-purple-600 to-cyan-500 text-slate-950 font-bold rounded-xl text-xs uppercase tracking-wider flex items-center justify-center space-x-2 transition-opacity disabled:opacity-50 cursor-pointer"
          >
            <template v-if="isLoading">
              <div
                class="w-5 h-5 border-2 border-slate-950 border-t-transparent rounded-xl animate-spin"
              />
            </template>

            <template v-else>
              <span> Initialize Enterprise Workspace </span>

              <CheckCircle class="w-4 h-4" />
            </template>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
