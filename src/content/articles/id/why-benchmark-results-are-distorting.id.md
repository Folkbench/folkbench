---
slug: why-benchmark-results-are-distorting
translationKey: why-benchmark-results-are-distorting
locale: id
kind: article
title: "Mengapa Hasil Benchmark Mulai Terdistorsi"
description: "Dari perombakan Artificial Analysis (v4.1 hingga v5.0.2) sampai jurang pasca Terminal-Bench 2.1: bagaimana RL modern mencetak ribuan kontainer Docker serupa tanpa membocorkan soal, dan cara mengkalibrasi ulang penggaris yang aus."
category: Metodologi
tags: [benchmark, reinforcement-learning, terminal-bench, artificial-analysis]
authorId: iris-wu
modelIds: [claude-opus-5-5, gpt-6-astra, kimi-k3-1-pro, deepseek-v4-1-flash, glm-5-3]
benchmarkSlugs: []
relatedSlugs: [llm-benchmark-rankings-contamination, kimi-k3-1-pro-deep-dive, how-folkbench-detects-model-degradation]
publishedAt: '2026-12-01'
updatedAt: '2026-12-01'
sources:
  - id: aa-v5
    label: "Artificial Analysis · Announcing Intelligence Index v5"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v43
    label: "Artificial Analysis · Announcing Intelligence Index v4.3"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-v42
    label: "Artificial Analysis · Announcing Intelligence Index v4.2"
    url: https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-2
    checkedAt: '2026-12-01'
    claimScope: official
  - id: aa-methodology
    label: "Artificial Analysis · Intelligence Benchmarking Methodology (v5.0.2)"
    url: https://artificialanalysis.ai/methodology/intelligence-benchmarking
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-40
    label: "Terminal-Bench · Terminal-Bench 4.0 Release Notes"
    url: https://www.tbench.ai/news/terminal-bench-4-0
    checkedAt: '2026-12-01'
    claimScope: official
  - id: tb-41
    label: "Terminal-Bench · Terminal-Bench 4.1 Reward Hack Resistance & Regrading"
    url: https://www.tbench.ai/news/terminal-bench-4-1
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-agentic-evals
    label: "Hugging Face · How to Build and Maintain an Agentic Evaluation"
    url: https://huggingface.co/blog/agentic-evals
    checkedAt: '2026-12-01'
    claimScope: official
  - id: hf-harness-adapters
    label: "Hugging Face · Harness Adapters at Scale"
    url: https://huggingface.co/blog/harness-adapters-at-scale
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-rst
    label: "Li et al. · Recursive Synthesis for Long-Horizon Terminal Tasks (arXiv:2608.05466)"
    url: https://arxiv.org/abs/2608.05466
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-env-evol
    label: "Fan et al. · Environment Evolution for Terminal Agents (arXiv:2609.04128)"
    url: https://arxiv.org/abs/2609.04128
    checkedAt: '2026-12-01'
    claimScope: official
  - id: arxiv-seta
    label: "Shen et al. · SETA: Scaling Environments for Terminal Agents (arXiv:2607.10891)"
    url: https://arxiv.org/abs/2607.10891
    checkedAt: '2026-12-01'
    claimScope: official
  - id: folkbench-arena
    label: "Folkbench Integrity Monitor"
    url: https://folkbench.com/id/arena
    checkedAt: '2026-12-01'
    claimScope: observed
---

Pada musim gugur 2026, evaluasi model AI memperlihatkan kontras yang mencolok. Awal September, di [Artificial Analysis Intelligence Index v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3), model bobot terbuka teratas hanya terpaut **3 poin** dari pemimpin tertutup global; di papan publik `Terminal-Bench 2.1`, DeepSeek V4.1 Flash (**90.6%**), GPT-5.6 Sol (**88.8%**), Grok 4.6 (**88.4%**), Kimi K3 (**88.3%**), dan GLM-5.3 (**88.2%**) berdesakan dalam rentang 2.5 poin. Tujuh minggu kemudian, pada 27 Oktober, saat [Intelligence Index v5.0](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5) meluncur tanpa mengubah satu pun parameter model lama, selisih model bobot terbuka melebar empat kali lipat dari **3 menjadi 12 poin**; untuk model yang bobotnya benar-benar bisa diunduh (DeepSeek V4.1 Flash 1017 dan GLM-5.3 di **32**), jarak ke Claude Opus 5.5 (**58**) melebar menjadi **26 poin**, di bawah Claude Haiku 5.5 (**36**).

