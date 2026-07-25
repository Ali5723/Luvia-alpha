<script setup lang="ts">
import { ref, watch, nextTick } from "vue";
import {
  Lock,
  Mail,
  User,
  ArrowRight,
  Github,
  Twitter,
  Chrome,
  Sparkles,
  AlertCircle,
} from "lucide-vue-next";

import { dbService } from "../lib/db";
import type { Profile } from "../types";

interface Props {
  onAuthSuccess: (profile: Profile) => void;
  onCancel: () => void;
}

const props = defineProps<Props>();

type AuthMode = "signin" | "signup" | "verify";
type Role = "student" | "instructor";

const mode = ref<AuthMode>("signin");

const email = ref("");
const password = ref("");
const name = ref("");

const pin = ref(["", "", "", "", "", ""]);

const role = ref<Role>("student");

const isLoading = ref(false);
const error = ref("");

const passwordStrength = ref({
  score: 0,
  label: "Weak",
  color: "bg-rose-500",
});

watch(password, (value) => {
  if (!value) {
    passwordStrength.value = {
      score: 0,
      label: "Empty",
      color: "bg-slate-200",
    };
    return;
  }

  let score = 0;

  if (value.length >= 8) score++;
  if (/[A-Z]/.test(value)) score++;
  if (/[0-9]/.test(value)) score++;
  if (/[^A-Za-z0-9]/.test(value)) score++;

  let label = "Weak";
  let color = "bg-rose-500";

  if (score === 2) {
    label = "Moderate";
    color = "bg-amber-500";
  }

  if (score === 3) {
    label = "Strong";
    color = "bg-emerald-500";
  }

  if (score === 4) {
    label = "Apple-Grade Enterprise";
    color = "bg-cyan-500 shadow-md shadow-cyan-500/20";
  }

  passwordStrength.value = {
    score,
    label,
    color,
  };
});

async function handleSubmit() {
  error.value = "";

  if (mode.value === "signin") {
    if (!email.value || !password.value) {
      error.value = "Please fill in all security credentials.";
      return;
    }

    isLoading.value = true;

    try {
      const profile = await dbService.signIn(email.value);

      props.onAuthSuccess(profile);
    } catch (err: any) {
      error.value = err.message || "Credentials match error. Try again.";
    } finally {
      isLoading.value = false;
    }
  } else if (mode.value === "signup") {
    if (!name.value || !email.value || !password.value) {
      error.value = "Complete registration elements required.";
      return;
    }

    if (password.value.length < 8) {
      error.value = "Security standards require at least 8 characters.";
      return;
    }

    isLoading.value = true;

    setTimeout(() => {
      isLoading.value = false;
      mode.value = "verify";
    }, 1000);
  }
}

async function handlePinChange(value: string, index: number) {
  if (isNaN(Number(value))) return;

  pin.value[index] = value.slice(-1);

  if (value && index < 5) {
    await nextTick();

    const next = document.getElementById(
      `pin-${index + 1}`,
    ) as HTMLInputElement;

    next?.focus();
  }
}

async function handleVerify() {
  if (pin.value.includes("")) {
    error.value = "Please input the entire 6-digit confirmation key.";

    return;
  }

  isLoading.value = true;

  try {
    const profile = await dbService.signUp(email.value, name.value, role.value);

    props.onAuthSuccess(profile);
  } catch (err: any) {
    error.value = err.message || "Error executing secure registration.";
  } finally {
    isLoading.value = false;
  }
}

