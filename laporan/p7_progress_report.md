# Progress Report Pra-UTS SIMUTEH | M Syaqiran Nur Fadlillah (2330511091)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1091), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dan izin: pengambilan foto langsung di unit sortir kelompok tani/kebun teh menggunakan alas nampan standar dengan surat izin pengambilan data lapangan dan persetujuan mitra kelompok tani (tanpa memuat identitas pribadi petugas).
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.993,
   kondisi terburuk kontras_rendah = 0.979);
   rangkaian P7: akurasi kelas 1.000, galat persen bercak 0.205,
   galat jumlah bercak 0.25, IoU bercak 0.826.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): batas hijau segmentasi daun dinilai rapi mengikuti kontur daun pada kondisi normal, gelap, terang, maupun bayangan; namun mitra meminta validasi ambang batas persentase mutu (ringan vs berat) agar sesuai standar sortir pabrik dan mengecek bercak bertumpuk (seperti pada teh_043 dan teh_044) agar tidak terhitung kurang.
6. Risiko dan rencana sesudah UTS: risiko domain shift saat beralih dari citra sintetis ke daun teh asli di lapangan (variasi tekstur urat daun, sobekan tepi daun, kilap embun, serta warna bercak penyakit yang lebih beragam); rencana sesudah UTS adalah mengakuisisi dataset foto daun teh nyata, mengkalibrasi ulang parameter praproses dan segmentasi (terutama jarak_min watershed), serta menguji ketahanan sistem di kondisi pencahayaan ruang sortir sebenarnya.
