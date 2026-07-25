<script setup lang="ts">
import { ref, computed } from "vue";

import {
  Play,
  Award,
  Flame,
  Zap,
  BookOpen,
  Clock,
  Video,
  ChevronRight,
  CheckCircle,
  Calendar,
  TrendingUp,
  Compass,
  Terminal,
} from "lucide-vue-next";

import type { Course, LiveClass, Profile } from "../types";

interface Props {
  currentUser: Profile;

  courses: Course[];

  liveClasses: LiveClass[];
}

const props = defineProps<Props>();

const emit = defineEmits<{
  resumeLesson: [courseId: string, lessonId: string];

  selectCourse: [courseId: string];

  goToLive: [];

  goToCertificates: [];

  goToQuiz: [];
}>();

const hoveredMetric = ref<number | null>(null);

const sidebarCollapsed = ref(false);

/*
|--------------------------------------------------------------------------
| Chart data
|--------------------------------------------------------------------------
*/

const chartData = computed(() => [
  {
    day: "Mon",
    xp: Math.round(props.currentUser.totalXp * 0.1),
  },

  {
    day: "Tue",
    xp: Math.round(props.currentUser.totalXp * 0.25),
  },

  {
    day: "Wed",
    xp: Math.round(props.currentUser.totalXp * 0.4),
  },

  {
    day: "Thu",
    xp: Math.round(props.currentUser.totalXp * 0.6),
  },

  {
    day: "Fri",
    xp: Math.round(props.currentUser.totalXp * 0.75),
  },

  {
    day: "Sat",
    xp: Math.round(props.currentUser.totalXp * 0.9),
  },

  {
    day: "Sun",
    xp: props.currentUser.totalXp,
  },
]);

const chartHeight = 140;

const chartWidth = 460;

const padding = 25;

const maxXp = computed(() => Math.max(props.currentUser.totalXp, 1000));

const points = computed(() => {
  return chartData.value.map((d, index) => {
    const x =
      padding +
      (index * (chartWidth - padding * 2)) / (chartData.value.length - 1);

    const y =
      chartHeight -
      padding -
      (d.xp / maxXp.value) * (chartHeight - padding * 2);

    return {
      x,
      y,
      ...d,
    };
  });
});

const pathD = computed(() => {
  return `
    M ${points.value.map((p) => `${p.x} ${p.y}`).join(" L ")}
  `;
});

/*
|--------------------------------------------------------------------------
| Courses
|--------------------------------------------------------------------------
*/

const enrolledCourses = computed(() => props.courses);

const continueCourse = computed(() => enrolledCourses.value[0]);

const resumeLesson = computed(() => {
  const course = continueCourse.value;

  if (!course) return undefined;

  return course.lessons.find((l) => !l.isCompleted) ?? course.lessons[0];
});

/*
|--------------------------------------------------------------------------
| Activity feed
|--------------------------------------------------------------------------
*/

const recentActivities = computed(() => [
  {
    text: `Decrypted session token on Luvia Node`,
    time: "1 hour ago",
  },

  {
    text: `Unlocked ${props.currentUser.currentStreak} Day Learning Streak multiplier`,
    time: "12 hours ago",
  },

  {
    text: `Logged dynamic security session with role ${props.currentUser.role}`,
    time: "Yesterday",
  },
]);

/*
|--------------------------------------------------------------------------
| Navigation handlers
|--------------------------------------------------------------------------
*/

function resume() {
  if (continueCourse.value && resumeLesson.value) {
    emit("resumeLesson", continueCourse.value.id, resumeLesson.value.id);
  }
}

function selectCourse(id: string) {
  emit("selectCourse", id);
}
</script>

