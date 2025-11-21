from datetime import datetime

# ============================================================
# Fungsi untuk menghitung prioritas tugas
# ============================================================
def hitung_prioritas(deadline, durasi, kesulitan):
    # Hitung selisih hari dari hari ini
    selisih_hari = (deadline - datetime.now()).days

    # Skor deadline (semakin dekat semakin besar)
    if selisih_hari <= 0:
        nilai_deadline = 5
    elif selisih_hari <= 1:
        nilai_deadline = 4
    elif selisih_hari <= 3:
        nilai_deadline = 3
    elif selisih_hari <= 5:
        nilai_deadline = 2
    else:
        nilai_deadline = 1

    # rumus prioritas → bisa kamu modifikasi
    prioritas = (nilai_deadline * 2) + durasi + kesulitan
    return prioritas


# ============================================================
# Daftar tugas (contoh data tugas siswa)
# ============================================================
tugas_list = [
    {
        "nama": "Tugas Matematika - Pengerjaan Persamaan",
        "deadline": datetime(2025, 11, 20, 23, 59),
        "durasi": 3,
        "kesulitan": 3
    },
    {
        "nama": "Makalah IPS tentang Ekonomi",
        "deadline": datetime(2025, 11, 19, 17, 00),
        "durasi": 4,
        "kesulitan": 2
    },
    {
        "nama": "Ringkasan Bab 5 Sejarah",
        "deadline": datetime(2025, 11, 23, 20, 00),
        "durasi": 2,
        "kesulitan": 1
    },
    {
        "nama": "Bahasa Inggris - Buat Dialog",
        "deadline": datetime(2025, 11, 22, 18, 00),
        "durasi": 1,
        "kesulitan": 2
    }
]


# ============================================================
# Hitung prioritas setiap tugas
# ============================================================
for t in tugas_list:
    t["prioritas"] = hitung_prioritas(t["deadline"], t["durasi"], t["kesulitan"])


# ============================================================
# Urutkan berdasarkan prioritas terbesar → terkecil
# ============================================================
tugas_list = sorted(tugas_list, key=lambda x: x["prioritas"], reverse=True)


# ============================================================
# Tampilkan hasil
# ============================================================
print("\n=== URUTAN TUGAS YANG HARUS DIKERJAKAN ===\n")

for i, t in enumerate(tugas_list, start=1):
    print(f"{i}. {t['nama']}")
    print(f"   Deadline      : {t['deadline'].strftime('%d-%m-%Y %H:%M')}")
    print(f"   Estimasi      : {t['durasi']} jam")
    print(f"   Kesulitan     : {t['kesulitan']} / 3")
    print(f"   Skor Prioritas: {t['prioritas']}")
    print("-" * 50)
