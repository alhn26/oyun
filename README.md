# 🐉 AI Dungeon Master: Sesli & İnteraktif D&D Rol Yapma Oyunu

Yapay zeka destekli, hikayeyi hem **sesli olarak dinleyebileceğin** hem de **metin olarak okuyup yönetebileceğin** dinamik bir Dungeons & Dragons (D&D) tabanlı rol yapma (RPG) oyunu. Hikayeler birbirine bağlı olarak ilerler ve seçilen temadan ya da ana konudan sapmadan tutarlı bir macera sunar.

---

## 🎮 Oyun Akışı ve Karakter Oluşturma

Oyuna başlarken oyuncu adım adım kendi kahramanını ve macerasını şekillendirir:

1. **Irk Seçimi (~20 Irk):** İnsan, Elf, Cüce, Yarı-Ork, Tiefling, Dragonborn, Halfling, Gnome vb. yaklaşık 20 farklı ırk. Her ırkın kendine özgü pasif bonusları, başlangıç stat artıları ve özel yetenekleri bulunur.
2. **Sınıf Seçimi (~10 Sınıf):** Savaşçı (Fighter), Büyücü (Wizard), Hırsız (Rogue), Rahip (Cleric), Korucu (Ranger), Ozan (Bard), Barbar (Barbarian), Paladin, Warlock ve Keşiş (Monk).
3. **Kimlik Oluşturma:** Karakterin adı, cinsiyeti ve kısa geçmiş özeti.
4. **Hikaye Teması Seçimi:**
   - ⚔️ **Fantezi (High Fantasy):** Klasik epik maceralar, ejderhalar ve krallıklar.
   - 🌑 **Dark Fantezi:** Karanlık, acımasız, ahlaki ikilemlerle dolu hayatta kalma hikayeleri.
   - 🔍 **Gizem Çözme:** Dedektiflik, ipucu toplama, entrika ve bulmaca odaklı senaryolar.
   - 🧭 **Keşif:** Bilinmeyen kıtalar, antik harabeler ve tehlikeli zindanlar.
   - ❤️ **Aşk (Romantik Fantezi):** İlişkiler, diplomasi ve duygusal kararların ön planda olduğu hikayeler.
5. **Oynanış Modu Seçimi:**
   - ✍️ **Game Mod (Serbest Yazım):** Oyuncu ne yapmak istediğini kendi cümleleriyle yazar; yapay zeka dünyayı buna göre şekillendirir.
   - 🎯 **Sandbox Mod (Seçenekli):** Yapay zeka her sahnede oyuncuya hikayeyi ilerletecek **5 farklı aksiyon şıkkı** sunar.
6. **D&D Stat & Yetenek Puanı Dağıtımı:** D&D kurallarına uygun olarak temel niteliklere puan dağıtımı (**STR** - Güç, **DEX** - Çeviklik, **CON** - Dayanıklılık, **INT** - Zeka, **WIS** - Bilgelik, **CHA** - Karizma).
7. **Bağlantılı Hikaye ve Bölüm Geçişleri:** Tamamlanan bölümler veya açılan yeni hikayeler kopuk başlamaz; önceki seçimlerin etkileri, karakter ilişkileri ve kazanımlar sonraki bölümlere taşınır.

---

## ⚔️ Temel Oynanış Mekanikleri

- **Sesli ve Yazılı Anlatım:** Yapay zeka hikaye anlatıcısı (DM) sahneleri hem ekranda metin olarak gösterir hem de **Text-to-Speech (TTS)** teknolojisiyle seslendirir. Oyuncu istediği an sesi açıp kapatabilir.
- **Can (HP) ve Deneyim (EXP) Sistemi:**
  - Savaşlarda ve tuzaklarda azalan, dinlenme veya iksirlerle dolan dinamik **Can Barı**.
  - Görev tamamlama, düşman yenme ve başarılı zar atışlarıyla dolan **EXP Barı** ve seviye atlama (Level Up) sistemi.
