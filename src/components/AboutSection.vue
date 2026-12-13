<template>
  <section class="about-section" id="about">
    <h2>{{ $t('aboutMe') }}</h2>
    <p>{{ $t('aboutDescription') }}</p>
  </section>
</template>

<style scoped>
.about-section {
  display: flex;
  flex-direction: column;
  align-items: center;

  width: 100%;
  min-height: 100vh;
  padding: 120px 24px;

  background-color: var(--vt-c-white-soft);
  text-align: center;
  scroll-snap-align: start;
  scroll-snap-stop: normal;
}

.about-section h2 {
  font-size: 2.4rem;
  font-weight: 600;
  letter-spacing: -0.5px;
  margin-bottom: 24px;
  color: var(--vt-c-text-dark);
}

.about-section p {
  max-width: 680px;
  font-size: 1.15rem;
  line-height: 1.75;
}

.about-section h2::after {
  content: "";
  display: block;

  width: 48px;
  height: 4px;

  margin: 14px auto 0;
  border-radius: 999px;

  background-color: #2563EB;
}

/* mobile */
@media (max-width: 768px) {
  .about-section {
    padding: 96px 20px;
  }

  .about-section h2 {
    font-size: 2rem;
  }

  .about-section p {
    font-size: 1.05rem;
  }
}
</style>