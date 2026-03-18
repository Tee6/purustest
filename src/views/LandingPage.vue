<template>
  <div class="landing-page">
    <!-- HEADER -->
    <header class="site-header">
      <div class="container header-inner">
        <a href="#" class="brand">
          <div class="brand__logo">
            <div class="brand__logo-shape"></div>
          </div>
          <div class="brand__text">
            <div class="brand__name">PURUS</div>
            <div class="brand__sub">GEBÄUDEREINIGUNG GMBH</div>
          </div>
        </a>

        <nav class="nav">
          <a href="#leistungen" class="nav__pill nav__pill--active">Leistungen</a>
          <a href="#ueber-uns" class="nav__link">Über Uns</a>
          <a href="#karriere" class="nav__link">Karriere</a>
          <a href="#kontakt" class="nav__link">Kontakt</a>
          <a href="tel:08004056749" class="nav__call">☎ 3671</a>
        </nav>

        <button class="mobile-menu-btn" type="button" @click="mobileOpen = !mobileOpen">
          ☰
        </button>
      </div>

      <Transition name="mobile-nav">
        <div v-if="mobileOpen" class="mobile-nav">
          <a href="#leistungen" @click="mobileOpen = false">Leistungen</a>
          <a href="#ueber-uns" @click="mobileOpen = false">Über Uns</a>
          <a href="#karriere" @click="mobileOpen = false">Karriere</a>
          <a href="#kontakt" @click="mobileOpen = false">Kontakt</a>
          <a href="tel:08004056749" @click="mobileOpen = false">0800 40 56749</a>
        </div>
      </Transition>
    </header>

    <main>
      <!-- HERO / QUALITÄT -->
      <section id="leistungen" class="section section--hero">
        <div class="container">
          <h1 class="section-title">Qualität im Einsatz</h1>

          <div class="hero-card">
            <img
              class="hero-card__image"
              :src="heroImage"
              alt="Gebäudereinigung oder Facility Management"
            />
            <div class="hero-card__overlay">
              <span>Foto</span>
            </div>
          </div>
        </div>
      </section>

      <!-- WINTERDIENST -->
      <section class="section section--soft">
        <div class="container">
          <div class="winter-grid">
            <div class="winter-card">
              <div class="winter-card__badge">Ein Einblick in den Winterdienst</div>

              <div class="winter-card__image-wrap">
                <img
                  class="winter-card__image"
                  :src="winterImage"
                  alt="Winterdienst Fahrzeug"
                />
              </div>
            </div>

            <div class="winter-content">
              <h2>Ein Einblick in den Winterdienst</h2>
              <p>
                Wenn Schnee und Eis den Alltag erschweren, sorgen wir für sichere Wege
                und Freiflächen. Unser Winterdienst steht für Zuverlässigkeit,
                schnelle Einsatzbereitschaft und gründliche Arbeit – genau dann,
                wenn es darauf ankommt.
              </p>
              <p>
                Ob Gehwege, Parkplätze oder Zufahrten: Wir übernehmen das Räumen
                und Streuen, damit Sie sich keine Sorgen um Sicherheit oder
                gesetzliche Verpflichtungen machen müssen. Dabei achten wir auf
                effiziente Abläufe und einen bewussten Materialeinsatz.
              </p>
              <p>
                Dank geplanter Kontrollen und flexibler Einsätze sind wir auch bei
                plötzlichem Wintereinbruch bestens vorbereitet. Verlassen Sie sich
                auf einen Partner, der für klare Verhältnisse sorgt – bei jedem Wetter.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- WERTE -->
      <section id="ueber-uns" class="section">
        <div class="container">
          <div class="values-card">
            <div class="values-card__badge">Darauf legen wir Wert</div>

            <div class="values-card__content">
              <p>
                Wir stehen für Qualität, Zuverlässigkeit und saubere Ergebnisse bis
                ins Detail. Unser Anspruch ist es, unseren Kundinnen und Kunden
                nicht nur eine Dienstleistung zu bieten, sondern ein gutes Gefühl – jeden Tag.
              </p>

              <p>
                Wir legen großen Wert auf Pünktlichkeit und Verlässlichkeit.
                Vereinbarte Termine halten wir konsequent ein und reagieren flexibel
                auf individuelle Anforderungen.
              </p>

              <p>
                Ein weiterer zentraler Punkt ist für uns die Gründlichkeit.
                Sauberkeit bedeutet für uns mehr als nur oberflächliche Reinigung,
                wir achten auf Details und arbeiten mit Sorgfalt und System.
              </p>

              <p>
                Gleichzeitig ist uns ein respektvoller und transparenter Umgang mit
                unseren Kunden besonders wichtig. Offene Kommunikation, faire Preise
                und klare Abläufe sind für uns selbstverständlich. Nicht zuletzt
                achten wir auf einen bewussten Einsatz von Materialien und Ressourcen,
                um nachhaltig und verantwortungsvoll zu arbeiten.
              </p>

              <p>
                Purus steht für ehrliche Arbeit, Handschlagqualität und Service,
                auf den Sie sich verlassen können.
              </p>
            </div>

            <div class="values-card__footer">
              <a href="tel:08004056749" class="cta-phone">📞 0800 40 56749</a>
            </div>
          </div>
        </div>
      </section>

      <!-- KARRIERE / FOOTER TEASER -->
      <section id="karriere" class="footer-banner">
        <div class="container">
          <p>
            Purus steht für ehrliche Arbeit, Handwerksqualität und Service,
            auf den Sie sich verlassen können
          </p>
        </div>
      </section>
    </main>

    <footer id="kontakt" class="site-footer">
      <div class="container footer-inner">
        <div>
          <div class="footer-brand">PURUS Gebäudereinigung GmbH</div>
          <div class="footer-text">Facility Management · Reinigung · Winterdienst</div>
        </div>

        <div class="footer-contact">
          <a href="tel:08004056749">0800 40 56749</a>
          <a href="mailto:info@purus.at">info@purus.at</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const mobileOpen = ref(false)

