<script setup lang="ts">
import { ref, computed, onMounted } from "vue";

import {
  Video,
  VideoOff,
  Mic,
  MicOff,
  MessageSquare,
  Users,
  Hand,
  BarChart,
  Edit3,
  Settings,
  PhoneOff,
  Send,
  Sparkles,
  Camera,
  Layers,
  Eraser,
} from "lucide-vue-next";

interface LiveClassesProps {
  onGoBack: () => void;
  speakerName?: string;
}

const props = withDefaults(defineProps<LiveClassesProps>(), {
  speakerName: "Marcus Vance",
});

// ===============================
// Session State
// ===============================

const inWaitingRoom = ref(true);

const cameraOn = ref(true);
const micOn = ref(true);

type PanelMode = "chat" | "participants" | "polls" | "whiteboard";

const activePanel = ref<PanelMode>("chat");

const isHandRaised = ref(false);

// ===============================
// Chat State
// ===============================

const chatInput = ref("");

const chatMessages = ref([
  {
    id: 1,
    sender: "Sarah Jenkins",
    message: "Welcome everyone! We are launching in 2 minutes.",
    time: "13:10",
  },
  {
    id: 2,
    sender: "Eleanor",
    message: "Super excited for the spring physics math!",
    time: "13:11",
  },
]);

// ===============================
// Poll State
// ===============================

const pollVoted = ref<number | null>(null);

const pollOptions = ref([
  {
    text: "Underdamped (Elastic spring bounce)",
    votes: 84,
  },
  {
    text: "Overdamped (Smooth, no overshoot)",
    votes: 21,
  },
  {
    text: "Critically damped (Fastest settle)",
    votes: 55,
  },
]);

const totalVotes = computed(() =>
  pollOptions.value.reduce((acc, curr) => acc + curr.votes, 0),
);

// ===============================
// Whiteboard
// ===============================

const canvasRef = ref<HTMLCanvasElement | null>(null);

const isDrawing = ref(false);

const color = ref("#3b82f6");

// Initialize canvas

const initializeCanvas = () => {
  if (activePanel.value === "whiteboard" && canvasRef.value) {
    const canvas = canvasRef.value;

    const ctx = canvas.getContext("2d");

    if (!ctx) return;

    ctx.fillStyle = "#0f172a";

    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.strokeStyle = "rgba(255,255,255,0.1)";
    ctx.lineWidth = 1;

    for (let i = 20; i < canvas.width; i += 40) {
      ctx.beginPath();

      ctx.moveTo(i, 0);

      ctx.lineTo(i, canvas.height);

      ctx.stroke();
    }

    for (let i = 20; i < canvas.height; i += 40) {
      ctx.beginPath();

      ctx.moveTo(0, i);

      ctx.lineTo(canvas.width, i);

      ctx.stroke();
    }
  }
};

// ===============================
// Drawing Functions
// ===============================

const startDrawing = (e: MouseEvent) => {
  isDrawing.value = true;

  draw(e);
};

const stopDrawing = () => {
  isDrawing.value = false;
};

const draw = (e: MouseEvent) => {
  if (!isDrawing.value || !canvasRef.value) return;

  const canvas = canvasRef.value;

  const ctx = canvas.getContext("2d");

  if (!ctx) return;

  const rect = canvas.getBoundingClientRect();

  const x = e.clientX - rect.left;

  const y = e.clientY - rect.top;

  ctx.strokeStyle = color.value;

  ctx.lineWidth = 3;

  ctx.lineCap = "round";

  ctx.lineTo(x, y);

  ctx.stroke();

  ctx.beginPath();

  ctx.moveTo(x, y);
};

const clearWhiteboard = () => {
  if (!canvasRef.value) return;

  const canvas = canvasRef.value;

  const ctx = canvas.getContext("2d");

  if (!ctx) return;

  ctx.fillStyle = "#0f172a";

  ctx.fillRect(0, 0, canvas.width, canvas.height);
};

// ===============================
// Chat Actions
// ===============================

const handleSendChat = () => {
  if (!chatInput.value.trim()) return;

  chatMessages.value.push({
    id: Date.now(),

    sender: "Alex Mercer",

    message: chatInput.value,

    time: "13:12",
  });

  chatInput.value = "";
};

// ===============================
// Poll Actions
// ===============================

const handleVote = (idx: number) => {
  if (pollVoted.value !== null) return;

  pollVoted.value = idx;

  pollOptions.value = pollOptions.value.map((opt, i) => {
    if (i === idx) {
      return {
        ...opt,
        votes: opt.votes + 1,
      };
    }

    return opt;
  });
};

// ===============================
// Lifecycle
// ===============================

onMounted(() => {
  initializeCanvas();
});
</script>

<template>
  <div
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white transition-colors duration-300 pb-12 font-sans"
  >
    <!-- ===============================
     WAITING ROOM
