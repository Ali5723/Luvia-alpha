<script setup lang="ts">
import { ref } from "vue";

import {
  Award,
  Download,
  Linkedin,
  QrCode,
  ShieldCheck,
  Sparkles,
} from "lucide-vue-next";

import type { Certificate } from "../types";

interface Props {
  onGoBack: () => void;
}

const props = defineProps<Props>();

const localCertificates: Certificate[] = [
  {
    id: "cert-1",
    userId: "user-1",
    title: "Interaction Design Architect",
    courseTitle: "Advanced Interaction Design & Spring Physics",
    recipientName: "Alex Mercer",
    dateEarned: "July 12, 2026",
    hash: "LUV-99812-7F3A",
    qrUrl:
      "https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://luvia.edu/verify/LUV-99812-7F3A",
  },
  {
    id: "cert-2",
    userId: "user-1",
    title: "Minimalist Interface Master",
    courseTitle: "Minimalist Interface Design & Spatial Typography",
    recipientName: "Alex Mercer",
    dateEarned: "June 30, 2026",
    hash: "LUV-44312-9A8E",
    qrUrl:
      "https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=https://luvia.edu/verify/LUV-44312-9A8E",
  },
];

const selectedCert = ref<Certificate>(localCertificates[0]);

const isDownloading = ref(false);

const downloadSuccess = ref(false);

function selectCertificate(cert: Certificate) {
  selectedCert.value = cert;
  downloadSuccess.value = false;
}

function handleDownload() {
  isDownloading.value = true;
  downloadSuccess.value = false;

  setTimeout(() => {
    isDownloading.value = false;
    downloadSuccess.value = true;

    setTimeout(() => {
      downloadSuccess.value = false;
    }, 3000);
  }, 2000);
}
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white pb-20"
  >
    <div
      class="absolute top-1/3 left-1/2 -translate-x-1/2 w-full max-w-5xl h-100"
    >
      <div
        class="w-full h-full bg-linear-to-r from-amber-500/10 to-indigo-600/10 blur-[120px] rounded-full opacity-40 animate-pulse-glow"
      />
    </div>

    <div class="max-w-7xl mx-auto px-6 pt-12 relative z-10 space-y-10">
      <!-- Header -->

      <div class="flex flex-col md:flex-row justify-between gap-4">
        <div>
          <button
            @click="props.onGoBack"
            class="text-xs font-mono font-bold text-slate-400"
          >
            ← Back to Dashboard
          </button>

          <h1 class="text-3xl font-bold mt-2">Verified Accreditations</h1>

          <p class="text-xs text-slate-500">
            Preview, download, and share your verified cryptographic digital
            credentials.
          </p>
        </div>

        <div
          class="flex items-center gap-2 px-3 py-2 bg-amber-500/15 rounded-xl text-amber-500 font-mono text-xs"
        >
          <Award class="w-4 h-4" />

          {{ localCertificates.length }}
          ACCREDITATIONS MINTED
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Certificates list -->

        <div class="lg:col-span-5 space-y-4">
          <span class="text-[10px] font-mono text-slate-400">
            SELECT CERTIFICATE TO PREVIEW
          </span>

          <div class="space-y-3">
            <button
              v-for="cert in localCertificates"
              :key="cert.id"
              @click="selectCertificate(cert)"
              class="w-full p-5 rounded-2xl border text-left flex justify-between items-center"
              :class="
                selectedCert.id === cert.id
                  ? 'border-amber-500 bg-amber-500/5'
                  : 'bg-white dark:bg-slate-900 border-slate-100'
              "
            >
              <div>
                <h3 class="text-sm font-bold">
                  {{ cert.title }}
                </h3>

                <p class="text-[10px] text-slate-400">
                  {{ cert.courseTitle }}
                </p>

                <span class="text-[9px] text-slate-400">
                  Minted: {{ cert.dateEarned }}
                </span>
              </div>

              <div
                class="w-8 h-8 rounded-lg flex items-center justify-center bg-slate-100"
              >
                <Award class="w-4 h-4" />
              </div>
            </button>
          </div>
        </div>

        <!-- Preview -->

        <div class="lg:col-span-7 space-y-6">
          <div
            class="p-0.5 bg-linear-to-tr from-amber-500 via-yellow-400 to-indigo-600 rounded-4xl"
          >
            <div
              class="bg-slate-900 text-white rounded-[1.9rem] p-8 md:p-12 space-y-8"
            >
              <div class="flex justify-between">
                <div class="flex gap-2 items-center">
                  <div
                    class="w-8 h-8 rounded-lg bg-amber-500 text-black flex items-center justify-center font-bold"
                  >
                    L
                  </div>

                  <span class="text-xs font-bold"> LUVIA ACADEMY MINT </span>
                </div>

                <span class="text-[9px] text-slate-500">
                  OFFICIAL DOCUMENT
                </span>
              </div>

              <div class="text-center space-y-4">
                <span class="text-sm italic text-amber-400">
                  This is officially certified to
                </span>

                <h2 class="text-4xl font-serif">
                  {{ selectedCert.recipientName }}
                </h2>

                <p class="text-xs text-slate-400">
                  for demonstrating complete proficiency and validating all
                  micro-interaction parameters for:
                </p>

                <h3 class="text-lg font-bold uppercase">
                  {{ selectedCert.courseTitle }}
                </h3>
              </div>

              <div
                class="border-t border-white/5 pt-6 flex justify-between text-[9px] text-slate-500 font-mono"
              >
                <div>
                  <div>MINT AUTHOR: SARAH JENKINS</div>

                  <div>
                    VERIFICATION HASH:
                    {{ selectedCert.hash }}
                  </div>
                </div>

                <div class="text-right">
                  <div>
                    DATE MINTED:
                    {{ selectedCert.dateEarned.toUpperCase() }}
                  </div>

                  <div class="text-amber-500">
                    STATUS: VERIFIED cryptographically
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Tools -->

          <div
            class="p-6 bg-white dark:bg-slate-900 rounded-3xl grid md:grid-cols-12 gap-6"
          >
            <div class="md:col-span-4 flex flex-col items-center">
              <img :src="selectedCert.qrUrl" class="w-28 h-28" />

              <QrCode class="w-10 h-10 text-slate-400 mt-3" />
            </div>

            <div class="md:col-span-8 space-y-4">
              <div class="flex gap-2 items-center">
                <ShieldCheck class="text-emerald-500" />

                <span class="font-semibold">
                  Cryptographic Security Verified
                </span>
              </div>

              <p class="text-xs text-slate-500">
                This digital certification is backed by Luvia Security
                protocols.
              </p>

              <div
                v-if="downloadSuccess"
                class="p-3 bg-emerald-500/10 text-emerald-500 rounded-xl text-xs"
              >
                ✓ Mock Certificate PDF downloaded successfully.
              </div>

              <div class="flex gap-3">
                <button
                  @click="handleDownload"
                  class="flex-1 py-3 bg-slate-950 text-white rounded-xl text-xs font-bold"
                >
                  <div
                    v-if="isDownloading"
                    class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"
                  />

                  <span v-else class="flex items-center justify-center gap-2">
                    <Download class="w-4 h-4" />

                    Download PDF
                  </span>
                </button>

                <a
                  href="https://linkedin.com"
                  target="_blank"
                  class="flex-1 py-3 bg-blue-600 text-white rounded-xl text-xs font-bold flex items-center justify-center gap-2"
                >
                  <Linkedin class="w-4 h-4" />

                  Share on LinkedIn
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
