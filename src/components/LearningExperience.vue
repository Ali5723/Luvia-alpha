<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from "vue";

import {
  Play,
  Pause,
  CheckCircle,
  Download,
  Send,
  Plus,
  Keyboard,
  Maximize,
  Volume2,
  Lock,
  Eye,
  EyeOff,
  Award,
} from "lucide-vue-next";

import confetti from "canvas-confetti";

import type { Course, Lesson, UserComment } from "../types";

interface Props {
  courseId: string;
  courses: Course[];
  activeLessonId?: string;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  completeLesson: [lessonId: string, xpAwarded: number];

  goBack: [];
}>();

const course = computed(
  () => props.courses.find((c) => c.id === props.courseId) ?? props.courses[0],
);

const activeLesson = ref<Lesson | null>(null);

const isPlaying = ref(false);

const currentTime = ref(0);

const duration = ref(120);

const ambientGlow = ref("from-blue-600/20 to-purple-600/20");

const isFocusMode = ref(false);

const notesText = ref("");

const notesList = ref<
  {
    id: number;
    timestamp: string;
    text: string;
  }[]
>([]);

const comments = ref<UserComment[]>([]);

const newComment = ref("");

const showCelebration = ref(false);

const showShortcutsInfo = ref(false);

const videoRef = ref<HTMLVideoElement | null>(null);

watch(
  [() => props.courseId, () => props.activeLessonId, course],
  () => {
    if (!course.value?.lessons) return;

    activeLesson.value =
      course.value.lessons.find((l) => l.id === props.activeLessonId) ??
      course.value.lessons[0];
  },
  {
    immediate: true,
  },
);

watch(activeLesson, (lesson) => {
  if (!lesson) return;

  if (lesson.id.endsWith("l1")) {
    ambientGlow.value = "from-blue-600/30 to-purple-600/30";
  } else if (lesson.id.endsWith("l2")) {
    ambientGlow.value = "from-purple-600/30 to-rose-600/30";
  } else {
    ambientGlow.value = "from-cyan-400/30 to-indigo-600/30";
  }

  if (videoRef.value) {
    videoRef.value.currentTime = 0;

    currentTime.value = 0;
  }
});

function togglePlay() {
  if (!videoRef.value) return;

  if (isPlaying.value) {
    videoRef.value.pause();
  } else {
    videoRef.value.play().catch(() => {});
  }

  isPlaying.value = !isPlaying.value;
}

function handleTimeUpdate() {
  if (!videoRef.value) return;

  currentTime.value = videoRef.value.currentTime;

  if (videoRef.value.duration) {
    duration.value = videoRef.value.duration;
  }
}

function formatTime(seconds: number) {
  const mins = Math.floor(seconds / 60);

  const secs = Math.floor(seconds % 60);

  return `${mins}:${secs < 10 ? "0" : ""}${secs}`;
}

function addNoteAtTime(seconds: number) {
  notesList.value.unshift({
    id: Date.now(),

    timestamp: formatTime(seconds),

    text: `Draft note at ${formatTime(seconds)} - Enter thoughts here...`,
  });
}

function addNote() {
  if (!notesText.value.trim()) return;

  notesList.value.unshift({
    id: Date.now(),

    timestamp: formatTime(currentTime.value),

    text: notesText.value,
  });

  notesText.value = "";
}

function removeNote(id: number) {
  notesList.value = notesList.value.filter((n) => n.id !== id);
}

function handleAddComment() {
  if (!newComment.value.trim()) return;

  comments.value.push({
    id: `comment-${Date.now()}`,

    authorName: "Alex Mercer",

    authorAvatar:
      "https://images.unsplash.com/photo-1535713875002-d1d0cf377fde",

    content: newComment.value,

    timestamp: "Just now",

    reactions: [
      {
        emoji: "🔥",
        count: 0,
      },
    ],
  });

  newComment.value = "";
}

function toggleReaction(commentId: string, emoji: string) {
  const comment = comments.value.find((c) => c.id === commentId);

  if (!comment) return;

  const reaction = comment.reactions.find((r) => r.emoji === emoji);

  if (reaction) {
    reaction.count += reaction.userReacted ? -1 : 1;

    reaction.userReacted = !reaction.userReacted;
  }
}