================================ -->

    <div
      v-if="inWaitingRoom"
      class="max-w-4xl mx-auto px-6 pt-16 text-center space-y-8"
    >
      <div class="space-y-2">
        <span
          class="text-xs font-mono font-bold text-red-500 uppercase tracking-widest animate-pulse"
        >
          ● VIRTUAL LOBBY ACTIVE
        </span>

        <h1 class="font-display text-3xl font-bold tracking-tight">
          Design Systems Seminar
        </h1>

        <p class="text-xs text-slate-500">
          Configure your parameters before entering the active session with
          {{ props.speakerName }}.
        </p>
      </div>

      <div
        class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center max-w-2xl mx-auto"
      >
        <!-- CAMERA PREVIEW -->

        <div
          class="relative aspect-video rounded-3xl bg-slate-900 border border-white/5 overflow-hidden shadow-2xl flex items-center justify-center"
        >
          <div
            v-if="cameraOn"
            class="absolute inset-0 flex flex-col justify-between p-4"
          >
            <div
              class="flex justify-between items-center text-white text-[10px] font-mono"
            >
              <span class="bg-emerald-500/85 px-2 py-0.5 rounded font-bold">
                1080P PRO
              </span>

              <span> SECURE_FEED </span>
            </div>

            <div
              class="w-16 h-16 rounded-full bg-blue-500/20 border-2 border-cyan-400 flex items-center justify-center text-cyan-400 mx-auto animate-pulse"
            >
              <Camera class="w-8 h-8" />
            </div>

            <span class="block text-[8px] font-mono text-slate-400">
              FPS REFRESH LOCK: 60HZ
            </span>
          </div>

          <div v-else class="space-y-2 text-slate-400 text-center">
            <VideoOff class="w-10 h-10 mx-auto text-slate-500" />

            <span class="block text-xs font-mono"> Camera Shield Active </span>
          </div>
        </div>

        <!-- HARDWARE CONTROLS -->

        <div class="space-y-6 text-left">
          <h3 class="font-display font-semibold text-sm">Hardware Setup</h3>

          <div class="space-y-3">
            <button
              @click="cameraOn = !cameraOn"
              class="w-full p-4 rounded-xl border text-xs font-bold flex items-center justify-between cursor-pointer border-solid bg-transparent"
              :class="
                cameraOn
                  ? 'bg-emerald-500/10 border-emerald-500 text-emerald-500'
                  : 'bg-rose-500/10 border-rose-500 text-rose-500'
              "
            >
              <div class="flex items-center space-x-2">
                <Video v-if="cameraOn" class="w-4 h-4" />

                <VideoOff v-else class="w-4 h-4" />

                <span>
                  {{ cameraOn ? "CAMERA ENABLED" : "CAMERA MUTED" }}
                </span>
              </div>

              <span class="text-[10px] font-mono"> TOGGLE </span>
            </button>

            <button
              @click="micOn = !micOn"
              class="w-full p-4 rounded-xl border text-xs font-bold flex items-center justify-between cursor-pointer border-solid bg-transparent"
              :class="
                micOn
                  ? 'bg-emerald-500/10 border-emerald-500 text-emerald-500'
                  : 'bg-rose-500/10 border-rose-500 text-rose-500'
              "
            >
              <div class="flex items-center space-x-2">
                <Mic v-if="micOn" class="w-4 h-4" />

                <MicOff v-else class="w-4 h-4" />

                <span>
                  {{ micOn ? "MICROPHONE ACTIVE" : "MICROPHONE MUTED" }}
                </span>
              </div>

              <span class="text-[10px] font-mono"> TOGGLE </span>
            </button>
          </div>

          <div
            class="p-3 bg-slate-100 dark:bg-slate-900 border border-slate-200/10 rounded-2xl text-[10px] font-mono text-slate-400"
          >
            HOST LATENCY: 12MS • BANDWIDTH: HIGH
          </div>
        </div>
      </div>

      <!-- JOIN BUTTONS -->

      <div class="flex justify-center space-x-3 pt-4">
        <button
          @click="props.onGoBack"
          class="px-6 py-3.5 bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-slate-300 rounded-xl font-semibold text-xs cursor-pointer border-none"
        >
          Abort Entry
        </button>

        <button
          @click="inWaitingRoom = false"
          class="px-8 py-3.5 bg-linear-to-r from-blue-600 via-purple-600 to-cyan-500 text-white font-bold rounded-xl text-xs uppercase tracking-wide cursor-pointer border-none"
          id="join-seminar-btn"
        >
          Enter Interactive Room
        </button>
      </div>
    </div>

    <!-- ===============================
     ACTIVE CONFERENCE
