<template>
  <v-app>
    <v-main class="login-bg">
      <!-- Animated floating shapes -->
      <div class="floating-shapes">
        <div class="shape shape-1"></div>
        <div class="shape shape-2"></div>
        <div class="shape shape-3"></div>
        <div class="shape shape-4"></div>
        <div class="shape shape-5"></div>
      </div>

      <v-container class="d-flex align-center justify-center" style="min-height: 100vh; position: relative; z-index: 1">
        <slot />
      </v-container>
    </v-main>
  </v-app>
</template>

<style scoped>
.login-bg {
  min-height: 100vh;
  overflow: hidden;
  position: relative;
  /* พื้นหลังใหม่: gradient แนวนอนโทนฟ้า-เขียวพาสเทล */
  background:
    radial-gradient(circle at 0% 0%, rgba(255, 255, 255, 0.16), transparent 60%),
    radial-gradient(circle at 100% 100%, rgba(255, 255, 255, 0.12), transparent 55%),
    linear-gradient(120deg, #e0f2fe 0%, #cffafe 45%, #dcfce7 100%);
}

/* ---------- floating animated panels (แบบใหม่) ---------- */
.floating-shapes {
  position: fixed;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 0;
}

.shape {
  position: absolute;
  border-radius: 32px;
  filter: blur(40px);
  opacity: 0.45;
  mix-blend-mode: multiply;
  animation: floatPanel 24s ease-in-out infinite;
}

.shape-1 {
  width: 420px;
  height: 260px;
  background: linear-gradient(135deg, #38bdf8, #6366f1);
  top: -8%;
  left: -10%;
  transform: rotate(-8deg);
}

.shape-2 {
  width: 380px;
  height: 240px;
  background: linear-gradient(135deg, #34d399, #22c55e);
  top: 55%;
  right: -15%;
  transform: rotate(10deg);
  animation-delay: -6s;
}

.shape-3 {
  width: 320px;
  height: 220px;
  background: linear-gradient(135deg, #f97316, #facc15);
  bottom: -12%;
  left: 20%;
  transform: rotate(-16deg);
  animation-delay: -12s;
}

.shape-4 {
  width: 260px;
  height: 180px;
  background: linear-gradient(135deg, #a855f7, #ec4899);
  top: 18%;
  right: 22%;
  transform: rotate(18deg);
  animation-delay: -18s;
}

.shape-5 {
  width: 220px;
  height: 160px;
  background: linear-gradient(135deg, #0ea5e9, #22c55e);
  bottom: 18%;
  left: 8%;
  transform: rotate(6deg);
  animation-delay: -3s;
}

@keyframes floatPanel {
  0%, 100% {
    transform: translate3d(0, 0, 0) scale(1) rotate(var(--base-rot, 0deg));
  }
  25% {
    transform: translate3d(18px, -18px, 0) scale(1.03) rotate(calc(var(--base-rot, 0deg) + 2deg));
  }
  50% {
    transform: translate3d(-16px, 14px, 0) scale(0.98) rotate(calc(var(--base-rot, 0deg) - 2deg));
  }
  75% {
    transform: translate3d(10px, -10px, 0) scale(1.02) rotate(calc(var(--base-rot, 0deg) + 1deg));
  }
}
</style>
