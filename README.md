# 3D Head & Neck Dental Anatomy Atlas

Interactive 3D Head & Neck Dental Anatomy Viewer built with custom WebGL PBR shading (Cook-Torrance GGX + Subsurface Scattering) and real CT/MRI-derived medical meshes (**171 anatomical structures / 138,327 triangles**) packed into a single self-contained `index.html`.

ออกแบบมาเพื่อใช้ประกอบการอธิบายโครงสร้างศีรษะและลำคอทางทันตกรรมแบบ 3 มิติ (ภาษาไทย + อังกฤษ)

## Key Dental Structures Included

- **กล้ามเนื้อบดเคี้ยว (Muscles of Mastication):** Temporalis, Masseter (Superficial & Deep), Medial Pterygoid, Lateral Pterygoid (Superior & Inferior heads)
- **เส้นประสาทที่มาเลี้ยงฟันและลิ้น (Dental & Lingual Nerves):** Trigeminal Ganglion (CN V), Ophthalmic (V1), Maxillary (V2: PSA, MSA, ASA), Mandibular (V3: Inferior Alveolar, Mental, Mylohyoid, Long Buccal), Lingual Nerve & Chorda Tympani (CN VII), Hypoglossal (CN XII), Glossopharyngeal (CN IX), Facial Nerve (CN VII)
- **โพรงอากาศไซนัส (Paranasal Sinuses):** Maxillary Sinus, Frontal Sinus, Ethmoid Air Cells (Ant/Mid/Post), Sphenoid Sinus, Nasal Cavity Mucosa
- **ลิ้นและเพดานอ่อน (Tongue & Soft Palate):** Tongue, Soft Palate, Uvula, Genioglossus, Hyoglossus
- **พื้นปากและต่อมน้ำลาย (Floor of Mouth):** Mylohyoid, Geniohyoid, Digastric, Sublingual Gland, Submandibular Gland & Wharton's Duct
- **กระพุ้งแก้มและต่อมพาโรติด (Buccal Region):** Buccinator, Orbicularis Oris, Buccal Fat Pad (Bichat), Parotid Gland & Stensen's Duct
- **โครงกระดูก ฟัน และหลอดเลือด:** Cranium, Maxilla, Mandible, TMJ Articular Disc, 28 Permanent Teeth, Gingiva, Cervical Spine (C1–C7), Hyoid, Larynx, Sternocleidomastoid, Dental Arteries & Veins, and Translucent Head & Neck Bust

## Features

- **9 Teaching Presets:** Overview 3/4, Half-Dissected (Superficial Right / Deep Left), Mastication, Dental & Lingual Nerves, Paranasal Sinuses, Oral & Floor of Mouth, Buccal/Cheek, Dental Vessels, and Mid-Sagittal Cutaway
- **3-Axis Cutaway Slicer:** Real-time Sagittal (X), Coronal (Z), and Axial (Y) cross-section clipping
- **Depth Pre-Pass X-Ray Controls:** Smooth opacity sliders for bone (X-Ray) and translucent skin contour
- **Interactive 3D Picking & Clinical Panel:** Click any 3D structure or floating callout label to read Origin, Insertion, Innervation, and Dental Clinical Relevance in Thai & English

## Usage

Open `index.html` directly in any modern browser, or enable **GitHub Pages** (`Settings → Pages → Branch: main / root`) to host it live at `https://benzsutthi.github.io/3Danatomy/`.

## Anatomical Data Attribution & License

- **Z-Anatomy** — Open-source 3D anatomy atlas by Gauthier Kervyn, Lluís Vinent, and contributors, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **BodyParts3D** — © The Database Center for Life Science (DBCLS), licensed under [CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en).
- Derived 3D mesh bundle in `index.html` is distributed under **CC BY-SA 4.0**.
