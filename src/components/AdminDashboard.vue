<script setup lang="ts">
import { ref, computed, onMounted } from "vue";

import {
  ShieldAlert,
  TrendingUp,
  Users,
  Award,
  Tag,
  Trash2,
  Plus,
  Search,
  Lock,
  Unlock,
  Key,
  FileText,
  DollarSign,
  Eye,
  CheckCircle,
  Clock,
  BookOpen,
  Settings,
  HelpCircle,
  MessageSquare,
  Volume2,
  ListFilter,
  CheckSquare,
  Tv,
} from "lucide-vue-next";

import type {
  Course,
  Voucher,
  Profile,
  TAAssignment,
  FAQ,
  Testimonial,
  Announcement,
  PlatformSettings,
  Lesson,
} from "../types";

import { dbService } from "../lib/db";

interface Props {
  currentUser: Profile;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: "goBack"): void;
  (e: "refreshCourses"): void;
}>();

/* ----------------------------------------------------
   Tabs
-----------------------------------------------------*/

const activeTab = ref<
  | "overview"
  | "courses"
  | "staff"
  | "vouchers"
  | "branding"
  | "announcements"
  | "faqs"
>("overview");

/* ----------------------------------------------------
   Database State
-----------------------------------------------------*/

const courses = ref<Course[]>([]);
const profiles = ref<Profile[]>([]);
const vouchers = ref<Voucher[]>([]);
const faqs = ref<FAQ[]>([]);
const testimonials = ref<Testimonial[]>([]);
const announcements = ref<Announcement[]>([]);
const platformSettings = ref<PlatformSettings | null>(null);

/* ----------------------------------------------------
   Search
-----------------------------------------------------*/

const searchQuery = ref("");

/* ----------------------------------------------------
   Course Form
-----------------------------------------------------*/

const courseTitle = ref("");
const courseSubtitle = ref("");
const coursePrice = ref("");
const courseDifficulty = ref<"Beginner" | "Intermediate" | "Advanced">(
  "Beginner",
);

const courseCategory = ref("Design Engineering");
const courseDuration = ref("8h 15m");
const courseDescription = ref("");
const courseInstructorId = ref("");

/* ----------------------------------------------------
   Lesson Form
-----------------------------------------------------*/

const selectedCourseForLesson = ref("");

const lessonTitle = ref("");
const lessonDuration = ref("15:00");

const lessonVideoUrl = ref(
  "https://storage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4",
);

const lessonXp = ref("150");

/* ----------------------------------------------------
   Voucher Form
-----------------------------------------------------*/

const voucherCode = ref("");
const voucherDiscount = ref("20");

/* ----------------------------------------------------
   Announcement Form
-----------------------------------------------------*/

const announcementTitle = ref("");
const announcementContent = ref("");

/* ----------------------------------------------------
   FAQ Form
-----------------------------------------------------*/

const faqQuestion = ref("");
const faqAnswer = ref("");

/* ----------------------------------------------------
   Testimonials
-----------------------------------------------------*/

const testiName = ref("");
const testiComment = ref("");
const testiRating = ref("5");

/* ----------------------------------------------------
   Branding
-----------------------------------------------------*/

const whatsapp = ref("");
const pName = ref("");
const hTitle = ref("");
const hSubtitle = ref("");

/* ----------------------------------------------------
   TA Assignment
-----------------------------------------------------*/

const taUserId = ref("");
const taCourseId = ref("");

const taPermissions = ref<string[]>(["announcements"]);

/* ----------------------------------------------------
   Load Dashboard
-----------------------------------------------------*/

const loadData = async () => {
  try {
    const [
      liveCourses,
      liveProfiles,
      liveVouchers,
      liveFaqs,
      liveTestimonials,
      liveAnnouncements,
      liveSettings,
    ] = await Promise.all([
      dbService.getCourses(),
      dbService.listProfiles(),
      dbService.getVouchers(),
      dbService.getFaqs(),
      dbService.getTestimonials(),
      dbService.getAnnouncements(),
      dbService.getSettings(),
    ]);

    courses.value = liveCourses;
    profiles.value = liveProfiles;
    vouchers.value = liveVouchers;
    faqs.value = liveFaqs;
    testimonials.value = liveTestimonials;
    announcements.value = liveAnnouncements;
    platformSettings.value = liveSettings;

    whatsapp.value = liveSettings.whatsappNumber;
    pName.value = liveSettings.platformName;
    hTitle.value = liveSettings.heroTitle;
    hSubtitle.value = liveSettings.heroSubtitle;
  } catch (err) {
    console.error(err);
  }
};

onMounted(loadData);

/* ----------------------------------------------------
   Permissions
-----------------------------------------------------*/

const isSuperAdmin = computed(() => props.currentUser.role === "admin");

