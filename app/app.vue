<script setup>
import { menu, minat, ukm, beasiswa, layanan } from '~/data/site.js'

const buka = ref(false)          // menu di HP
const pilihan = ref('Semua')     // filter UKM
const tampil = computed(() =>
  pilihan.value === 'Semua' ? ukm : ukm.filter(u => u.minat === pilihan.value)
)
</script>

<template>
  <div class="bg-latar font-sans text-tua">
    <header class="sticky top-0 z-10 bg-latar/90 backdrop-blur">
      <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-3 px-5 py-4">
        <a href="#" class="font-extrabold">Kemahasiswaan UMPKU</a>
        <button class="rounded-full border-2 border-hijau px-4 py-1 font-semibold sm:hidden" :aria-expanded="buka" @click="buka = !buka">Menu</button>
        <nav :class="buka ? 'flex' : 'hidden'" class="w-full flex-col gap-1 sm:flex sm:w-auto sm:flex-row">
          <a v-for="m in menu" :key="m.href" :href="m.href" class="rounded-full px-4 py-2 font-semibold transition hover:bg-hijau/10" @click="buka = false">{{ m.label }}</a>
        </nav>
      </div>
    </header>

    <main>
      <section class="relative mx-3 overflow-hidden rounded-[2.5rem] bg-tua px-6 py-20 text-white sm:mx-6 sm:px-14 sm:py-32">
        <div class="absolute -right-20 -bottom-28 size-80 rounded-full bg-emas sm:size-[28rem]" aria-hidden="true"></div>
        <div class="relative">
          <h1 class="max-w-[13ch] text-4xl leading-tight font-extrabold tracking-tight sm:text-7xl">Kuliah tidak berhenti di ruang kelas</h1>
          <p class="mt-6 max-w-md text-lg text-white/85">Temukan organisasi, beasiswa, dan layanan mahasiswa Universitas Muhammadiyah PKU Surakarta.</p>
          <a href="#ukm" class="mt-8 inline-block rounded-full bg-emas px-7 py-3 font-extrabold text-tua ring-4 ring-tua/40 transition hover:-translate-y-1">Cari UKM sesuai minat</a>
        </div>
      </section>

      <section id="ukm" class="mx-auto max-w-6xl scroll-mt-20 px-5 py-20">
        <h2 class="text-3xl font-extrabold sm:text-4xl">Kamu tertarik di bidang apa?</h2>
        <div class="mt-6 flex flex-wrap gap-2">
          <button v-for="m in minat" :key="m" :aria-pressed="pilihan === m" @click="pilihan = m" class="cursor-pointer rounded-full px-5 py-2 font-semibold transition" :class="pilihan === m ? 'bg-hijau text-white' : 'bg-white hover:bg-emas/30'">{{ m }}</button>
        </div>
        <TransitionGroup tag="div" class="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-3" enter-active-class="transition duration-300" enter-from-class="scale-95 opacity-0">
          <article v-for="u in tampil" :key="u.nama" class="rounded-3xl bg-white p-7 transition duration-300 hover:-translate-y-2 hover:shadow-xl">
            <span class="grid size-12 place-items-center rounded-2xl bg-emas text-xl font-extrabold" aria-hidden="true">{{ u.nama[0] }}</span>
            <h3 class="mt-5 text-xl font-extrabold">{{ u.nama }}</h3>
            <p class="mt-2 text-tua/70">{{ u.info }}</p>
          </article>
        </TransitionGroup>
      </section>

      <section id="beasiswa" class="mx-3 scroll-mt-20 rounded-[2.5rem] bg-hijau px-5 py-16 text-white sm:mx-6">
        <div class="mx-auto max-w-3xl">
          <h2 class="text-3xl font-extrabold sm:text-4xl">Beasiswa</h2>
          <details v-for="b in beasiswa" :key="b.nama" class="mt-4 rounded-2xl bg-white/10 p-5 open:bg-white open:text-tua">
            <summary class="cursor-pointer text-lg font-extrabold">{{ b.nama }}</summary>
            <p class="mt-2">{{ b.info }}</p>
          </details>
        </div>
      </section>

      <section id="layanan" class="mx-auto max-w-6xl scroll-mt-20 px-5 py-20">
        <h2 class="text-3xl font-extrabold sm:text-4xl">Alur kegiatan mahasiswa</h2>
        <ol class="mt-8 grid gap-8 md:grid-cols-4">
          <li v-for="(l, i) in layanan" :key="l.judul" class="border-t-4 border-emas pt-4">
            <span class="text-3xl font-extrabold text-hijau">{{ i + 1 }}</span>
            <h3 class="mt-2 font-extrabold">{{ l.judul }}</h3>
            <p class="mt-1 text-tua/70">{{ l.info }}</p>
          </li>
        </ol>
      </section>
    </main>

    <footer class="bg-tua px-5 py-8 text-center text-white">Bagian Kemahasiswaan, Universitas Muhammadiyah PKU Surakarta</footer>
  </div>
</template>
