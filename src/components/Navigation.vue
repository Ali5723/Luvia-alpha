<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from "vue";

import {
  Compass,
  LayoutDashboard,
  CheckSquare,
  Award,
  Radio,
  ShieldAlert,
  Sun,
  Moon,
  Bell,
  Flame,
  Zap,
  Menu,
  X,
  LogOut,
} from "lucide-vue-next";

import type { StudentProgress, Profile, PlatformSettings } from "../types";

import { dbService } from "../lib/db";

interface Props {
  currentView: string;
  setView: (view: string) => void;
  progress: StudentProgress;
  isDarkMode: boolean;
  setIsDarkMode: (dark: boolean) => void;
  currentUser: Profile | null;
  onSignOut: () => void;
}

const props = defineProps<Props>();

// -------------------------
// State
// -------------------------

const mobileOpen = ref(false);

const notificationOpen = ref(false);

const unreadNotifications = ref(1);

const platformSettings = ref<PlatformSettings | null>(null);

// -------------------------
// Load platform settings
// -------------------------

const loadSettings = async () => {
  try {
    const settings = await dbService.getSettings();

    platformSettings.value = settings;
  } catch (e) {
    console.error("Unable to load platform settings", e);
  }
};

onMounted(() => {
  loadSettings();

  window.addEventListener("platformSettingsUpdated", loadSettings);
});

onUnmounted(() => {
  window.removeEventListener("platformSettingsUpdated", loadSettings);
});

// -------------------------
// User Role Permissions
// -------------------------

const isPrivileged = computed(() => {
  return (
    props.currentUser &&
    ["admin", "instructor", "ta"].includes(props.currentUser.role)
  );
});

// -------------------------
// Navigation Items
// -------------------------

const baseNavItems = [
  {
    id: "landing",
    label: "Explore",
    icon: Compass,
  },

  {
    id: "dashboard",
    label: "Dashboard",
    icon: LayoutDashboard,
  },

  {
    id: "assignments",
    label: "Assignments",
    icon: CheckSquare,
  },

  {
    id: "certificates",
    label: "Certificates",
    icon: Award,
  },

  {
    id: "live",
    label: "Live Seminar",
    icon: Radio,
  },
];

const navItems = computed(() => {
  if (isPrivileged.value) {
    return [
      ...baseNavItems,

      {
        id: "admin",
        label: "Admin Terminal",
        icon: ShieldAlert,
      },
    ];
  }

  return baseNavItems;
});

// -------------------------
// Notifications
// -------------------------

const notifications = computed(() => [
  {
    id: 1,

    text: `Welcome to ${
      platformSettings.value?.platformName || "Luvia"
    }! Get started by exploring course syllabi.`,

    type: "info",
  },
]);
</script>

