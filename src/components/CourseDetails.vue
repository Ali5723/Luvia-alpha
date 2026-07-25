<script setup lang="ts">
import { ref, computed, watch, onMounted } from "vue";

import {
  Check,
  Lock,
  Unlock,
  ChevronDown,
  ChevronUp,
  ArrowRight,
  MessageCircle,
} from "lucide-vue-next";

import { dbService } from "../lib/db";

import type { Course, PlatformSettings } from "../types";

interface Props {
  courseId: string;
  courses: Course[];
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: "startCourse", id: string): void;
  (e: "goBack"): void;
}>();

const course = computed(
  () => props.courses.find((c) => c.id === props.courseId) || props.courses[0],
);

const expandedLessons = ref<Record<string, boolean>>({});

const voucherCode = ref("");
const discountPercent = ref(0);

const voucherError = ref("");
const voucherSuccess = ref("");

const platformSettings = ref<PlatformSettings | null>(null);

watch(course, (newCourse) => {
  if (newCourse?.lessons?.length) {
    expandedLessons.value = {
      [newCourse.lessons[0].id]: true,
    };
  }
});

onMounted(async () => {
  platformSettings.value = await dbService.getSettings();
});

function toggleLesson(id: string) {
  expandedLessons.value[id] = !expandedLessons.value[id];
}

async function handleApplyVoucher() {
  voucherError.value = "";
  voucherSuccess.value = "";

  if (!voucherCode.value.trim()) return;

  try {
    const matched = await dbService.verifyVoucher(
      voucherCode.value.trim().toUpperCase(),
    );

    if (matched) {
      discountPercent.value = matched.discountPercent;

      voucherSuccess.value = `Promo code verified successfully! Saved ${matched.discountPercent}% off.`;
    } else {
      discountPercent.value = 0;

      voucherError.value = "Invalid, inactive, or expired coupon code.";
    }
  } catch {
    discountPercent.value = 0;

    voucherError.value = "Validation system exception.";
  }
}

const finalPrice = computed(() => {
  if (!course.value) return 0;

  return (
    course.value.price - (course.value.price * discountPercent.value) / 100
  );
});
</script>

