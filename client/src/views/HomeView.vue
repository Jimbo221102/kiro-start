<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const visible = ref(false)
const floatingItems = ['⚙️', '🗡️', '🔮', '📦', '🪄', '🏺', '🔑', '🪬', '🧿', '🪩']

onMounted(() => {
  setTimeout(() => (visible.value = true), 100)
})
</script>

<template>
  <div class="home">
    <!-- 和紙テクスチャ背景 -->
    <div class="washi-bg" />

    <!-- 墨絵の装飾ライン -->
    <div class="sumi-top" />
    <div class="sumi-bottom" />

    <!-- 提灯デコレーション -->
    <div class="lanterns">
      <div class="lantern lantern-1">🏮</div>
      <div class="lantern lantern-2">🏮</div>
      <div class="lantern lantern-3">🏮</div>
    </div>

    <!-- メインコンテンツ -->
    <main class="main-content" :class="{ visible }">

      <!-- タイトルセクション -->
      <section class="hero">
        <div class="title-frame">
          <div class="title-ornament top">✦ ── ── ──✦── ── ── ✦</div>
          <h1 class="title-jp">霊魂の工房</h1>
          <h2 class="title-en">Spirit of Kiro</h2>
          <p class="subtitle">AIが紡ぐ、無限のクラフト物語</p>
          <div class="title-ornament bottom">✦ ── ── ──✦── ── ── ✦</div>
        </div>

        <div class="cta-group">
          <router-link to="/signin" class="btn-primary">
            <span class="btn-icon">⛩️</span> 入場する
          </router-link>
          <router-link to="/signup" class="btn-secondary">
            <span class="btn-icon">📜</span> 新規登録
          </router-link>
        </div>
      </section>

      <!-- 仕切り -->
      <div class="divider">
        <span>── ── 骨董市へようこそ ── ──</span>
      </div>

      <!-- 特徴セクション -->
      <section class="features">
        <div class="feature-card">
          <div class="feature-icon">🎰</div>
          <h3>引き出す</h3>
          <p>ディスペンサーから次元の狭間に捨てられた品々を引き出す。AIが生み出す、世界に一つだけのアイテム。</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⚒️</div>
          <h3>鍛える</h3>
          <p>アイテムのスキルを他のアイテムに使用してクラフト。レシピなし、AIが結果を決める自由なものづくり。</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">💰</div>
          <h3>売り払う</h3>
          <p>AIの目利き師に査定してもらい、ゴールドを稼ぐ。腕前次第で価値は何倍にも跳ね上がる。</p>
        </div>
      </section>

      <!-- 浮遊アイテム帯 -->
      <div class="item-scroll">
        <div class="item-track">
          <span v-for="(item, i) in [...floatingItems, ...floatingItems]" :key="i" class="scroll-item">
            {{ item }}
          </span>
        </div>
      </div>

      <!-- フッター -->
      <footer class="footer">
        <p>© Spirit of Kiro — Powered by AWS Bedrock & Kiro</p>
        <a href="https://github.com/kirodotdev/spirit-of-kiro" target="_blank" class="footer-link">GitHub</a>
      </footer>
    </main>
  </div>
</template>

<style scoped>
/* ── ベース ── */
.home {
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
  background-color: #f5efe0;
  color: #2c1a0e;
  font-family: 'Hiragino Mincho ProN', 'Yu Mincho', 'Georgia', serif;
}

/* ── 和紙テクスチャ背景 ── */
.washi-bg {
  position: fixed;
  inset: 0;
  background-image:
    radial-gradient(ellipse at 20% 20%, rgba(180, 130, 70, 0.08) 0%, transparent 60%),
    radial-gradient(ellipse at 80% 80%, rgba(120, 80, 40, 0.06) 0%, transparent 60%),
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(160, 110, 60, 0.03) 2px,
      rgba(160, 110, 60, 0.03) 4px
    );
  pointer-events: none;
  z-index: 0;
}