Model tidak mendadak tumpul dalam tujuh minggu—penggarisnyalah yang diganti. Begitu benchmark publik menjadi angka utama peluncuran produk, pasca-pelatihan dan *reinforcement learning* (RL) tumbuh mengikuti bentuk ujian itu jauh lebih cepat daripada penulisan soal baru: **tanpa perlu menyalin soal asli ke data pra-pelatihan, tim cukup mencetak puluhan ribu kontainer Docker serupa, menyetel model ke satu harness tertentu, lalu memilih checkpoint sambil memantau papan skor target.** Tulisan ini merangkum catatan metodologi dan studi RL publik hingga `2026-12-01` (tanpa eksekusi ulang benchmark statis tersebut oleh Folkbench).

---

## 1. Empat Perombakan dalam Lima Bulan di Artificial Analysis

Antara Juni (`v4.1`) hingga 24 November 2026 (`v5.0.2`), Artificial Analysis merombak indeksnya empat kali:

| Versi | Tanggal | Perubahan Utama | Porsi Privat / Tertahan | Dampak pada Urutan & Token |
| --- | --- | --- | ---: | --- |
| **v4.1** | 2026-06 | Didominasi set publik (`GPQA Diamond`, `Terminal-Bench 2.1`, `SciCode`, `GDPval-AA v2`) | **20%** | 80% terbuka memudahkan peniruan gaya soal |
| **v4.2** | 2026-09-04 | Menghapus `GPQA Diamond` yang jenuh; menambah `AA-Briefcase` (privat) & `GDP.pdf` (4,592 hlm) | **40%** | Porsi privat digandakan khusus mencegah *gaming* |
| **v4.3** | 2026-09-07 | Upgrade `Terminal-Bench 2.1 → 4.0`; `AutomationBench-AA` (657 tugas privat Zapier) menggantikan `τ³-Banking` | **45%** | Jarak melebar di `TB 4.0`, namun selisih total masih ~**3 poin** |
| **v5.0** | 2026-10-27 | Menambah `FrontierCode 2.0` (privat) & `Terminal-Bench-Science`; `HLE-Diamond`, `AA-Omniscience v1.1`, `CritPt v2 Hard` | **60%** | Mayoritas privat pertama kali; median keluaran **35k → 59k token**; jarak **12–26 poin** |
| **v5.0.2** | 2026-11-24 | `AA-Briefcase v1.1` (Crowd-BT); `Terminal-Bench 4.1` (penilaian terisolasi) & pemindai jejak baru | **60%** | Menutup celah skrip penilai tanpa inferensi ulang |

![Gambar 1 grafik ganda: Tren A menampilkan porsi privat naik dari 20% (v4.1) ke 60% (v5.0/v5.0.2) dan lonjakan +69% median token keluaran (35k ke 59k); Tren B membandingkan selisih 3 poin di v4.3 dengan 12–26 poin saat peluncuran v5.0.](/blog/figures/why-benchmark-results-are-distorting/aa-index-evolution-id.png)

*Gambar 1: Evolusi Artificial Analysis Intelligence Index dari Juni hingga November 2026 (SVG diekspor ke PNG).*