function triggerCompletion() {
  if (!activeLesson.value) return;

  confetti({
    particleCount: 150,

    spread: 80,

    origin: {
      y: 0.6,
    },
  });

  showCelebration.value = true;

  activeLesson.value.isCompleted = true;

  emit("completeLesson", activeLesson.value.id, activeLesson.value.xp);
}

function selectNewLesson(lesson: Lesson) {
  if (lesson.isLocked) return;

  activeLesson.value = lesson;
}

function handleKeys(e: KeyboardEvent) {
  if (
    document.activeElement?.tagName === "INPUT" ||
    document.activeElement?.tagName === "TEXTAREA"
  )
    return;

  if (e.code === "Space") {
    e.preventDefault();

    togglePlay();
  }

  if (e.key.toLowerCase() === "f") {
    e.preventDefault();

    isFocusMode.value = !isFocusMode.value;
  }

  if (e.key.toLowerCase() === "n") {
    e.preventDefault();

    addNoteAtTime(Math.floor(videoRef.value?.currentTime ?? currentTime.value));
  }
}

onMounted(() => {
  window.addEventListener("keydown", handleKeys);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeys);
});
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white transition-colors duration-300 pb-20 font-sans"
  >
    <!-- Ambient background -->
    <div
      class="absolute top-1/4 left-1/2 -translate-x-1/2 w-full max-w-5xl h-112.5 pointer-events-none z-0"
    >
      <div
        :class="[
          'w-full h-full bg-linear-to-r blur-[120px] transition-all duration-1000 rounded-3xl opacity-50',
          ambientGlow,
        ]"
      />
    </div>

    <!-- Loading state -->

    <div
      v-if="!course || !activeLesson"
      class="min-h-screen flex flex-col items-center justify-center"
    >
      <h2 class="font-bold text-xl">Module session initializing...</h2>

      <button
        class="mt-4 px-4 py-2 bg-blue-600 text-white rounded-xl"
        @click="emit('goBack')"
      >
        Return
      </button>
    </div>

    <div
      v-else
      class="max-w-7xl mx-auto px-6 pt-8 relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8"
    >
      <!-- LEFT COLUMN -->

      <div class="lg:col-span-8 space-y-6">
        <!-- Header -->

        <div class="flex items-center justify-between">
          <button
            class="text-xs font-mono font-bold text-slate-500"
            @click="emit('goBack')"
          >
            ← RETURN TO LANDSCAPE
          </button>

          <div class="flex gap-3">
            <button
              @click="isFocusMode = !isFocusMode"
              :class="[
                'flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs border',
                isFocusMode
                  ? 'bg-blue-600 text-white'
                  : 'bg-white dark:bg-slate-900',
              ]"
            >
              <EyeOff v-if="isFocusMode" class="w-3.5 h-3.5" />

              <Eye v-else class="w-3.5 h-3.5" />

              <span>
                {{ isFocusMode ? "FOCUS MODE ACTIVE" : "FOCUS MODE" }}
              </span>
            </button>

            <button
              class="p-2 rounded-xl bg-white dark:bg-slate-900"
              @click="showShortcutsInfo = !showShortcutsInfo"
            >
              <Keyboard class="w-4 h-4" />
            </button>
          </div>
        </div>

        <!-- Keyboard help -->

        <div
          v-if="showShortcutsInfo"
          class="p-4 bg-slate-900 text-white rounded-2xl text-xs"
        >
          <div class="flex justify-between">
            <b class="text-cyan-400"> KEYBOARD POWER ACTIONS </b>

            <button @click="showShortcutsInfo = false">✕</button>
          </div>

          <div class="grid grid-cols-3 gap-2 mt-3">
            <div>
              <kbd>Space</kbd>
              Play/Pause
            </div>

            <div>
              <kbd>F</kbd>
              Focus
            </div>

            <div>
              <kbd>N</kbd>
              Note
            </div>
          </div>
        </div>

        <!-- VIDEO -->

        <div
          class="relative aspect-video rounded-3xl overflow-hidden bg-black group"
        >
          <video
            ref="videoRef"
            :src="activeLesson.videoUrl"
            class="w-full h-full object-cover cursor-pointer"
            @click="togglePlay"
            @timeupdate="handleTimeUpdate"
          />

          <!-- controls -->

          <div
            class="absolute inset-0 flex flex-col justify-end p-6 bg-linear-to-t from-black/80 opacity-0 group-hover:opacity-100 transition"
          >
            <!-- timeline -->

            <div
              class="h-1 bg-white/20 rounded cursor-pointer"
              @click="
                (e) => {
                  const target = e.currentTarget as HTMLElement;
                  const rect = target.getBoundingClientRect();
                  const percent = (e.clientX - rect.left) / rect.width;
                  if (videoRef) videoRef.currentTime = percent * duration;
                }
              "
            >
              <div
                class="h-full bg-linear-to-r from-blue-500 to-cyan-400"
                :style="{
                  width: `${(currentTime / duration) * 100}%`,
                }"
              />
            </div>

            <div class="flex justify-between items-center text-white mt-4">
              <div class="flex items-center gap-4">
                <button @click="togglePlay">
                  <Pause v-if="isPlaying" class="w-5 h-5" />

                  <Play v-else class="w-5 h-5" />
                </button>

                <span class="font-mono text-xs">
                  {{ formatTime(currentTime) }}

                  /

                  {{ formatTime(duration) }}
                </span>
              </div>

              <div class="flex items-center gap-4">
                <Volume2 class="w-4 h-4" />

                <span> {{ activeLesson.xp }} XP </span>

                <Maximize
                  class="cursor-pointer"
                  @click="videoRef?.requestFullscreen()"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- Lesson info -->

        <div
          class="p-5 bg-white dark:bg-slate-900 rounded-3xl flex justify-between items-center"
        >
          <div>
            <span class="text-xs text-slate-400"> ACTIVE CHAPTER MODULE </span>

            <h2 class="font-bold text-lg">
              {{ activeLesson.title }}
            </h2>

            <p class="text-xs text-slate-500">
              Unlocks {{ activeLesson.xp }} XP
            </p>
          </div>

          <button
            @click="triggerCompletion"
            :class="[
              'px-5 py-3 rounded-xl font-bold text-xs',
              activeLesson.isCompleted
                ? 'bg-emerald-500/10 text-emerald-500'
                : 'bg-blue-600 text-white',
            ]"
          >
            <CheckCircle class="w-4 h-4" />

            {{
              activeLesson.isCompleted
                ? "MODULE COMPLETED"
                : "VALIDATE COMPLETION"
            }}
          </button>
        </div>

        <!-- hide below when focus mode -->

        <div v-if="!isFocusMode">
          <!-- Part 2B continues here -->
        </div>
      </div>

      <!-- RIGHT SIDEBAR -->

      <div v-if="!isFocusMode" class="lg:col-span-4">
        <div class="p-5 bg-white dark:bg-slate-900 rounded-3xl sticky top-24">
          <div class="flex justify-between mb-4">
            <b> Syllabus Index </b>

            <span class="text-xs text-slate-400">
              {{ course.lessons.length }}
              LESSONS
            </span>
          </div>

          <div class="space-y-2">
            <button
              v-for="(lesson, index) in course.lessons"
              :key="lesson.id"
              @click="selectNewLesson(lesson)"
              :disabled="lesson.isLocked"
              :class="[
                'w-full flex justify-between p-3 rounded-xl text-left',

                activeLesson.id === lesson.id
                  ? 'bg-blue-500/10 text-blue-600'
                  : '',
              ]"
            >
              <div>
                <span class="text-xs">
                  {{ String(index + 1).padStart(2, "0") }}

                  {{ lesson.title }}
                </span>

                <div class="text-xs text-slate-400">
                  {{ lesson.duration }}
                  •
                  {{ lesson.xp }} XP
                </div>
              </div>

              <Lock v-if="lesson.isLocked" class="w-4 h-4" />

              <CheckCircle
                v-else-if="lesson.isCompleted"
                class="w-4 h-4 text-emerald-500"
              />
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
