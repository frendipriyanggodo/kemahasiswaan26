# Landing Page Kemahasiswaan UMPKU (Nuxt)

## Jalankan di komputer
Butuh Node.js 22 dan Git.

    npm install
    npm run dev      # buka http://localhost:3000

## Unggah ke GitHub

    git init
    git add .
    git commit -m "Landing page kemahasiswaan"
    git branch -M main
    git remote add origin https://github.com/frendipriyanggodo/kemahasiswaan26.git
    git push -u origin main

## Online gratis (repo publik)
Settings > Pages > Source: GitHub Actions. Lalu buka tab Actions dan jalankan ulang bila perlu.
Alamat: https://frendipriyanggodo.github.io/kemahasiswaan26/

## Urutan belajar
1. app/data/site.js : ganti teks dan data
2. app/app.vue : ref, computed, v-for, @click
3. app/assets/main.css : warna dan tampilan responsif
4. Latihan: pindahkan tiap section ke folder app/components/