<template>
  <nav
    class="sticky top-0 z-50 w-full px-4 py-3 bg-white/70 dark:bg-slate-950/70 backdrop-blur-xl border-b border-slate-100 dark:border-slate-900 transition-all duration-300"
  >
    <div class="max-w-7xl mx-auto flex items-center justify-between">
      <!-- Logo -->

      <button
        @click="props.setView('landing')"
        class="flex items-center space-x-3 group text-left cursor-pointer"
        id="nav-logo-btn"
      >
        <div
          class="relative flex items-center justify-center w-10 h-10 rounded-xl bg-linear-to-tr from-blue-600 via-purple-600 to-cyan-400 p-0.5 transition-transform duration-500 group-hover:rotate-12"
        >
          <div
            class="flex items-center justify-center w-full h-full bg-white dark:bg-slate-950 rounded-[10px]"
          >
            <span
              class="font-display font-bold text-xl bg-linear-to-r from-blue-600 via-purple-600 to-cyan-500 bg-clip-text text-transparent"
            >
              {{ (platformSettings?.platformName || "Luvia").charAt(0) }}
            </span>
          </div>
        </div>

        <div>
          <span
            class="font-display font-bold text-lg tracking-tight text-slate-900 dark:text-white"
          >
            {{ platformSettings?.platformName || "Luvia" }}
          </span>

          <span
            class="block text-[9px] font-mono tracking-widest text-blue-600 dark:text-cyan-400 font-bold uppercase"
          >
            PRO PLATFORM
          </span>
        </div>
      </button>

      <!-- Desktop Navigation -->

      <div
        class="hidden lg:flex items-center space-x-1 bg-slate-100/80 dark:bg-slate-900/50 p-1.5 rounded-2xl border border-slate-200/20"
      >
        <button
          v-for="item in navItems"
          :key="item.id"
          @click="
            props.setView(item.id);
            mobileOpen = false;
          "
          class="relative flex items-center space-x-2 px-3.5 py-2 rounded-xl text-sm font-medium transition-all duration-300 cursor-pointer"
          :class="
            props.currentView === item.id
              ? 'bg-white dark:bg-slate-800 text-slate-900 dark:text-white shadow-sm'
              : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 hover:dark:text-white hover:bg-white/40 hover:dark:bg-slate-800/20'
          "
        >
          <component
            :is="item.icon"
            class="w-4 h-4"
            :class="
              props.currentView === item.id
                ? 'text-blue-600 dark:text-cyan-400'
                : ''
            "
          />

          <span>
            {{ item.label }}
          </span>
        </button>
      </div>

      <!-- Right Side -->

      <div class="flex items-center space-x-3">
        <!-- User Stats -->

        <template v-if="props.currentUser">
          <div
            class="hidden sm:flex items-center space-x-1.5 px-3 py-1.5 bg-amber-50 dark:bg-amber-950/30 text-amber-700 dark:text-amber-400 rounded-xl font-mono text-xs font-bold"
          >
            <Flame
              class="w-4 h-4 text-amber-500 fill-amber-500 animate-pulse"
            />

            <span> {{ props.currentUser.currentStreak }} DAY STREAK </span>
          </div>

          <div
            class="hidden sm:flex items-center space-x-1.5 px-3 py-1.5 bg-indigo-50 dark:bg-indigo-950/30 text-indigo-700 dark:text-indigo-400 rounded-xl font-mono text-xs font-bold"
          >
            <Zap class="w-4 h-4 text-indigo-500 fill-indigo-500" />

            <span> {{ props.currentUser.totalXp }} XP </span>
          </div>
        </template>

        <!-- Theme -->

        <button
          @click="props.setIsDarkMode(!props.isDarkMode)"
          class="p-2 text-slate-600 dark:text-slate-400 bg-slate-50 dark:bg-slate-900 rounded-xl cursor-pointer"
          id="theme-toggle"
        >
          <Sun v-if="props.isDarkMode" class="w-4.5 h-4.5 text-amber-400" />

          <Moon v-else class="w-4.5 h-4.5 text-blue-600" />
        </button>

        <!-- Notifications -->

        <div class="relative">
          <button
            @click="
              notificationOpen = !notificationOpen;
              unreadNotifications = 0;
            "
            class="relative p-2 text-slate-600 dark:text-slate-400 bg-slate-50 dark:bg-slate-900 rounded-xl cursor-pointer"
          >
            <Bell class="w-4.5 h-4.5" />

            <span
              v-if="unreadNotifications > 0"
              class="absolute top-1 right-1 w-2 h-2 bg-rose-500 rounded-full animate-ping"
            />
          </button>

          <!-- Notification Drawer -->

          <div
            v-if="notificationOpen"
            class="absolute right-0 mt-3 w-80 p-4 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800 rounded-2xl shadow-xl z-50"
          >
            <div class="flex items-center justify-between pb-2 mb-2 border-b">
              <span class="font-display font-semibold text-sm">
                Recent Updates
              </span>

              <button @click="notificationOpen = false">
                <X class="w-4 h-4" />
              </button>
            </div>

            <div class="space-y-3 max-h-60 overflow-y-auto">
              <div
                v-for="n in notifications"
                :key="n.id"
                class="p-2.5 rounded-xl text-xs border-l-2 border-blue-500 bg-blue-50/20 dark:bg-blue-950/10"
              >
                {{ n.text }}
              </div>
            </div>
          </div>
        </div>

        <!-- User Profile -->

        <template v-if="props.currentUser">
          <div class="flex items-center space-x-2">
            <button
              @click="props.setView('dashboard')"
              class="flex items-center space-x-2 p-1.5 bg-slate-50 dark:bg-slate-900 rounded-2xl cursor-pointer"
            >
              <div
                class="w-7.5 h-7.5 rounded-xl bg-linear-to-tr from-blue-600 to-purple-600 flex items-center justify-center font-bold text-white text-xs"
              >
                {{ props.currentUser.name.charAt(0) }}
              </div>

              <div class="hidden md:block text-left pr-2">
                <span class="block text-xs font-semibold">
                  {{ props.currentUser.name }}
                </span>

                <span
                  class="block text-[9px] font-mono text-slate-400 uppercase"
                >
                  {{ props.currentUser.role }}
                </span>
              </div>
            </button>

            <button
              @click="props.onSignOut"
              class="p-2 text-slate-400 hover:text-rose-500 bg-slate-50 dark:bg-slate-900 rounded-xl cursor-pointer"
            >
              <LogOut class="w-4.5 h-4.5" />
            </button>
          </div>
        </template>

        <!-- Login -->

        <button
          v-else
          @click="props.setView('auth')"
          class="px-4 py-2 bg-blue-600 hover:bg-blue-500 text-white rounded-xl text-xs font-bold uppercase cursor-pointer"
        >
          Sign In
        </button>

        <!-- Mobile Toggle -->

        <button
          @click="mobileOpen = !mobileOpen"
          class="lg:hidden p-2 bg-slate-50 dark:bg-slate-900 rounded-xl cursor-pointer"
        >
          <Menu v-if="!mobileOpen" class="w-5 h-5" />

          <X v-else class="w-5 h-5" />
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->

    <div
      v-if="mobileOpen"
      class="lg:hidden mt-3 p-3 bg-white dark:bg-slate-900 border rounded-2xl shadow-lg"
    >
      <button
        v-for="item in navItems"
        :key="item.id"
        @click="
          props.setView(item.id);
          mobileOpen = false;
        "
        class="flex items-center space-x-3 w-full px-4 py-2.5 rounded-xl text-sm font-medium cursor-pointer"
        :class="
          props.currentView === item.id
            ? 'bg-blue-500/10 text-blue-600 dark:text-cyan-400'
            : 'text-slate-600 dark:text-slate-400'
        "
      >
        <component :is="item.icon" class="w-4.5 h-4.5" />

        <span>
          {{ item.label }}
        </span>
      </button>
    </div>
  </nav>
</template>