<template>
  <div
    class="flex min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white transition-colors duration-300"
  >
    <!-- Sidebar -->

    <aside
      class="hidden md:flex flex-col border-r bg-white/50 dark:bg-slate-950/50 backdrop-blur-md transition-all shrink-0"
      :class="sidebarCollapsed ? 'w-16' : 'w-64'"
    >
      <div class="p-4 flex items-center justify-between border-b">
        <span
          v-if="!sidebarCollapsed"
          class="text-xs font-mono font-bold text-slate-400"
        >
          STUDENT TERMINAL
        </span>

        <button
          @click="sidebarCollapsed = !sidebarCollapsed"
          class="p-1 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800"
        >
          <ChevronRight
            class="w-4 h-4 transition-transform"
            :class="{
              'rotate-180': !sidebarCollapsed,
            }"
          />
        </button>
      </div>

      <div class="p-3 flex-1 space-y-2">
        <button
          v-for="(course, index) in enrolledCourses.slice(0, 3)"
          :key="course.id"
          @click="selectCourse(course.id)"
          class="flex items-center gap-3 w-full p-2.5 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-900 text-xs font-semibold"
        >
          <BookOpen
            class="w-4 h-4"
            :class="index % 2 === 0 ? 'text-blue-600' : 'text-purple-600'"
          />

          <span v-if="!sidebarCollapsed" class="truncate">
            {{ course.title }}
          </span>
        </button>

        <button
          @click="emit('goToLive')"
          class="flex items-center gap-3 w-full p-2.5 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-900 text-xs font-semibold"
        >
          <Video class="w-4 h-4 text-red-500" />

          <span v-if="!sidebarCollapsed" class="text-red-500">
            Live Seminar
          </span>
        </button>

        <button
          @click="emit('goToCertificates')"
          class="flex items-center gap-3 w-full p-2.5 rounded-xl hover:bg-slate-100 dark:hover:bg-slate-900 text-xs font-semibold"
        >
          <Award class="w-4 h-4 text-amber-500" />

          <span v-if="!sidebarCollapsed"> My Accreditations </span>
        </button>
      </div>

      <div
        v-if="!sidebarCollapsed"
        class="p-4 m-4 bg-slate-100 dark:bg-slate-900 rounded-2xl"
      >
        <span class="text-[9px] font-mono text-slate-400">
          YOUR WORKSPACE LEVEL
        </span>

        <div class="flex justify-between items-center">
          <span class="font-bold text-xl text-blue-600 dark:text-cyan-400">
            LVL {{ Math.max(1, Math.floor(props.currentUser.totalXp / 1000)) }}
          </span>

          <span class="text-[10px] font-mono"> ACTIVE ACCOUNT </span>
        </div>
      </div>
    </aside>

    <!-- Main -->

    <main class="flex-1 max-w-7xl mx-auto px-6 py-8 space-y-8 overflow-y-auto">
      <section class="flex flex-col md:flex-row justify-between gap-4">
        <div>
          <h1 class="text-3xl font-bold">
            Welcome back,
            {{ props.currentUser.name }}
          </h1>

          <p class="text-xs text-slate-500">
            Analyze your telemetry and continue your interactive study tracks
            below.
          </p>
        </div>

        <span
          class="text-[10px] font-mono bg-slate-100 dark:bg-slate-900 px-3 py-1.5 rounded-xl"
        >
          ROLE:
          {{ props.currentUser.role }}

          PRIVILEGED NODE
        </span>
      </section>

      <!-- KPI Cards -->

      <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="card in [
            {
              title: 'ACTIVE STREAK',
              value: props.currentUser.currentStreak + ' Days',
            },

            {
              title: 'ACCUMULATED EXPERIENCE',
              value: props.currentUser.totalXp + ' XP',
            },

            {
              title: 'ACTIVE MODULES',
              value: enrolledCourses.length + ' Registered',
            },

            {
              title: 'LEVEL PROGRESS',
              value: Math.round((props.currentUser.totalXp % 1000) / 10) + '%',
            },
          ]"
          :key="card.title"
          class="p-5 bg-white dark:bg-slate-900 rounded-3xl shadow-sm"
        >
          <span class="text-[10px] text-slate-400">
            {{ card.title }}
          </span>

          <div class="text-2xl font-bold mt-2">
            {{ card.value }}
          </div>
        </div>
      </section>

      <section class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Resume -->

        <div class="lg:col-span-7 space-y-8">
          <div
            v-if="continueCourse"
            class="p-6 bg-slate-950 rounded-3xl text-white"
          >
            <span class="text-[9px] text-cyan-400">
              CURATED SYLLABUS RESUME
            </span>

            <h3 class="text-xl font-bold mt-3">
              {{ continueCourse.title }}
            </h3>

            <p class="text-xs text-slate-400">
              Next lesson:
              {{ resumeLesson?.title }}
            </p>

            <button
              v-if="resumeLesson"
              @click="resume"
              class="mt-5 px-6 py-3 bg-white text-black rounded-xl text-xs font-bold flex items-center gap-2"
            >
              <Play class="w-4 h-4" />

              Resume Player
            </button>
          </div>

          <!-- Chart -->

          <div class="p-6 bg-white dark:bg-slate-900 rounded-3xl">
            <h3 class="font-bold mb-5">Weekly Experience Telemetry</h3>

            <svg :viewBox="`0 0 ${chartWidth} ${chartHeight}`" class="w-full">
              <path
                :d="pathD"
                fill="none"
                stroke="currentColor"
                class="text-blue-500"
                stroke-width="3"
              />

              <circle
                v-for="(p, index) in points"
                :key="index"
                :cX="p.x"
                :cY="p.y"
                r="4"
                class="fill-blue-500"
                @mouseenter="hoveredMetric = index"
                @mouseleave="hoveredMetric = null"
              />
            </svg>
          </div>
        </div>

        <!-- Right -->

        <div class="lg:col-span-5 space-y-8">
          <div
            v-for="live in props.liveClasses"
            :key="live.id"
            class="p-5 bg-white dark:bg-slate-900 rounded-3xl"
          >
            <div class="flex justify-between">
              <span class="text-xs font-bold">
                {{ live.isLive ? "ACTIVE LIVE NOW" : "UPCOMING SEMINAR" }}
              </span>

              <span class="text-xs">
                {{ live.participantsCount }} WATCHING
              </span>
            </div>

            <h4 class="font-bold mt-3">
              {{ live.title }}
            </h4>

            <p class="text-xs text-slate-500">
              {{ live.description }}
            </p>

            <button
              @click="emit('goToLive')"
              class="mt-4 px-4 py-2 bg-slate-950 text-white rounded-xl text-xs"
            >
              Enter Room
            </button>
          </div>

          <!-- Activity -->

          <div class="p-5 bg-white dark:bg-slate-900 rounded-3xl">
            <h4 class="font-bold mb-4">Workspace Activity Logs</h4>

            <div
              v-for="item in recentActivities"
              :key="item.time"
              class="flex gap-3 text-xs mb-4"
            >
              <CheckCircle class="w-4 h-4 text-emerald-500" />

              <div>
                <p>
                  {{ item.text }}
                </p>

                <span class="text-slate-400">
                  {{ item.time }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>
