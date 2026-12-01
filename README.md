# UT Morph — Forge 1.20.1

Port (tulis ulang) dari add-on Bedrock **Undertale Blockynovella alpha 1.5** menjadi mod Forge 1.20.1 + GeckoLib 4.8.6,
berfokus pada sistem **Morph** dan **skill**.

## Cara pakai
1. Butuh JDK 17 + internet (untuk Forge). Buat Gradle wrapper: `gradle wrapper --gradle-version 8.8` (atau salin wrapper dari Forge MDK 1.20.1).
   Tanpa PC: push folder ini ke GitHub, workflow `.github/workflows/build.yml` akan membangun jar dan menyimpannya di tab Actions > Artifacts.
2. `./gradlew build` -> jar ada di `build/libs/`. Uji: `./gradlew runClient`.
3. Di game: ambil item **Morph Soul** (tab Tools & Utilities) lalu klik kanan untuk ganti morph
   (Sans -> Undyne -> Papyrus -> manusia). Jongkok + klik kanan = kembali jadi manusia.
   Atau pakai command (OP): `/utmorph set sans`, `/utmorph set undyne [pemain]`, `/utmorph clear`.
4. Skill: tombol **Z / X / C** (bisa diubah di Controls > UT Morph).

## Morph & skill
| Morph | Z | X | C | Pasif |
|---|---|---|---|---|
| Sans | Gaster Blaster (sinar 40 blok) | Bone Wave (gelombang tulang 14 blok) | Shortcut (teleport 12 blok + kebal sesaat) | HP -5 hati, 25% MISS (menghindar) |
| Undyne | Spear Throw (5 tombak) | Spear Eruption (tombak dari lantai di bawah musuh) | Green Shield (blok depan 3 detik) | +10 hati, +3 damage |
| Papyrus | Blue Bone Wave | Cool Dude Dash | - | +15% kecepatan |

Angka damage/cooldown ada di `skill/SkillHandler.java` dan `Morph.java`.

## Aset yang dikonversi otomatis dari add-on
- Model `geo/*.geo.json` (Sans, Undyne armor, Papyrus, Gaster Blaster, Spear Floor), `format_version` diubah ke 1.12.0.
- Animasi Bedrock -> `animations/*.animation.json` (nama animasi asli dipertahankan).
- Tekstur & suara terpilih (`sounds.json` dibuat ulang untuk namespace `utmorph`).

## Boss Sans (baru)
Ambil **Sans Spawn Egg** (tab Spawn Eggs), klik kanan di tanah. Boss punya boss bar, 3 fase, dan animasi GeckoLib.
| Fase | Serangan |
|---|---|
| 1 (HP>60%) | Gaster Blaster (membidik, terkunci ~5 tick sebelum tembak), Bone Wave |
| 2 (25-60%) | + Gravity Slam (angkat lalu banting), Teleport Strike (muncul di belakang), blaster ganda, bone biru |
| 3 (<25%) | "Bad Time": mata menyala, serangan lebih cepat, Blaster Ring (4 blaster mengepung) |

Sans menghindar (teleport, 30/42/55% per fase). Setelah 4x menghindar beruntun atau setelah Blaster Ring dia **kelelahan** 4-5 detik dan menerima damage 1.5x - itu celah menyerang.
Drop: Morph Soul, tulang, berlian. Angka HP/damage ada di `SansBossEntity.createAttributes()` dan `tickAttack()`.

## Perbaikan morph
- GeckoLib disamakan ke 4.8.6 (build.gradle, gradle.properties, mods.toml) + jar cadangan di `libs/`.
- Sans: ketchup, sisir, HP, keringat, dan mata Bad Time tidak lagi tampil menumpuk (animasi `*_off` ditambahkan).
- Undyne: helm dan variasi wajah (uwu, what, gigi ekstra, dll.) disembunyikan lewat animasi `animation.utmorph.undyne_hide` (daftar bone ini tebakan; ubah di `undyne.animation.json` bila ada yang salah).
- `BoneWaves` dipisah dari `SkillHandler` agar dipakai pemain dan boss.
- Gaster Blaster: damage & target bisa diatur (`setDamage`, `setTarget`).
- Ikon mod: `logo.png`. Telur Sans: `textures/item/sans_spawn_egg.png`.

## Belum dipindahkan
AI boss fight Undyne, sistem dialog lengkap, UI HP/battle box, spawn egg, hotdog stand, Plush Chara,
Gaster, worldgen/structure, shader/`.material`, dan lagu tema. Semua itu bergantung pada Molang/animation controller/
`.mcfunction` Bedrock dan harus ditulis ulang sebagai AI goal Java.

## Catatan teknis
- Belum pernah dikompilasi (lingkungan pembuatnya tanpa JDK penuh/internet). Nama method GeckoLib sudah dicek langsung ke jar 4.8.6, tapi kemungkinan masih ada perbaikan kecil saat build pertama.
- Beberapa animasi Bedrock memakai Molang kamera (`q.rotation_to_camera`, dsb.) yang tidak semuanya didukung GeckoLib;
  efeknya hanya mata/wajah tidak mengikuti kamera.
- Orientasi Gaster Blaster/tombak mungkin perlu di-offset di `FacingEntityRenderer.applyRotations`.
- Model pemain vanilla (termasuk nametag & item di tangan) disembunyikan saat morph.

## Kredit & lisensi
Aset (model, tekstur, suara) berasal dari add-on karya Venz Jero (owner/animator/model), Spike Craft (coder),
Leodz3e, ValeraBro12, dsb.; karakter milik Toby Fox/Undertale. Minta izin kreator asli sebelum mendistribusikan
mod ini secara publik; untuk penggunaan pribadi aman dipakai apa adanya.