const isInstructor = computed(() => props.currentUser.role === "instructor");

const isTA = computed(() => props.currentUser.role === "ta");

/* ----------------------------------------------------
   Visible Courses
-----------------------------------------------------*/

const visibleCourses = computed(() => {
  return courses.value.filter((course) => {
    if (isSuperAdmin.value) return true;

    if (isInstructor.value) {
      return course.instructor?.id === props.currentUser.id;
    }

    if (isTA.value) {
      return true;
    }

    return false;
  });
});

/* ----------------------------------------------------
   TA Permission Toggle
-----------------------------------------------------*/

const toggleTaPermission = (permission: string) => {
  if (taPermissions.value.includes(permission)) {
    taPermissions.value = taPermissions.value.filter((p) => p !== permission);
  } else {
    taPermissions.value.push(permission);
  }
};

/* ----------------------------------------------------
   Course Management
-----------------------------------------------------*/

const handleCreateCourse = async () => {
  if (!courseTitle.value.trim() || !coursePrice.value) {
    alert("Course Title and tuition fee required.");
    return;
  }

  try {
    const instructorId = isSuperAdmin.value
      ? courseInstructorId.value || props.currentUser.id
      : props.currentUser.id;

    await dbService.createCourse({
      title: courseTitle.value,
      subtitle: courseSubtitle.value || "High-fidelity educational modules.",
      duration: courseDuration.value,
      xpReward: 1000,
      coverImage:
        "https://images.unsplash.com/photo-1618005198143-e5283b519a7f?auto=format&fit=crop&q=80&w=1200",
      category: courseCategory.value,
      description: courseDescription.value || "No description provided.",
      outcomes: [
        "Develop spatial system architectures",
        "Master layout typography rules",
      ],
      requirements: ["Standard IDE setup", "Basic framework familiarity"],
      price: Number(coursePrice.value),
      difficulty: courseDifficulty.value,
      instructorId,
    });

    courseTitle.value = "";
    courseSubtitle.value = "";
    coursePrice.value = "";
    courseDescription.value = "";

    await loadData();

    emit("refreshCourses");

    alert("Course instantiated successfully.");
  } catch (err: any) {
    alert(err.message);
  }
};

