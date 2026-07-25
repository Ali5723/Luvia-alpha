<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'

import type {
  Course,
  StudentProgress,
  Voucher,
  LiveClass,
  Profile,
  PlatformSettings
} from './types.ts'

import { dbService } from './lib/db.ts'

// Components
import Navigation from './components/Navigation.vue'
import LandingPage from './components/LandingPage.vue'
import AuthPage from './components/AuthPage.vue'
import StudentDashboard from './components/StudentDashboard.vue'
import CourseDetails from './components/CourseDetails.vue'
import LearningExperience from './components/LearningExperience.vue'
import AssignmentsPage from './components/AssignmentsPage.vue'
import CertificatesPage from './components/CertificatesPage.vue'
import LiveClasses from './components/LiveClasses.vue'
import AdminDashboard from './components/AdminDashboard.vue'
import PlatformSetup from './components/PlatformSetup.vue'

// State
const currentView = ref('landing')
const selectedCourseId = ref('')
const selectedLessonId = ref('')

const isSystemEmpty = ref<boolean | null>(null)
const isLoading = ref(true)
const platformSettings = ref<PlatformSettings | null>(null)

const currentUser = ref<Profile | null>(null)
const isAuthenticated = ref(false)
const pendingView = ref<string | null>(null)

const courses = ref<Course[]>([])
const liveClasses = ref<LiveClass[]>([])
const vouchers = ref<Voucher[]>([])
const isDarkMode = ref(true)

async function initializePlatform() {
  isLoading.value = true

  try {
    const empty = await dbService.isSystemEmpty()
    isSystemEmpty.value = empty

    if (!empty) {
      const [loadedCourses, loadedLive, loadedVouchers, settings] =
        await Promise.all([
          dbService.getCourses(),
          dbService.getLiveClasses(),
          dbService.getVouchers(),
          dbService.getSettings()
        ])

      courses.value = loadedCourses
      liveClasses.value = loadedLive
      vouchers.value = loadedVouchers
      platformSettings.value = settings

      const cachedUserId = localStorage.getItem('luvia_active_user_id')

      if (cachedUserId) {
        const profile = await dbService.getProfile(cachedUserId)

        if (profile) {
          currentUser.value = profile
          isAuthenticated.value = true
        }
      }
    }
  } catch (err) {
    console.error(err)
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  initializePlatform()
})

watch(isDarkMode, dark => {
  document.documentElement.classList.toggle('dark', dark)
})

async function refreshData() {
  try {
    const [loadedCourses, loadedLive, loadedVouchers, settings] =
      await Promise.all([
        dbService.getCourses(),
        dbService.getLiveClasses(),
        dbService.getVouchers(),
        dbService.getSettings()
      ])

    courses.value = loadedCourses
    liveClasses.value = loadedLive
    vouchers.value = loadedVouchers
    platformSettings.value = settings

    if (currentUser.value) {
      const profile = await dbService.getProfile(currentUser.value.id)

      if (profile) {
        currentUser.value = profile
      }
    }
  } catch (err) {
    console.error(err)
  }
}

async function handleSetupComplete() {
  isSystemEmpty.value = false
  await refreshData()
  currentView.value = 'landing'
}

function navigateWithAuth(view: string) {
  const publicViews = ['landing', 'coursedetails']

  if (!isAuthenticated.value && !publicViews.includes(view)) {
    pendingView.value = view
    currentView.value = 'auth'
    return
  }

  currentView.value = view
}

async function handleAuthSuccess(profile: Profile) {
  currentUser.value = profile
  isAuthenticated.value = true

  localStorage.setItem('luvia_active_user_id', profile.id)

  await refreshData()

  if (pendingView.value) {
    currentView.value = pendingView.value
    pendingView.value = null
  } else {
    currentView.value = 'dashboard'
  }
}

function handleSignOut() {
  currentUser.value = null
  isAuthenticated.value = false

  localStorage.removeItem('luvia_active_user_id')

  currentView.value = 'landing'
}

function goBackToLanding() {
  currentView.value = 'landing'
}

function getActiveProfile(): Profile {
  if (!currentUser.value) {
    throw new Error('No active profile')
  }

  return currentUser.value
}