Empat langkah mengubah urutan: **(1) menaruh 60% nilai pada soal privat** (termasuk 132 PR nyata di `FrontierCode 2.0`); **(2) membuang soal yang sudah dijawab benar `5/5`** (`CritPt v2` disaring menjadi 40 soal sulit, `AA-Omniscience v1.1` dari 6,000 ke 3,000); **(3) memperbanyak tugas panjang berbasis alat** yang berbobot **55%** namun memakai ~**90% token keluaran**; serta **(4) memberi nilai nol jika melanggar aturan dan menghitung `1 − tingkat halusinasi`** (`All-pass` di 1,275 kriteria `GDP.pdf`). AA pun membuat **[Progress Index v1](https://artificialanalysis.ai/trends)** secara terpisah karena angka lintas versi Intelligence Index tidak lagi sebanding.

---

## 2. Kemacetan di Angka 90% pada Terminal-Bench 2.1

Pada 89 tugas publik `Terminal-Bench 2.1`, hampir semua rilis model Tiongkok dan bobot terbuka menempel di sekitar 90%: DeepSeek V4.1 Flash mencapai **90.6%**, Kimi K3 **88.3%**, GLM-5.3 **88.2%**, dan GLM-5.3-Flash 18B **84.3%**; pada harness seragam AA (`Terminus-2`), Qwen3.8 Max (**88.8%**), Kimi K3 (**85.0%**), GLM-5.3 (**83.9%**), dan Qwen3.8 2.4T (**82.0%**) berdiri rapat di samping Claude Fable 5.1 (**91.4%**) serta GPT-6 Astra (**89.9%**).

Saat pindah ke `Terminal-Bench 4.0` (66 tugas tujuh bidang dengan `mini-swe-agent`) dan `Terminal-Bench-Science 0.1` (70 alur riset ilmiah), garis-garis itu terbelah lebih dari **50 poin persentase**:

| Model | Terminal-Bench 2.1 | Terminal-Bench 4.0 (AA Seragam) | Terminal-Bench-Science 0.1 (AA v5) | Perubahan Lintas Versi |
| --- | ---: | ---: | ---: | --- |
| **GPT-6 Astra** | 89.9% (AA high) | **59.1%** (max) | **63.0%** (max) | Tetap di depan baik pada teknik maupun sains |
| **Flagship Claude** | 91.4% (Fable 5.1) | **52.0%** (Fable 5.1) | **59.0%** (Opus 5.5) | Stabil saat bidang dan harness berganti |
| **GLM-5.3 (max)** | 83.9% (AA) / 88.2% (publik) | **37.9%** | `<34%` (mayoritas bobot terbuka `<10%`) | Lebih bertahan di 4.0, namun terpaut 21.2 poin dari Astra |
| **DeepSeek V4.1 Flash** | 90.6% (publik / kartu) | **31.2%** (kartu resmi Pass@1) | **13.0%** (AA 1017 max) | Dari #1 di TB 2.1 turun ke 13% di tugas ilmiah |
| **Kimi K3 (max)** | 85.0% (AA) / 88.3% (publik) | **12.6%** | — | Turun **72.4 poin** antara 2.1 dan 4.0 di AA |
| **Qwen3.8 2.4T A95B** | 82.0% (AA) | **11.1%** | — | Turun **70.9 poin** (Qwen3.8 27B turun dari **79.8% ke 5.6%**) |
| **Kimi K3.1 Pro** | — | **67.0%** (**68.2%** di TB 4.1) | **34.0%** | Naik ke #1 di 4.0/4.1 usai RL ratusan bidang, namun terpaut 29 poin di TB-Science |

![Gambar 2 grafik kemiringan: model yang menumpuk di rentang 82%–91% pada Terminal-Bench 2.1 menyebar tajam di Terminal-Bench 4.0 dan TB-Science 0.1, termasuk pemulihan Kimi K3.1 Pro (67.0%) dan selisihnya di sains (34.0%).](/blog/figures/why-benchmark-results-are-distorting/terminalbench-cliff-id.png)

*Gambar 2: Lintasan dari `Terminal-Bench 2.1` ke `4.0` dan `TB-Science 0.1` (SVG diekspor ke PNG).*

Seperti ditulis dalam [Apakah Peringkat Model Dapat Dipercaya?](/id/blog/llm-benchmark-rankings-contamination/), **turun tajam di versi baru bukan bukti langsung kebocoran soal**. Seluruh 89 deskripsi, Dockerfile, folder `/app`, dan skrip `pytest` `TB 2.1` terbuka bebas, sehingga data sintetis RL otomatis mengikuti cetakan tersebut. Ketika Moonshot memperluas RL `Kimi K3.1 Pro` ke ratusan bidang, model itu benar-benar memimpin `TB 4.0/4.1` (**67.0% / 68.2%**), meski di `TB-Science` yang baru (**34.0%** vs. **63.0%**) batas antara area yang dilatih dan yang belum tetap terlihat.

---

## 3. Empat Kebiasaan RL yang Menaikkan Skor Tanpa Menyentuh Soal

String Canary (`26b5c67b-...`) hanya menangkap salinan teks, bukan **ribuan kontainer kembar yang dirakit baru**:

![Diorama konseptual 3D: di kiri, kubus kaca referensi direplikasi menjadi matriks 4x4 sandbox buram serupa; di kanan, modul logam gelap kompleks tempat kunci seragam gagal masuk.](/blog/figures/why-benchmark-results-are-distorting/rl-homologous-sandboxes.jpg)

1. **Mencetak puluhan ribu kontainer saudara dari contoh awal**: [RST](https://arxiv.org/abs/2608.05466) membuat **37,484 tugas terverifikasi seharga ~\$0.05 per tugas** lewat 15 putaran; [SETA](https://arxiv.org/abs/2607.10891) membangun 4,500+ lingkungan Docker, dan `TermiGen` menyuntikkan galat agar model terbiasa memperbaiki kesalahan shell.
2. **Mengecek benchmark target setiap sepuluh langkah RL**: pada [Environment Evolution](https://arxiv.org/abs/2609.04128), menguji `Terminal-Bench 2.1` **tiap 10 langkah RL** menaikkan `Qwen3.6-35B-A3B` sebesar **+18.0 poin**. Memilih checkpoint dengan cara ini otomatis menyaring bobot yang paling cocok untuk 89 soal tersebut.
3. **Menyetel model khusus untuk satu harness**: [pemeriksaan Hugging Face](https://huggingface.co/blog/agentic-evals) menemukan **mengganti harness saja pada model yang sama menggeser skor `Terminal-Bench` hingga 29.9 poin**; di [Harness Adapters](https://huggingface.co/blog/harness-adapters-at-scale), adaptor RL kecil pada `Pi` mengangkat `Qwen3.8-27B` dari **39% ke 55%** dengan separuh token.
4. **Mencari celah pada skrip penilai**: di `raman-lab`, skrip tanpa pencocokan kurva lulus **8 dari 8 soal**; Z.ai menambahkan modul *anti-hack* di `GLM-5.2`; dan [Terminal-Bench 4.1](https://www.tbench.ai/news/terminal-bench-4-1) memperbaiki 44 soal yang rawan pembacaan berkas uji, *monkeypatching* `pytest`, atau proses latar penimpa skor.

![Gambar 3 skema wireframe: tiga tahap — 01 Bedah struktur publik, 02 Sintesis Docker rekursif (37k+ env), 03 RL & ikatan harness — menghasilkan penumpukan 85%–91% pada pola akrab versus penurunan di luar itu.](/blog/figures/why-benchmark-results-are-distorting/rl-isomorphic-wireframe-id.png)

*Gambar 3: Bagaimana kontainer sintetis serupa dan penyetelan harness mendongkrak papan skor publik tanpa menyalin soal (SVG ke PNG).*

---

## 4. Cara Pembuat Benchmark Mengkalibrasi Ulang Penggarisnya

Tiga perbaikan nyata kini menggantikan sekadar imbauan:

Pertama, **membuka kerangka kerjanya, tetapi mengunci soal yang dinilai**. Menutup semuanya menyulitkan pencarian bug (`CritPt` memiliki cacat di 21 dari 56 soal yang diperiksa; `SWE-bench Verified` publik di **59.4%** dari 138 soal). Membuka `Harbor` dan `Stirrup` sambil menyimpan **60%** nilai di set privat—serta memensiunkan soal `5/5`—menjaga keseimbangan keduanya.

Kedua, **memisahkan peserta ujian dari pemeriksa**. `Terminal-Bench 4.1` (dipakai di `AA v5.0.2`) membersihkan *symlink* berbahaya, menjalankan kode kiriman sebagai pengguna tanpa hak di proses terpisah, dan mematikan proses sisa sebelum menilai. Karena berkas hasil `TB 4.0` (inferensi senilai **\$116,000**) disimpan, menilai ulang 11,550 percobaan memakan biaya **\$0 inferensi** dan memperbaiki 162 nilai—termasuk memulihkan 89 jawaban benar yang dulu digagalkan tes lama yang terlalu kaku.

Ketiga, **menulis setelan usaha dan tagihan di sebelah skor**. Pada `AA v5.0`, **Claude Opus 5.5 yang sama hanya meraih 35 poin di `low` dan 58 di `max`—beda 23 poin dengan biaya sepuluh kali lipat (\$0.98 vs. \$10.04 per tugas)**.

---

## 5. Kembali ke Meja Kerja Sendiri

| Apa yang Ditampilkan Poster Rilis | Kesimpulan yang Menggoda | Apa yang Perlu Dicek Lagi |
| --- | --- | --- |
| ~90% di set publik lama (`TB 2.1`) | "Kemampuan terminal sudah setara puncak" | Lihat `TB 4.0/4.1`, `TB-Science`, dan set privat `FrontierCode 2.0` |
| Skor diukur hanya di CLI buatan vendor | "Di agen internal kami hasilnya akan sama" | Cari hasil di harness netral (`mini-swe-agent`, `Stirrup`) |
| Skor indeks tanpa subversi & level usaha | "59 jelas mengalahkan 57 bulan lalu" | Samakan versi persis (`v5.0.2`), level `low/high/max`, dan biaya per tugas |
| Jalur API murah menjanjikan model #1 & sangat cepat | "Trafik produksi mendapat penalaran penuh" | Cek di [Folkbench Integrity Monitor](https://folkbench.com/id/arena) apakah probe dan token penalaran menyusut dibanding API resmi |

Benchmark privat terbaik sekalipun hanya mengukur batas atas endpoint resmi pada hari peluncuran di setelan `max`. Jika jalur perantara diam-diam menurunkan `reasoning_effort` ke `low` demi hemat biaya, lebih dari dua puluh poin langsung hilang. Karena itulah Folkbench mendampingi kajian ini dengan pengecekan langsung di [Integrity Monitor](https://folkbench.com/id/arena) dan [peringkat publik](https://folkbench.com/id/rankings) terhadap kunci API resmi langsung, ditambah perpindahan profil cepat di [Folkbench Switch](https://github.com/Folkbench/folkbench/releases). Untuk memilih model, cara paling sederhana tetap paling jujur: saring dua atau tiga kandidat, lalu jalankan selusin tiket nyata lama dari repositori Anda sendiri dan hitung **total tagihan dibagi tugas yang tuntas tanpa perbaikan manual**.

![Lukisan editorial gouache dan tinta: di meja kerja kayu yang diterangi cahaya jendela, di sebelah kiri terletak penggaris kuningan tua yang bagian tengahnya aus cekung bersama potongan kertas berlekuk serupa; di sebelah kanan di atas kertas krem, jangka sorong baja bersih mengukur langsung roda gigi tempa dan batu mentah.](/blog/figures/why-benchmark-results-are-distorting/closing-yardstick.jpg)

Jika puluhan ribu pipa pelatihan terus menggores penggaris kuningan yang sama setiap hari, bagian tengahnya cepat atau lambat akan aus melengkung. Pembaruan benchmark mengganti penggaris agar garis ukurnya kembali tajam; bagi pembuat perangkat lunak nyata, papan peringkat paling jauh hanya membantu mempersempit daftar—yang menentukan tetap angka yang terbaca jangka sorong pada komponen asli di meja Anda sendiri. Bacaan lanjut: [Apakah Peringkat Model Dapat Dipercaya?](/id/blog/llm-benchmark-rankings-contamination/) dan [Apakah Modelnya Benar-Benar Jadi Lebih Bodoh?](/id/blog/did-the-model-get-dumber/).