// Ersetze diese Bilder später mit deinen echten Assets
const heroImage =
  'https://images.unsplash.com/photo-1581578731548-c64695cc6952?auto=format&fit=crop&w=1400&q=80'

const winterImage =
  'https://images.unsplash.com/photo-1517299321609-52687d1bc55a?auto=format&fit=crop&w=1200&q=80'
</script>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(html) {
  scroll-behavior: smooth;
}

:global(body) {
  margin: 0;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  background: #f4f2ef;
  color: #183222;
}

:global(a) {
  text-decoration: none;
  color: inherit;
}

:root {
  --green-900: #173d1e;
  --green-800: #23591f;
  --green-700: #2e6f1f;
  --green-600: #3f8122;
  --yellow: #e6c429;
  --yellow-dark: #cfb019;
  --cream: #f4f2ef;
  --card: #fbfaf8;
  --text: #193122;
  --muted: #5e665f;
  --line: rgba(24, 50, 34, 0.08);
  --shadow: 0 18px 50px rgba(15, 32, 23, 0.08);
  --radius-xl: 28px;
  --radius-lg: 22px;
  --radius-md: 16px;
  --container: 1180px;
}

.landing-page {
  min-height: 100vh;
  background:
    radial-gradient(circle at top left, rgba(255, 255, 255, 0.4), transparent 26%),
    linear-gradient(to bottom, #f7f5f2 0%, #f2efeb 100%);
}

.container {
  width: min(var(--container), calc(100% - 32px));
  margin: 0 auto;
}

/* HEADER */
.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(14px);
  background:
    linear-gradient(90deg, rgba(24, 61, 30, 0.96) 0%, rgba(44, 104, 34, 0.94) 50%, rgba(24, 61, 30, 0.96) 100%);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.header-inner {
  min-height: 102px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  color: #fff;
  min-width: 210px;
}

.brand__logo {
  width: 58px;
  height: 72px;
  position: relative;
  display: grid;
  place-items: center;
}

.brand__logo-shape {
  width: 40px;
  height: 52px;
  border: 2px solid var(--yellow);
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
  position: relative;
}

.brand__logo-shape::before {
  content: "";
  position: absolute;
  width: 34px;
  height: 34px;
  border-top: 2px solid var(--yellow);
  border-left: 2px solid var(--yellow);
  transform: rotate(45deg);
  top: -18px;
  left: 1px;
  background: transparent;
}

.brand__text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.brand__name {
  font-size: 2rem;
  letter-spacing: 0.35em;
  font-weight: 700;
  line-height: 1;
}

.brand__sub {
  font-size: 0.7rem;
  letter-spacing: 0.16em;
  opacity: 0.85;
}

.nav {
  display: flex;
  align-items: center;
  gap: 14px;
  color: rgba(255, 255, 255, 0.95);
}

.nav__pill,
.nav__link,
.nav__call {
  transition: 0.22s ease;
}

.nav__pill,
.nav__call {
  background: var(--yellow);
  color: #21411f;
  border-radius: 999px;
  padding: 14px 26px;
  font-weight: 700;
  box-shadow: inset 0 -2px 0 rgba(0, 0, 0, 0.08);
}

.nav__pill:hover,
.nav__call:hover {
  transform: translateY(-1px);
  background: #efd248;
}

.nav__link {
  padding: 12px 8px;
  font-size: 1.08rem;
  font-weight: 600;
}

.nav__link:hover {
  color: #fff0a8;
}

.nav__pill--active {
  min-width: 170px;
  text-align: center;
}

.mobile-menu-btn {
  display: none;
  border: 0;
  background: var(--yellow);
  color: #21411f;
  width: 46px;
  height: 46px;
  border-radius: 14px;
  font-size: 1.3rem;
  font-weight: 700;
  cursor: pointer;
}

.mobile-nav {
  display: none;
}

/* SECTIONS */
.section {
  padding: 72px 0;
}

.section--hero {
  padding-top: 68px;
}

.section--soft {
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.02), rgba(255, 255, 255, 0));
}