const handleDeleteCourse = async (id: string) => {
  if (
    !window.confirm(
      "Delete this course blueprint? All associated lessons will be dropped.",
    )
  ) {
    return;
  }

  try {
    await dbService.deleteCourse(id);

    await loadData();

    emit("refreshCourses");
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   Lesson Management
-----------------------------------------------------*/

const handleCreateLesson = async () => {
  if (!selectedCourseForLesson.value || !lessonTitle.value.trim()) {
    alert("Please select a course blueprint and add a lesson title.");
    return;
  }

  try {
    await dbService.createLesson(selectedCourseForLesson.value, {
      title: lessonTitle.value,
      duration: lessonDuration.value,
      videoUrl: lessonVideoUrl.value,
      isLocked: false,
      xp: Number(lessonXp.value),
    });

    lessonTitle.value = "";

    await loadData();

    alert("Lesson appended securely.");
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   Voucher Management
-----------------------------------------------------*/

const handleCreateVoucher = async () => {
  if (!voucherCode.value.trim()) return;

  try {
    await dbService.createVoucher({
      code: voucherCode.value.toUpperCase(),
      discountPercent: Number(voucherDiscount.value),
      isActive: true,
    });

    voucherCode.value = "";

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

const handleDeleteVoucher = async (code: string) => {
  try {
    await dbService.deleteVoucher(code);

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   Announcement Management
-----------------------------------------------------*/

const handleCreateAnnouncement = async () => {
  if (!announcementTitle.value.trim() || !announcementContent.value.trim()) {
    return;
  }

  try {
    await dbService.createAnnouncement({
      title: announcementTitle.value,
      content: announcementContent.value,
      date: new Date().toLocaleDateString("en-US", {
        month: "short",
        day: "numeric",
        year: "numeric",
      }),
      createdBy: props.currentUser.name,
    });

    announcementTitle.value = "";
    announcementContent.value = "";

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

const handleDeleteAnnouncement = async (id: string) => {
  try {
    await dbService.deleteAnnouncement(id);

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   Branding
-----------------------------------------------------*/

const handleUpdateBranding = async () => {
  try {
    await dbService.updateSettings({
      platformName: pName.value,
      platformDescription: platformSettings.value?.platformDescription || "",
      whatsappNumber: whatsapp.value,
      heroTitle: hTitle.value,
      heroSubtitle: hSubtitle.value,
      bannerMessage: platformSettings.value?.bannerMessage || "",
    });

    alert("Branding updated successfully.");

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   User Roles
-----------------------------------------------------*/

const handleUpdateRole = async (
  userId: string,
  newRole: "admin" | "instructor" | "ta" | "student",
) => {
  try {
    await dbService.updateProfileRole(userId, newRole);

    await loadData();

    alert("Role updated successfully.");
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   FAQ
-----------------------------------------------------*/

const handleCreateFaq = async () => {
  if (!faqQuestion.value.trim() || !faqAnswer.value.trim()) {
    return;
  }

  try {
    await dbService.createFaq({
      question: faqQuestion.value,
      answer: faqAnswer.value,
    });

    faqQuestion.value = "";
    faqAnswer.value = "";

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

const handleDeleteFaq = async (id: string) => {
  try {
    await dbService.deleteFaq(id);

    await loadData();
  } catch (err: any) {
    alert(err.message);
  }
};

/* ----------------------------------------------------
   Teaching Assistants
-----------------------------------------------------*/

const handleAssignTa = async () => {
  if (!taUserId.value || !taCourseId.value) {
    alert("Select TA User and Course blueprint.");
    return;
  }

  try {
    await dbService.updateProfileRole(taUserId.value, "ta");

    await dbService.assignTa({
      userId: taUserId.value,
      courseId: taCourseId.value,
      permissions: taPermissions.value as any,
    });

    await loadData();

    alert("TA permissions assigned successfully.");
  } catch (err: any) {
    alert(err.message);
  }
};
</script>

<template>
  <!-- Access Denied -->
  <div
    v-if="!isSuperAdmin && !isInstructor && !isTA"
    class="min-h-screen bg-slate-950 flex flex-col items-center justify-center text-center p-6 text-white font-sans"
  >
    <ShieldAlert class="w-16 h-16 text-rose-500 animate-bounce mb-6" />

    <h1 class="font-display text-2xl font-bold tracking-tight">
      Security Access Lockout
    </h1>

    <p class="text-xs text-slate-400 mt-2 max-w-sm">
      The SaaS Command Terminal is limited strictly to approved Instructors,
      TAs, and Super Administrators.
    </p>

    <button
      @click="emit('goBack')"
      class="mt-8 px-6 py-3 bg-white text-slate-950 text-xs font-bold rounded-xl uppercase tracking-wider"
    >
      ← ESC System Dashboard
    </button>
  </div>

  <!-- Dashboard -->
  <div
    v-else
    class="relative min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-white transition-colors duration-300 pb-20 font-sans text-left"
  >
    <!-- Background Glow -->
    <div
      class="absolute top-1/4 left-1/4 w-100 h-100 bg-blue-500/5 rounded-full blur-[100px] pointer-events-none"
    />

    <div
      class="absolute bottom-1/4 right-1/4 w-100 h-100 bg-purple-500/5 rounded-full blur-[100px] pointer-events-none"
    />

    <div class="max-w-7xl mx-auto px-6 pt-12 relative z-10 space-y-8">
      <!-- Header -->
      <div
        class="flex flex-col md:flex-row md:items-center justify-between gap-4"
      >
        <div>
          <button
            @click="emit('goBack')"
            class="text-[10px] font-mono font-bold text-slate-400 hover:text-slate-950 dark:hover:text-white uppercase tracking-wider"
          >
            ← ESCAPE WORKSPACE
          </button>

          <h1
            class="font-display text-2xl md:text-3xl font-bold tracking-tight mt-1 flex items-center gap-2"
          >
            <span> SaaS Command Executive Terminal </span>

            <span
              class="px-2.5 py-0.5 text-[9px] font-mono font-bold bg-blue-500/10 text-blue-600 dark:text-cyan-400 rounded-full border border-blue-500/10 uppercase"
            >
              {{ props.currentUser.role }} PRIVILEGE
            </span>
          </h1>

          <p class="text-xs text-slate-500 dark:text-slate-400 font-light">
            Administer role configurations, dynamic FAQs, course CMS, brand
            settings and metrics.
          </p>
        </div>

        <div
          class="flex items-center space-x-1.5 px-3 py-1.5 bg-blue-600/10 text-blue-600 dark:text-cyan-400 border border-blue-600/10 rounded-xl font-mono text-xs font-bold uppercase tracking-wide"
        >
          <span> SECURE LINK OPERATIONAL </span>
        </div>
      </div>

      <!-- Metrics -->
      <section class="grid grid-cols-1 md:grid-cols-4 gap-6">
        <!-- Revenue -->
        <div
          class="p-5 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl flex justify-between shadow-sm"
        >
          <div class="space-y-1">
            <span class="block text-[10px] font-mono text-slate-400 uppercase">
              SYS REVENUE
            </span>

            <span class="block font-display text-2xl font-bold">
              ${{ (courses.length * 12850).toLocaleString() }}
            </span>

            <span class="block text-[9px] text-emerald-500 font-mono font-bold">
              ● ACTIVE NET ENROLLMENTS
            </span>
          </div>

          <div
            class="w-11 h-11 bg-emerald-500/10 rounded-2xl flex items-center justify-center text-emerald-500"
          >
            <DollarSign class="w-5 h-5" />
          </div>
        </div>

        <!-- Users -->
        <div
          class="p-5 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl flex justify-between shadow-sm"
        >
          <div class="space-y-1">
            <span class="block text-[10px] font-mono text-slate-400 uppercase">
              THINKERS ROSTER
            </span>

            <span class="block font-display text-2xl font-bold">
              {{ profiles.length }}
            </span>

            <span class="block text-[9px] text-slate-500 font-mono font-bold">
              TOTAL REGISTERED USERS
            </span>
          </div>

          <div
            class="w-11 h-11 bg-blue-500/10 rounded-2xl flex items-center justify-center text-blue-500"
          >
            <Users class="w-5 h-5" />
          </div>
        </div>

        <!-- Courses -->
        <div
          class="p-5 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl flex justify-between shadow-sm"
        >
          <div class="space-y-1">
            <span class="block text-[10px] font-mono text-slate-400 uppercase">
              COURSES CMS
            </span>

            <span class="block font-display text-2xl font-bold">
              {{ courses.length }}
            </span>

            <span class="block text-[9px] text-slate-500 font-mono font-bold">
              LIVE BLUEPRINTS
            </span>
          </div>

          <div
            class="w-11 h-11 bg-purple-500/10 rounded-2xl flex items-center justify-center text-purple-600"
          >
            <BookOpen class="w-5 h-5" />
          </div>
        </div>

        <!-- Vouchers -->
        <div
          class="p-5 bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl flex justify-between shadow-sm"
        >
          <div class="space-y-1">
            <span class="block text-[10px] font-mono text-slate-400 uppercase">
              VOUCHERS
            </span>

            <span class="block font-display text-2xl font-bold">
              {{ vouchers.length }}
            </span>

            <span class="block text-[9px] text-slate-500 font-mono font-bold">
              ACTIVE COUPONS
            </span>
          </div>

          <div
            class="w-11 h-11 bg-indigo-500/10 rounded-2xl flex items-center justify-center text-indigo-500"
          >
            <Tag class="w-5 h-5" />
          </div>
        </div>
      </section>

      <!-- Tabs -->
      <section
        class="flex flex-wrap gap-1.5 p-1 bg-slate-100/80 dark:bg-slate-900/40 border border-slate-200/10 rounded-2xl max-w-4xl"
      >
        <button
          @click="activeTab = 'overview'"
          :class="[
            'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
            activeTab === 'overview'
              ? 'bg-white dark:bg-slate-800 shadow-sm'
              : 'text-slate-500',
          ]"
        >
          Metrics
        </button>

        <button
          @click="activeTab = 'courses'"
          :class="[
            'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
            activeTab === 'courses'
              ? 'bg-white dark:bg-slate-800 shadow-sm'
              : 'text-slate-500',
          ]"
        >
          Syllabus CMS
        </button>

        <button
          v-if="isSuperAdmin"
          @click="activeTab = 'staff'"
          :class="[
            'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
            activeTab === 'staff'
              ? 'bg-white dark:bg-slate-800 shadow-sm'
              : 'text-slate-500',
          ]"
        >
          Instructor & TA
        </button>

        <button
          @click="activeTab = 'announcements'"
          :class="[
            'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
            activeTab === 'announcements'
              ? 'bg-white dark:bg-slate-800 shadow-sm'
              : 'text-slate-500',
          ]"
        >
          Announcements
        </button>

        <template v-if="isSuperAdmin">
          <button
            @click="activeTab = 'vouchers'"
            :class="[
              'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
              activeTab === 'vouchers'
                ? 'bg-white dark:bg-slate-800 shadow-sm'
                : 'text-slate-500',
            ]"
          >
            Coupons
          </button>

          <button
            @click="activeTab = 'branding'"
            :class="[
              'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
              activeTab === 'branding'
                ? 'bg-white dark:bg-slate-800 shadow-sm'
                : 'text-slate-500',
            ]"
          >
            Settings CMS
          </button>

          <button
            @click="activeTab = 'faqs'"
            :class="[
              'px-4 py-2 rounded-xl text-[11px] font-semibold uppercase transition-all',
              activeTab === 'faqs'
                ? 'bg-white dark:bg-slate-800 shadow-sm'
                : 'text-slate-500',
            ]"
          >
            FAQs
          </button>
        </template>
      </section>

      <!-- Content Container -->
      <div
        class="bg-white dark:bg-slate-900 border border-slate-100 dark:border-slate-800/60 rounded-3xl p-6 shadow-sm min-h-100"
      >
        <!-- Next parts go here -->
      </div>
    </div>
  </div>
</template>