<template>
  <div
    v-if="!course"
    class="min-h-screen bg-slate-50 dark:bg-slate-950 flex flex-col items-center justify-center p-6"
  >
    <h2 class="font-bold text-xl">Course Blueprint not found</h2>

    <button
      @click="emit('goBack')"
      class="mt-4 px-4 py-2 bg-blue-600 text-white rounded-xl"
    >
      Return to Explore
    </button>
  </div>

  <div
    v-else
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white pb-20"
  >
    <!-- HEADER -->

    <div class="relative h-75 md:h-100 overflow-hidden">
      <img
        :src="course.coverImage"
        :alt="course.title"
        class="w-full h-full object-cover brightness-50"
      />

      <div class="absolute inset-0 bg-linear-to-t from-slate-950/80"></div>

      <div class="absolute bottom-6 left-6 right-6 z-10 space-y-3">
        <button
          @click="emit('goBack')"
          class="px-3 py-2 bg-white/20 rounded-xl text-white"
        >
          ← Back to Explorations
        </button>

        <div class="flex gap-2">
          <span
            class="px-3 py-1 rounded-full bg-blue-600/20 text-white text-xs"
          >
            {{ course.category }}
          </span>

          <span
            class="px-3 py-1 rounded-full bg-purple-600/20 text-white text-xs"
          >
            {{ course.difficulty }} LEVEL
          </span>
        </div>

        <h1 class="text-3xl md:text-5xl font-bold text-white">
          {{ course.title }}
        </h1>

        <p class="text-slate-300">
          {{ course.subtitle }}
        </p>
      </div>
    </div>

    <div
      class="max-w-7xl mx-auto px-6 mt-8 grid grid-cols-1 lg:grid-cols-12 gap-8"
    >
      <!-- CONTENT -->

      <div class="lg:col-span-7 space-y-10">
        <section>
          <h2 class="text-2xl font-bold">Curator Commentary</h2>

          <p class="text-sm text-slate-500 whitespace-pre-line">
            {{ course.description }}
          </p>
        </section>

        <section
          v-if="course.outcomes?.length"
          class="p-6 bg-white dark:bg-slate-900 rounded-3xl"
        >
          <h3 class="font-bold mb-4">Key Skillset Outcomes</h3>

          <div class="grid md:grid-cols-2 gap-4">
            <div
              v-for="(out, i) in course.outcomes"
              :key="i"
              class="flex gap-2 text-sm"
            >
              <div
                class="w-5 h-5 rounded-full bg-emerald-500/20 flex items-center justify-center"
              >
                <Check class="w-3 h-3 text-emerald-500" />
              </div>

              <span>
                {{ out }}
              </span>
            </div>
          </div>
        </section>

        <section>
          <h3 class="font-bold">Interactive Lecture Timeline</h3>

          <div class="space-y-3 mt-4">
            <div
              v-for="lesson in course.lessons"
              :key="lesson.id"
              class="bg-white dark:bg-slate-900 rounded-2xl overflow-hidden"
            >
              <button
                @click="toggleLesson(lesson.id)"
                class="w-full p-4 flex justify-between items-center"
              >
                <div class="flex gap-3">
                  <Lock v-if="lesson.isLocked" class="w-4 text-slate-400" />

                  <Unlock v-else class="w-4 text-blue-500" />

                  <span>
                    {{ lesson.title }}
                  </span>
                </div>

                <div class="flex gap-2">
                  <span>
                    {{ lesson.duration }}
                  </span>

                  <ChevronUp v-if="expandedLessons[lesson.id]" />

                  <ChevronDown v-else />
                </div>
              </button>

              <div v-if="expandedLessons[lesson.id]" class="p-4 border-t">
                <p v-if="lesson.isLocked" class="text-amber-500 text-xs">
                  🔒 SECURE SHIELD ACTIVE.
                </p>

                <p v-else class="text-xs text-slate-500">
                  This active workspace sandbox focuses on spring
                  configurations, variables, and interaction mechanics.
                </p>

                <div
                  v-if="lesson.attachments && !lesson.isLocked"
                  class="flex flex-wrap gap-2 mt-3"
                >
                  <span
                    v-for="(att, i) in lesson.attachments"
                    :key="i"
                    class="px-2 py-1 bg-slate-100 rounded-lg text-xs"
                  >
                    {{ att.name }} ({{ att.size }})
                  </span>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>

      <!-- SIDEBAR -->

      <div class="lg:col-span-5">
        <div
          class="sticky top-24 p-6 bg-white dark:bg-slate-900 rounded-3xl space-y-6"
        >
          <div>
            <span class="text-xs"> TUITION FEE SUMMARY </span>

            <div class="text-4xl font-bold">
              ${{ finalPrice.toFixed(2) }}

              <span
                v-if="discountPercent"
                class="text-sm line-through text-slate-400"
              >
                ${{ course.price.toFixed(2) }}
              </span>
            </div>
          </div>

          <button
            @click="emit('startCourse', course.id)"
            class="w-full py-4 bg-blue-600 text-white rounded-xl flex justify-center gap-2"
          >
            Initialize Module Decryption

            <ArrowRight />
          </button>

          <form @submit.prevent="handleApplyVoucher" class="flex gap-2">
            <input
              v-model="voucherCode"
              placeholder="SYSTEM50"
              class="flex-1 px-3 py-2 rounded-xl"
            />

            <button class="px-4 bg-slate-200 rounded-xl">Apply</button>
          </form>

          <p v-if="voucherError" class="text-red-500 text-xs">
            {{ voucherError }}
          </p>

          <p v-if="voucherSuccess" class="text-emerald-500 text-xs">
            {{ voucherSuccess }}
          </p>

          <a
            v-if="platformSettings?.whatsappNumber"
            :href="`https://wa.me/${platformSettings.whatsappNumber.replace(/[^0-9]/g, '')}`"
            target="_blank"
            class="flex justify-center gap-2 p-3 bg-emerald-500/10 rounded-xl text-emerald-500"
          >
            <MessageCircle />

            Consult Syllabus on WhatsApp
          </a>
        </div>
      </div>
    </div>
  </div>
</template>
