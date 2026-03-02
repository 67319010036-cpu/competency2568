<!-- ~/pages/login/index.vue — Role Selection Landing -->
<template>
  <div class="login-wrapper">
    <div class="glass-card fade-in">
      <!-- Brand -->
      <div class="brand-section">
        <div class="logo-circle">
          <v-icon size="40" color="white">mdi-shield-check</v-icon>
        </div>
        <h1 class="brand-title">Personnel Evaluation</h1>
        <p class="brand-subtitle">เลือกประเภทผู้ใช้เพื่อเข้าสู่ระบบ</p>
      </div>

      <div class="divider-glow"></div>

      <!-- Role Cards -->
      <div class="role-cards">
        <NuxtLink to="/login/admin" class="role-card role-admin">
          <div class="role-icon-wrap role-icon-admin">
            <v-icon size="32" color="white">mdi-shield-crown</v-icon>
          </div>
          <div class="role-info">
            <span class="role-name">Admin</span>
            <span class="role-desc">ผู้ดูแลระบบ</span>
          </div>
          <v-icon class="role-arrow" size="20">mdi-chevron-right</v-icon>
        </NuxtLink>

        <NuxtLink to="/login/evaluator" class="role-card role-evaluator">
          <div class="role-icon-wrap role-icon-evaluator">
            <v-icon size="32" color="white">mdi-clipboard-check</v-icon>
          </div>
          <div class="role-info">
            <span class="role-name">Evaluator</span>
            <span class="role-desc">กรรมการ</span>
          </div>
          <v-icon class="role-arrow" size="20">mdi-chevron-right</v-icon>
        </NuxtLink>

        <NuxtLink to="/login/evaluatee" class="role-card role-evaluatee">
          <div class="role-icon-wrap role-icon-evaluatee">
            <v-icon size="32" color="white">mdi-account</v-icon>
          </div>
          <div class="role-info">
            <span class="role-name">Evaluatee</span>
            <span class="role-desc">ผู้รับการประเมิน</span>
          </div>
          <v-icon class="role-arrow" size="20">mdi-chevron-right</v-icon>
        </NuxtLink>
      </div>

      <!-- Footer -->
      <p class="footer-text">© 2026 Personnel Evaluation System</p>
    </div>
  </div>
</template>

<script setup>
definePageMeta({ layout: 'auth-login', ssr: false })
</script>

<style scoped>
.login-wrapper {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  padding: 1rem;
}

.glass-card {
  width: 100%;
  max-width: 480px;
  background: rgba(15, 23, 42, 0.85);
  backdrop-filter: blur(26px);
  -webkit-backdrop-filter: blur(26px);
  border: 1px solid rgba(129, 140, 248, 0.45);
  border-radius: 28px;
  padding: 2.75rem 2.25rem 2.25rem;
  box-shadow:
    0 18px 45px rgba(15, 23, 42, 0.8),
    inset 0 1px 0 rgba(248, 250, 252, 0.08);
}

/* brand */
.brand-section {
  text-align: center;
  margin-bottom: 1.5rem;
}

.logo-circle {
  width: 82px;
  height: 82px;
  margin: 0 auto 1.25rem;
  border-radius: 999px;
  background:
    radial-gradient(circle at 30% 20%, rgba(248, 250, 252, 0.9), transparent 55%),
    conic-gradient(from 210deg, #38bdf8, #6366f1, #a855f7, #22c55e, #38bdf8);
  padding: 2px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow:
    0 16px 40px rgba(15, 23, 42, 0.85),
    0 0 0 1px rgba(15, 23, 42, 0.8);
}

.logo-circle :deep(.v-icon) {
  width: 70px;
  height: 70px;
  border-radius: 999px;
  background: radial-gradient(circle at 30% 20%, #1d2837, #020617);
  box-shadow:
    0 10px 25px rgba(15, 23, 42, 0.9),
    0 0 0 1px rgba(148, 163, 184, 0.6),
    0 0 0 10px rgba(15, 23, 42, 0.9);
}

.brand-title {
  font-family: 'Inter', 'Segoe UI', sans-serif;
  font-size: 1.6rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.02em;
  margin-bottom: 0.3rem;
}

.brand-subtitle {
  font-size: 0.88rem;
  color: rgba(226, 232, 240, 0.75);
  font-weight: 400;
}

.divider-glow {
  height: 1px;
  margin: 0 auto 1.5rem;
  width: 60%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(96, 165, 250, 0.2),
    rgba(167, 139, 250, 0.75),
    rgba(45, 212, 191, 0.5),
    transparent
  );
}

/* role cards */
.role-cards {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.role-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.25rem;
  border-radius: 16px;
  background: rgba(15, 23, 42, 0.9);
  border: 1px solid rgba(148, 163, 184, 0.6);
  text-decoration: none;
  transition: all 0.3s ease;
  cursor: pointer;
}

.role-card:hover {
  transform: translateX(4px) translateY(-1px);
  box-shadow: 0 12px 30px rgba(15, 23, 42, 0.75);
}

.role-card.role-admin {
  background: linear-gradient(135deg, rgba(248, 113, 113, 0.16), rgba(168, 85, 247, 0.18));
  border-color: rgba(248, 113, 113, 0.55);
}

.role-card.role-admin:hover {
  background: linear-gradient(135deg, rgba(248, 113, 113, 0.32), rgba(168, 85, 247, 0.36));
}

.role-card.role-evaluator {
  background: linear-gradient(135deg, rgba(56, 189, 248, 0.16), rgba(37, 99, 235, 0.18));
  border-color: rgba(56, 189, 248, 0.55);
}

.role-card.role-evaluator:hover {
  background: linear-gradient(135deg, rgba(56, 189, 248, 0.32), rgba(37, 99, 235, 0.36));
}

.role-card.role-evaluatee {
  background: linear-gradient(135deg, rgba(52, 211, 153, 0.16), rgba(34, 197, 94, 0.18));
  border-color: rgba(52, 211, 153, 0.55);
}

.role-card.role-evaluatee:hover {
  background: linear-gradient(135deg, rgba(52, 211, 153, 0.32), rgba(34, 197, 94, 0.36));
}

.role-card:hover .role-arrow {
  opacity: 1;
  transform: translateX(2px);
}

.role-icon-wrap {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.role-icon-admin {
  background: linear-gradient(135deg, #7c3aed, #6d28d9);
  box-shadow: 0 4px 16px rgba(124, 58, 237, 0.35);
}

.role-icon-evaluator {
  background: linear-gradient(135deg, #0d9488, #0891b2);
  box-shadow: 0 4px 16px rgba(13, 148, 136, 0.35);
}

.role-icon-evaluatee {
  background: linear-gradient(135deg, #059669, #10b981);
  box-shadow: 0 4px 16px rgba(5, 150, 105, 0.35);
}

.role-info {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.role-name {
  font-size: 1.05rem;
  font-weight: 600;
  color: #ffffff;
  letter-spacing: 0.01em;
}

.role-desc {
  font-size: 0.8rem;
  color: rgba(148, 163, 184, 0.9);
  margin-top: 0.15rem;
}

.role-arrow {
  color: rgba(255, 255, 255, 0.3) !important;
  opacity: 0.5;
  transition: all 0.3s ease;
}

/* footer */
.footer-text {
  text-align: center;
  margin-top: 1.5rem;
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.3);
}

/* animations */
.fade-in {
  animation: fadeSlideUp 0.7s ease-out;
}

@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(30px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 4px 24px rgba(124, 58, 237, 0.45); }
  50%      { box-shadow: 0 4px 36px rgba(124, 58, 237, 0.7); }
}
</style>