function federated() {
  alert(
    "Federated Auth is in secure-preview container mode. Please register/login with standard credentials.",
  );
}
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-950 flex flex-col items-center justify-center p-6 overflow-hidden"
  >
    <div
      class="absolute top-1/4 left-1/4 w-100 h-100 rounded-full bg-blue-600/10 blur-[120px]"
    />
    <div
      class="absolute bottom-1/4 right-1/4 w-100 h-100 rounded-full bg-purple-600/10 blur-[120px]"
    />

    <div
      class="relative z-10 w-full max-w-md bg-slate-900/40 backdrop-blur-2xl border border-white/10 rounded-3xl p-8 shadow-2xl text-white"
    >
      <button
        @click="props.onCancel"
        class="absolute top-6 right-6 text-xs text-slate-500"
      >
        ESC
      </button>

      <div class="text-center mb-8">
        <div
          class="inline-flex items-center justify-center w-12 h-12 rounded-2xl bg-linear-to-tr from-blue-600 via-purple-600 to-cyan-400 p-[1.5px] mx-auto"
        >
          <div
            class="w-full h-full bg-slate-950 rounded-[14px] flex items-center justify-center text-xl text-cyan-400"
          >
            L
          </div>
        </div>

        <h2 class="text-2xl font-bold mt-4">
          {{
            mode === "signin"
              ? "Welcome back"
              : mode === "signup"
                ? "Initiate New Blueprint"
                : "Confirm Your Identity"
          }}
        </h2>

        <p class="text-xs text-slate-400 mt-2">
          {{
            mode === "signin"
              ? "Re-enter your credentials to stream your active modules."
              : mode === "signup"
                ? "Gain direct access to advanced motion and typographic systems."
                : "Enter standard 6-digit confirmation key to decrypt access."
          }}
        </p>
      </div>

      <div
        v-if="error"
        class="mb-5 p-3 bg-rose-500/10 border border-rose-500/20 rounded-xl text-rose-400 text-xs flex gap-2"
      >
        <AlertCircle class="w-4 h-4" />

        {{ error }}
      </div>

      <form
        v-if="mode !== 'verify'"
        @submit.prevent="handleSubmit"
        class="space-y-4"
      >
        <div v-if="mode === 'signup'">
          <label class="text-[10px] text-slate-400"> FULL NAME </label>

          <div class="relative">
            <User class="absolute left-3 top-3 w-4 h-4 text-slate-500" />

            <input
              v-model="name"
              class="w-full pl-10 py-3 bg-slate-950/60 rounded-xl"
            />
          </div>

          <div class="grid grid-cols-2 gap-2 mt-3">
            <button
              type="button"
              @click="role = 'student'"
              :class="
                role === 'student'
                  ? 'border-cyan-400 text-cyan-400'
                  : 'border-white/5'
              "
              class="border rounded-xl py-2 text-xs"
            >
              Student Account
            </button>

            <button
              type="button"
              @click="role = 'instructor'"
              :class="
                role === 'instructor'
                  ? 'border-cyan-400 text-cyan-400'
                  : 'border-white/5'
              "
              class="border rounded-xl py-2 text-xs"
            >
              Instructor Role
            </button>
          </div>
        </div>

        <div>
          <label class="text-[10px] text-slate-400"> SECURE EMAIL </label>

          <div class="relative">
            <Mail class="absolute left-3 top-3 w-4 h-4" />

            <input
              v-model="email"
              type="email"
              class="w-full pl-10 py-3 bg-slate-950/60 rounded-xl"
            />
          </div>
        </div>

        <div>
          <label class="text-[10px] text-slate-400"> PASSWORD </label>

          <div class="relative">
            <Lock class="absolute left-3 top-3 w-4 h-4" />

            <input
              v-model="password"
              type="password"
              class="w-full pl-10 py-3 bg-slate-950/60 rounded-xl"
            />
          </div>

          <div v-if="mode === 'signup' && password" class="mt-2">
            <div class="flex justify-between text-[10px]">
              <span>SECURITY STANDARDS</span>

              <b class="text-cyan-400">
                {{ passwordStrength.label }}
              </b>
            </div>

            <div class="h-1 bg-slate-800 rounded">
              <div
                class="h-full transition-all"
                :class="passwordStrength.color"
                :style="{
                  width: `${(passwordStrength.score / 4) * 100}%`,
                }"
              />
            </div>
          </div>
        </div>

        <button
          class="w-full py-3 bg-linear-to-r from-blue-600 to-purple-600 rounded-xl flex justify-center gap-2"
          :disabled="isLoading"
        >
          <div
            v-if="isLoading"
            class="w-5 h-5 border-2 border-white border-t-transparent rounded-full animate-spin"
          />

          <template v-else>
            {{
              mode === "signin" ? "Verify Credentials" : "Request Security Code"
            }}

            <ArrowRight class="w-4 h-4" />
          </template>
        </button>
      </form>

      <div v-else class="space-y-6">
        <div class="flex gap-2">
          <input
            v-for="(_, i) in pin"
            :key="i"
            :id="`pin-${i}`"
            maxlength="1"
            v-model="pin[i]"
            @input="handlePinChange(pin[i], i)"
            class="w-12 h-14 bg-slate-950 rounded-xl text-center text-xl"
          />
        </div>

        <button
          @click="handleVerify"
          class="w-full py-3 bg-linear-to-r from-blue-600 to-cyan-500 rounded-xl"
        >
          Decrypt Access Room

          <Sparkles class="inline w-4 h-4" />
        </button>
      </div>

      <div class="mt-8 pt-6 border-t border-white/5 text-center">
        <span class="text-[10px] text-slate-500">
          FEDERATED SIGN-IN OPTIONS
        </span>

        <div class="grid grid-cols-3 gap-3 mt-4">
          <button @click="federated" class="p-3 bg-slate-950 rounded-xl">
            <Github />
          </button>

          <button @click="federated" class="p-3 bg-slate-950 rounded-xl">
            <Chrome />
          </button>

          <button @click="federated" class="p-3 bg-slate-950 rounded-xl">
            <Twitter />
          </button>
        </div>

        <button
          class="mt-5 text-xs"
          @click="mode = mode === 'signin' ? 'signup' : 'signin'"
        >
          {{ mode === "signin" ? "Create credentials" : "Enter workspace" }}
        </button>
      </div>
    </div>
  </div>
</template>