async function handleCompleteLesson(
  lessonId: string,
  xpAwarded: number
) {
  if (!currentUser.value) return

  try {
    currentUser.value = await dbService.updateProfileProgress(
      currentUser.value.id,
      xpAwarded
    )
  } catch (err) {
    console.error(err)
  }
}

async function handleCompleteQuiz(xpAwarded: number) {
  if (!currentUser.value) return

  try {
    currentUser.value = await dbService.updateProfileProgress(
      currentUser.value.id,
      xpAwarded
    )
  } catch (err) {
    console.error(err)
  }
}

async function handleAddVoucher(voucher: Voucher) {
  await dbService.createVoucher(voucher)
  await refreshData()
}

async function handleDeleteVoucher(code: string) {
  await dbService.deleteVoucher(code)
  await refreshData()
}

const derivedProgress = computed<StudentProgress>(() => {
  if (!currentUser.value) {
    return {
      currentStreak: 1,
      totalXp: 0,
      coursesCompleted: 0,
      currentLevel: 1
    }
  }

  return {
    currentStreak: currentUser.value.currentStreak,
    totalXp: currentUser.value.totalXp,
    currentLevel: currentUser.value.currentLevel,
    coursesCompleted: 0
  }
})
</script>

<template>
  <!-- Loading -->
  <div
    v-if="isLoading"
    class="min-h-screen bg-slate-950 flex items-center justify-center text-white"
  >
    <div class="text-center space-y-4">
      <div
        class="w-12 h-12 border-2 border-cyan-400 border-t-transparent rounded-full animate-spin mx-auto"
      />
      <span
        class="text-xs uppercase tracking-widest text-slate-500 animate-pulse"
      >
        Initializing Luvia secure sandbox environment...
      </span>
    </div>
  </div>

  <!-- First Setup -->
  <PlatformSetup
    v-else-if="isSystemEmpty"
    @setupComplete="handleSetupComplete"
  />

  <!-- Main App -->
  <div
    v-else
    class="min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white flex flex-col transition-colors"
  >
    <Navigation
      v-if="currentView !== 'auth'"
      :currentView="currentView"
      :setView="navigateWithAuth"
      :progress="derivedProgress"
      :isDarkMode="isDarkMode"
      :setIsDarkMode="(dark: boolean) => { isDarkMode = dark }"
      :currentUser="currentUser"
      :onSignOut="handleSignOut"
      @navigate="navigateWithAuth"
      @toggleDark="isDarkMode = !isDarkMode"
    />

    <div class="flex-1">
      <LandingPage
        v-if="currentView === 'landing'"
        @selectCourse="
          id => {
            selectedCourseId = id
            currentView = 'coursedetails'
          }
        "
        @startLearning="navigateWithAuth('dashboard')"
      />

      <AuthPage
        v-else-if="currentView === 'auth'"
        @authSuccess="handleAuthSuccess"
        @cancel="
          () => {
            currentView = 'landing'
            pendingView = null
          }
        "
      />

      <CourseDetails
        v-else-if="currentView === 'coursedetails'"
        :courseId="selectedCourseId"
        :courses="courses"
      />

      <StudentDashboard
        v-else-if="currentView === 'dashboard' && currentUser"
        :currentUser="getActiveProfile()"
        :courses="courses"
        :liveClasses="liveClasses"
      />

      <LearningExperience
        v-else-if="currentView === 'learning'"
        :courseId="selectedCourseId"
        :courses="courses"
        :activeLessonId="selectedLessonId"
        @completeLesson="handleCompleteLesson"
      />

      <AssignmentsPage
        v-else-if="currentView === 'assignments'"
        :onQuizComplete="handleCompleteQuiz"
        :onGoBack="goBackToLanding"
      />

      <CertificatesPage
        v-else-if="currentView === 'certificates'"
        :onGoBack="goBackToLanding"
      />

      <LiveClasses
        v-else-if="currentView === 'live'"
        :speakerName="liveClasses[0]?.speaker || 'Marcus Vance'"
        :onGoBack="goBackToLanding"
      />

      <AdminDashboard
        v-else-if="currentView === 'admin'"
        :currentUser="currentUser!"
        @refreshCourses="refreshData"
      />
    </div>
  </div>
</template>