================================ -->

    <div v-else class="max-w-7xl mx-auto px-6 pt-6">
      <!-- HEADER -->

      <div class="flex justify-between items-center mb-6">
        <div class="text-left">
          <span
            class="inline-block px-2 py-0.5 bg-rose-500 text-white rounded text-[9px] font-mono font-bold uppercase tracking-wider animate-pulse"
          >
            ● LIVE WORKSHOP
          </span>

          <h2 class="font-display font-bold text-lg mt-1">
            Design Systems at Scale ({{ props.speakerName }} Live)
          </h2>
        </div>

        <button
          @click="inWaitingRoom = true"
          class="px-4 py-2 bg-rose-500 hover:bg-rose-600 text-white font-bold rounded-xl text-xs flex items-center space-x-1 cursor-pointer border-none"
          id="exit-seminar-btn"
        >
          <PhoneOff class="w-3.5 h-3.5" />

          <span> Leave Session </span>
        </button>
      </div>

      <!-- MAIN GRID START -->

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        <!-- LEFT COLUMN START -->

        <div class="lg:col-span-8 flex flex-col space-x-4">
          <div
            class="relative aspect-video rounded-3xl bg-slate-950 border border-slate-200/10 shadow-2xl overflow-hidden flex items-center justify-center"
          >
            <img
              src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=1200"
              alt="Presentation Slide"
              class="w-full h-full object-cover filter brightness-50"
            />

            <div class="absolute inset-0 bg-slate-950/20"></div>

            <div
              class="absolute bottom-4 right-4 w-28 h-20 rounded-2xl bg-slate-900/90 border border-white/10 overflow-hidden shadow-lg flex items-center justify-center font-bold text-white text-xs"
            >
              {{ props.speakerName.charAt(0) }}
            </div>

            <div
              class="absolute top-4 left-4 p-3 bg-slate-950/80 backdrop-blur-md rounded-2xl border border-white/5 text-left text-white max-w-xs space-y-1"
            >
              <span
                class="block text-[8px] font-mono text-cyan-400 font-bold uppercase"
              >
                PRESENTATION FEED
              </span>

              <span class="block text-xs font-semibold leading-tight">
                Deconstructing system variables & interaction layouts
              </span>
            </div>

            <div
              class="absolute bottom-4 left-4 text-[9px] font-mono text-white bg-slate-950/80 backdrop-blur px-3 py-1 rounded-xl"
            >
              <span v-if="isHandRaised" class="text-cyan-400 font-bold">
                ✋ HAND RAISED IN ACTIVE STACK
              </span>
            </div>
          </div>

          <!-- Conference Controls -->

          <div
            class="p-4 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl flex items-center justify-center space-x-3 shadow-sm"
          >
            <button
              @click="micOn = !micOn"
              class="p-3 rounded-2xl border border-solid transition-colors cursor-pointer bg-transparent"
              :class="
                micOn
                  ? 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-white'
                  : 'bg-rose-500 text-white'
              "
            >
              <Mic v-if="micOn" class="w-4 h-4" />

              <MicOff v-else class="w-4 h-4" />
            </button>

            <button
              @click="cameraOn = !cameraOn"
              class="p-3 rounded-2xl border border-solid transition-colors cursor-pointer bg-transparent"
              :class="
                cameraOn
                  ? 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-white'
                  : 'bg-rose-500 text-white'
              "
            >
              <Video v-if="cameraOn" class="w-4 h-4" />

              <VideoOff v-else class="w-4 h-4" />
            </button>

            <button
              @click="isHandRaised = !isHandRaised"
              class="p-3 rounded-2xl border border-solid transition-colors cursor-pointer bg-transparent"
              :class="
                isHandRaised
                  ? 'bg-cyan-500 text-slate-950 font-bold animate-bounce'
                  : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-white'
              "
            >
              <Hand class="w-4 h-4" />
            </button>

            <div class="h-6 w-px bg-slate-200 dark:bg-slate-800"></div>

            <button
              @click="activePanel = 'chat'"
              class="p-3 rounded-2xl"
              :class="
                activePanel === 'chat'
                  ? 'bg-blue-600 text-white'
                  : 'bg-slate-100 dark:bg-slate-800'
              "
            >
              <MessageSquare class="w-4 h-4" />
            </button>

            <button
              @click="activePanel = 'polls'"
              class="p-3 rounded-2xl"
              :class="
                activePanel === 'polls'
                  ? 'bg-blue-600 text-white'
                  : 'bg-slate-100 dark:bg-slate-800'
              "
            >
              <BarChart class="w-4 h-4" />
            </button>

            <button
              @click="activePanel = 'whiteboard'"
              class="p-3 rounded-2xl"
              :class="
                activePanel === 'whiteboard'
                  ? 'bg-blue-600 text-white'
                  : 'bg-slate-100 dark:bg-slate-800'
              "
            >
              <Edit3 class="w-4 h-4" />
            </button>
          </div>
        </div>

        <!-- RIGHT SIDEBAR -->

        <div
          class="lg:col-span-4 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800 rounded-3xl p-5 shadow-sm text-left flex flex-col min-h-100"
        >
          <div
            class="flex items-center justify-between pb-3 border-b border-slate-100 dark:border-slate-800"
          >
            <span class="font-display font-bold text-sm">
              {{
                activePanel === "chat"
                  ? "CHAT STREAM"
                  : activePanel === "polls"
                    ? "ACTIVE SURVEYS"
                    : "SANDBOX DRAWING"
              }}
            </span>

            <span class="text-[10px] font-mono text-slate-400">
              SESSION V3
            </span>
          </div>

          <!-- CHAT PANEL -->

          <div
            v-if="activePanel === 'chat'"
            class="space-y-3 mt-4 flex-1 overflow-y-auto"
          >
            <div
              v-for="msg in chatMessages"
              :key="msg.id"
              class="text-xs p-2.5 bg-slate-50 dark:bg-slate-950/40 rounded-xl"
            >
              <div class="flex justify-between">
                <span class="font-bold">
                  {{ msg.sender }}
                </span>

                <span class="text-[9px] text-slate-400">
                  {{ msg.time }}
                </span>
              </div>

              <p class="text-slate-600 dark:text-slate-400">
                {{ msg.message }}
              </p>
            </div>
          </div>

          <!-- POLLS -->

          <div v-if="activePanel === 'polls'" class="space-y-4 mt-4">
            <div
              class="p-3 bg-indigo-500/10 text-indigo-400 rounded-xl text-xs"
            >
              SURVEY QUESTION: Which damping configuration is ideal?
            </div>

            <button
              v-for="(opt, index) in pollOptions"
              :key="index"
              @click="handleVote(index)"
              :disabled="pollVoted !== null"
              class="w-full p-3 rounded-xl border text-left text-xs relative overflow-hidden"
              :class="
                pollVoted === index
                  ? 'bg-blue-500/10 border-blue-500'
                  : 'bg-slate-50 dark:bg-slate-950 border-slate-200'
              "
            >
              <div class="flex justify-between">
                <span>
                  {{ opt.text }}
                </span>

                <span> {{ Math.round((opt.votes / totalVotes) * 100) }}% </span>
              </div>

              <div
                v-if="pollVoted !== null"
                class="absolute left-0 top-0 bottom-0 bg-blue-500/10"
                :style="{
                  width: Math.round((opt.votes / totalVotes) * 100) + '%',
                }"
              ></div>
            </button>

            <span class="block text-center text-[9px] text-slate-400 font-mono">
              {{ totalVotes }} VOTES TOTAL
            </span>
          </div>

          <!-- WHITEBOARD -->

          <div v-if="activePanel === 'whiteboard'" class="space-y-3 mt-4">
            <div class="flex justify-between text-[10px] font-mono">
              <span> INTERACTIVE SKETCHPAD </span>

              <div class="flex space-x-2">
                <button
                  @click="color = '#3b82f6'"
                  class="w-3 h-3 rounded-full bg-blue-500"
                />

                <button
                  @click="color = '#ec4899'"
                  class="w-3 h-3 rounded-full bg-pink-500"
                />

                <button
                  @click="color = '#22d3ee'"
                  class="w-3 h-3 rounded-full bg-cyan-400"
                />

                <button
                  @click="color = '#10b981'"
                  class="w-3 h-3 rounded-full bg-emerald-500"
                />
              </div>
            </div>

            <div
              class="border rounded-2xl overflow-hidden aspect-video bg-slate-950"
            >
              <canvas
                ref="canvasRef"
                width="280"
                height="160"
                @mousedown="startDrawing"
                @mouseup="stopDrawing"
                @mouseleave="stopDrawing"
                @mousemove="draw"
                class="w-full h-full cursor-crosshair"
              />
            </div>

            <button
              @click="clearWhiteboard"
              class="w-full py-2 bg-slate-100 dark:bg-slate-800 rounded-xl text-xs flex justify-center items-center space-x-2"
            >
              <Eraser class="w-4 h-4" />

              <span> Reset Workspace Sketch </span>
            </button>
          </div>

          <!-- CHAT INPUT -->

          <form
            v-if="activePanel === 'chat'"
            @submit.prevent="handleSendChat"
            class="flex space-x-2 pt-3 mt-auto border-t"
          >
            <input
              v-model="chatInput"
              placeholder="Contribute text..."
              class="flex-1 px-3 py-2 bg-slate-50 dark:bg-slate-950 rounded-xl text-xs"
            />

            <button class="p-2 bg-blue-600 text-white rounded-xl">
              <Send class="w-4 h-4" />
            </button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>