/* ── 墨絵ライン ── */
.sumi-top,
.sumi-bottom {
  position: fixed;
  left: 0;
  right: 0;
  height: 6px;
  background: linear-gradient(90deg, transparent, #2c1a0e 20%, #2c1a0e 80%, transparent);
  z-index: 10;
  opacity: 0.7;
}
.sumi-top { top: 0; }
.sumi-bottom { bottom: 0; }

/* ── 提灯 ── */
.lanterns {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  padding: 0 10%;
  z-index: 5;
  pointer-events: none;
}
.lantern {
  font-size: 2.5rem;
  transform-origin: top center;
  animation: swing 4s ease-in-out infinite;
}
.lantern-1 { animation-delay: 0s; }
.lantern-2 { animation-delay: 1.3s; }
.lantern-3 { animation-delay: 0.7s; }

@keyframes swing {
  0%, 100% { transform: rotate(-5deg); }
  50% { transform: rotate(5deg); }
}

/* ── メインコンテンツ ── */
.main-content {
  position: relative;
  z-index: 1;
  max-width: 860px;
  margin: 0 auto;
  padding: 5rem 2rem 3rem;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}
.main-content.visible {
  opacity: 1;
  transform: translateY(0);
}

/* ── ヒーロー ── */
.hero {
  text-align: center;
  margin-bottom: 3rem;
}

.title-frame {
  display: inline-block;
  padding: 2rem 3rem;
  border: 2px solid rgba(44, 26, 14, 0.3);
  background: rgba(255, 248, 235, 0.7);
  box-shadow: 0 4px 24px rgba(44, 26, 14, 0.1), inset 0 0 40px rgba(180, 130, 70, 0.05);
  margin-bottom: 2.5rem;
}

.title-ornament {
  font-size: 0.85rem;
  color: #8b5e3c;
  letter-spacing: 0.1em;
  margin: 0.5rem 0;
}

.title-jp {
  font-size: 3.5rem;
  font-weight: 700;
  color: #1a0a00;
  margin: 0.5rem 0 0.2rem;
  letter-spacing: 0.15em;
  text-shadow: 2px 2px 0 rgba(180, 130, 70, 0.2);
}

.title-en {
  font-size: 1.4rem;
  font-weight: 400;
  color: #5c3d1e;
  margin: 0 0 0.8rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
}

.subtitle {
  font-size: 1rem;
  color: #7a5230;
  letter-spacing: 0.2em;
  margin: 0;
}

/* ── CTAボタン ── */
.cta-group {
  display: flex;
  gap: 1.2rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn-primary,
.btn-secondary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.9rem 2.4rem;
  font-size: 1.05rem;
  font-family: inherit;
  text-decoration: none;
  border-radius: 2px;
  transition: all 0.2s ease;
  letter-spacing: 0.1em;
}

.btn-primary {
  background: #2c1a0e;
  color: #f5efe0;
  border: 2px solid #2c1a0e;
  box-shadow: 4px 4px 0 rgba(44, 26, 14, 0.3);
}
.btn-primary:hover {
  background: #4a2e18;
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 rgba(44, 26, 14, 0.3);
}

.btn-secondary {
  background: transparent;
  color: #2c1a0e;
  border: 2px solid #2c1a0e;
  box-shadow: 4px 4px 0 rgba(44, 26, 14, 0.2);
}
.btn-secondary:hover {
  background: rgba(44, 26, 14, 0.06);
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 rgba(44, 26, 14, 0.2);
}

.btn-icon { font-size: 1.1rem; }

/* ── 仕切り ── */
.divider {
  text-align: center;
  color: #8b5e3c;
  font-size: 0.9rem;
  letter-spacing: 0.15em;
  margin: 2rem 0;
  opacity: 0.7;
}

/* ── 特徴カード ── */
.features {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.feature-card {
  background: rgba(255, 248, 235, 0.8);
  border: 1px solid rgba(44, 26, 14, 0.2);
  padding: 1.8rem 1.4rem;
  text-align: center;
  box-shadow: 3px 3px 0 rgba(44, 26, 14, 0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}
.feature-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: 5px 5px 0 rgba(44, 26, 14, 0.15);
}

.feature-icon {
  font-size: 2.5rem;
  margin-bottom: 0.8rem;
}

.feature-card h3 {
  font-size: 1.15rem;
  font-weight: 700;
  color: #1a0a00;
  margin: 0 0 0.6rem;
  letter-spacing: 0.1em;
}

.feature-card p {
  font-size: 0.88rem;
  color: #5c3d1e;
  line-height: 1.8;
  margin: 0;
}

/* ── スクロールアイテム帯 ── */
.item-scroll {
  overflow: hidden;
  margin-bottom: 3rem;
  border-top: 1px solid rgba(44, 26, 14, 0.15);
  border-bottom: 1px solid rgba(44, 26, 14, 0.15);
  padding: 0.8rem 0;
  background: rgba(255, 248, 235, 0.5);
}

.item-track {
  display: flex;
  gap: 2rem;
  animation: scroll-left 20s linear infinite;
  width: max-content;
}

.scroll-item {
  font-size: 1.8rem;
  opacity: 0.6;
}

@keyframes scroll-left {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

/* ── フッター ── */
.footer {
  text-align: center;
  font-size: 0.8rem;
  color: #8b5e3c;
  opacity: 0.7;
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  align-items: center;
}

.footer-link {
  color: #5c3d1e;
  text-decoration: none;
  border-bottom: 1px solid currentColor;
}
.footer-link:hover { opacity: 0.7; }

/* ── レスポンシブ ── */
@media (max-width: 640px) {
  .title-jp { font-size: 2.4rem; }
  .title-frame { padding: 1.5rem; }
  .features { grid-template-columns: 1fr; }
  .lanterns { display: none; }
}
</style>