- **Envanter, Çanta ve Kuşanma (Equipment):**
  - **Çanta (Inventory):** Kazanılan ganimetler, altınlar, iksirler ve görev eşyaları.
  - **Kuşanılan Eşyalar (Equipped):** Silah, zırh, kalkan ve aksesuar slotları.
  - **Eşya Dayanıklılığı (Durability):** Savaşlarda veya kritik başarısızlıklarda eşyalar hasar alabilir, körelebilir veya **kırılabilir**; tamir edilmeleri gerekebilir.
- **Gelişmiş Yetenek Ağacı (Skill Tree):**
  - **Pasif Yetenekler:** Güç (STR), defans (AC), kritik vuruş şansı veya ikna kabiliyeti gibi istatistikleri kalıcı olarak artırır.
  - **Aktif Yetenekler:** Savaş sırasında özel saldırı/büyü yapmak veya savaş dışında gizlilik (Stealth), kilit açma, ikna gibi durumlarda kullanılmak üzere bekleme süreli (cooldown) veya kaynak harcayan yetenekler.

---

## 💡 Eklenen Tamamlayıcı Sistemler (Teknik & Oynanış)

Oyunun gerçek bir D&D deneyimi sunması ve teknik olarak sorunsuz çalışması için eklenen kritik detaylar:

- **🔗 Hikaye Sürekliliği (Campaign Continuity):** Seçimlerin, verilen sözlerin, açık kalan görevlerin ve yaşanan olayların sonraki sahnelere ve bölümlere zincirleme şekilde bağlanması.
- **🧭 Konudan Sapmama & Odak Koruması (Plot Anchor):** Yapay zekanın seçilen temadan (fantezi, dark fantezi, gizem, keşif, aşk), aktif hedeften ve mevcut sahne mantığından kopmamasını sağlayan sabit görev ve dünya kuralları.
- **🎲 D20 Zar Sistemi (Zar Atma Mekaniği):** Bir saldırı yaparken, tuzaktan kaçarken veya birini ikna etmeye çalışırken **20'lik zar (d20)** atılır. Zar sonucu + karakter statları = başarı veya kritik başarısızlık (Critical Fail).
- **🧠 Yapay Zeka Hafızası (Context / Lorebook):** Uzun ve birbirine bağlı hikayelerde yapay zekanın önceki olayları, NPC ilişkilerini ve çantadaki eşyaları unutmaması için özet hafıza sistemi.
- **💾 Kayıt Sistemi (Save / Load):** Oyuncunun karakterini, canını, çantasını ve kaldığı sahneyi kaydedip daha sonra devam edebilmesi.
- **🏕️ Dinlenme Mekaniği (Short & Long Rest):** Can yenilemek ve yetenek kullanım haklarını sıfırlamak için kamp kurma veya handa konaklama.
- **💰 Ekonomi ve Tüccar Sistemi:** Savaş ganimetlerini satıp yeni silah/zırh alma veya kırılan eşyaları tamir ettirme.

---

## 🛠️ Planlanan Teknoloji Yığını (Tech Stack)

- **Arayüz (Frontend):** Mobil veya Web (HTML/CSS/JS veya React / Flutter)
- **Yapay Zeka Hikaye Motoru (LLM):** DM rolü, tema/konu takibi ve oyun durumu (can, envanter, görev) yönetimi
- **Seslendirme (TTS):** Text-to-Speech seslendirme ve metin okuma desteği
- **Veri Kaydı:** Karakter, envanter, kayıtlı oyun ve hikaye sürekliliği verilerinin saklanması

---

## 📋 Geliştirme Yol Haritası (To-Do)

- [ ] **Aşama 1:** 20 Irk ve 10 Sınıf verilerinin yapılandırılması
- [ ] **Aşama 2:** Karakter oluşturma, tema/mod seçimi ve stat dağıtım ekranının tasarlanması
- [ ] **Aşama 3:** Bağlantılı hikaye ve konudan sapmama kurallarıyla DM motorunun (Game Mod & 5 şıklı Sandbox Mod) kurulması
- [ ] **Aşama 4:** Can barı, EXP barı, çanta, kuşanılan eşyalar ve eşya kırılma mekaniklerinin eklenmesi
- [ ] **Aşama 5:** Aktif/Pasif yetenek ağacı ve sesli anlatım (TTS) entegrasyonu