.section-title {
  text-align: center;
  font-size: clamp(2.4rem, 4vw, 4rem);
  line-height: 1.05;
  margin: 0 0 34px;
  color: var(--green-900);
  font-weight: 800;
  letter-spacing: -0.04em;
}

/* HERO CARD */
.hero-card {
  position: relative;
  border-radius: 30px;
  overflow: hidden;
  min-height: 420px;
  background: #dde2dc;
  box-shadow: var(--shadow);
  border: 1px solid rgba(24, 50, 34, 0.06);
}

.hero-card__image {
  width: 100%;
  height: 420px;
  object-fit: cover;
  display: block;
  filter: saturate(0.85) contrast(0.96);
}

.hero-card__overlay {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  background: linear-gradient(
    90deg,
    rgba(229, 233, 228, 0.42) 0%,
    rgba(244, 242, 239, 0.2) 65%,
    rgba(255, 255, 255, 0.34) 100%
  );
}

.hero-card__overlay span {
  font-size: clamp(2.5rem, 6vw, 4.8rem);
  color: rgba(25, 49, 34, 0.38);
  font-weight: 700;
}

/* WINTERDIENST */
.winter-grid {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  gap: 34px;
  align-items: center;
}

.winter-card {
  background:
    radial-gradient(circle at top left, rgba(255, 236, 149, 0.08), transparent 28%),
    linear-gradient(135deg, #244f21 0%, #2c6a21 52%, #214620 100%);
  border-radius: 30px;
  padding: 22px;
  box-shadow: var(--shadow);
  position: relative;
  overflow: hidden;
}

.winter-card__badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 68px;
  padding: 16px 28px;
  border-radius: 18px;
  background: linear-gradient(180deg, #ecd144 0%, #dbbb1d 100%);
  color: #fffdf3;
  font-size: clamp(1.3rem, 2vw, 2rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.12);
  margin-bottom: 22px;
}

.winter-card__image-wrap {
  border-radius: 24px;
  overflow: hidden;
  min-height: 420px;
  background: rgba(255, 255, 255, 0.08);
}

.winter-card__image {
  width: 100%;
  height: 420px;
  object-fit: cover;
  display: block;
}

.winter-content {
  padding: 6px 8px 6px 4px;
}

.winter-content h2 {
  margin: 0 0 22px;
  font-size: clamp(2rem, 3vw, 3.1rem);
  line-height: 1.05;
  color: var(--green-900);
  letter-spacing: -0.04em;
}

.winter-content p {
  margin: 0 0 16px;
  font-size: 1.16rem;
  line-height: 1.9;
  color: #374438;
}

/* VALUES */
.values-card {
  position: relative;
  border-radius: 32px;
  overflow: hidden;
  background:
    radial-gradient(circle at top right, rgba(255, 226, 110, 0.08), transparent 24%),
    radial-gradient(circle at bottom left, rgba(255, 255, 255, 0.06), transparent 22%),
    linear-gradient(90deg, #244c21 0%, #2b6421 48%, #22481f 100%);
  box-shadow: var(--shadow);
}

.values-card__badge {
  position: absolute;
  left: 50%;
  top: 0;
  transform: translate(-50%, -50%);
  background: linear-gradient(180deg, #ecd144 0%, #dbbb1d 100%);
  color: #fff;
  font-weight: 800;
  font-size: clamp(1.25rem, 2.4vw, 2rem);
  padding: 18px 38px;
  border-radius: 20px;
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.15);
  text-align: center;
  min-width: min(90%, 520px);
}

.values-card__content {
  padding: 86px 42px 28px;
}

.values-card__content p {
  color: rgba(255, 255, 255, 0.94);
  line-height: 1.9;
  font-size: 1.08rem;
  margin: 0 0 16px;
}

.values-card__footer {
  padding: 0 42px 26px;
  display: flex;
  justify-content: center;
}

.cta-phone {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  min-height: 66px;
  padding: 14px 34px;
  border-radius: 20px;
  background: linear-gradient(180deg, #ecd144 0%, #dbbb1d 100%);
  color: #244121;
  font-size: 1.8rem;
  font-weight: 800;
  box-shadow: 0 16px 36px rgba(0, 0, 0, 0.18);
}

/* FOOTER BANNER */
.footer-banner {
  padding: 36px 0 54px;
  background:
    linear-gradient(90deg, rgba(24, 61, 30, 0.97) 0%, rgba(44, 104, 34, 0.95) 50%, rgba(24, 61, 30, 0.97) 100%);
}

.footer-banner p {
  margin: 0;
  text-align: center;
  color: rgba(255, 255, 255, 0.95);
  font-size: clamp(1.1rem, 2vw, 1.6rem);
  font-weight: 500;
}

/* FOOTER */
.site-footer {
  background: #16361d;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.footer-inner {
  min-height: 96px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  color: rgba(255, 255, 255, 0.9);
}

.footer-brand {
  font-size: 1.1rem;
  font-weight: 700;
}

.footer-text {
  font-size: 0.95rem;
  opacity: 0.8;
  margin-top: 4px;
}

.footer-contact {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.footer-contact a {
  opacity: 0.92;
}

/* ANIMATIONS */
.mobile-nav-enter-active,
.mobile-nav-leave-active {
  transition: 0.2s ease;
}

.mobile-nav-enter-from,
.mobile-nav-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

/* RESPONSIVE */
@media (max-width: 1080px) {
  .nav {
    display: none;
  }

  .mobile-menu-btn {
    display: inline-grid;
    place-items: center;
  }

  .mobile-nav {
    display: flex;
    flex-direction: column;
    gap: 8px;
    padding: 0 16px 16px;
    background:
      linear-gradient(90deg, rgba(24, 61, 30, 0.96) 0%, rgba(44, 104, 34, 0.94) 50%, rgba(24, 61, 30, 0.96) 100%);
  }

  .mobile-nav a {
    color: #fff;
    background: rgba(255, 255, 255, 0.08);
    border-radius: 14px;
    padding: 14px 16px;
    font-weight: 600;
  }

  .winter-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 760px) {
  .header-inner {
    min-height: 86px;
  }

  .brand__name {
    font-size: 1.5rem;
  }

  .brand__sub {
    font-size: 0.58rem;
  }

  .brand__logo {
    width: 46px;
    height: 62px;
  }

  .brand__logo-shape {
    width: 30px;
    height: 42px;
  }

  .brand__logo-shape::before {
    width: 26px;
    height: 26px;
    top: -14px;
    left: 0;
  }

  .section {
    padding: 52px 0;
  }

  .section--hero {
    padding-top: 42px;
  }

  .hero-card,
  .hero-card__image {
    min-height: 260px;
    height: 260px;
  }

  .winter-card__image-wrap,
  .winter-card__image {
    min-height: 280px;
    height: 280px;
  }

  .winter-content p,
  .values-card__content p {
    font-size: 1rem;
    line-height: 1.75;
  }

  .values-card__content {
    padding: 78px 22px 20px;
  }

  .values-card__footer {
    padding: 0 22px 22px;
  }

  .cta-phone {
    width: 100%;
    font-size: 1.35rem;
  }

  .footer-inner {
    padding: 18px 0;
    min-height: auto;
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
