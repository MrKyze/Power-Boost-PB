# ⚡ Power Boost V1

**Power Boost V1**, Windows 10 ve Windows 11 sistemler için geliştirilmiş; tamamen yedeklenebilir ve tek tıkla geri alınabilir bir **güç planı, sistem optimizasyonu, donanım/FPS testi ve oyun içi grafik ayarları** aracıdır.

---

## ✨ Özellikler
Turkish
### 1. Akıllı Güç Planları & Hibrit İşlemci Desteği
- **3 Hazır Profil:** `Maksimum Performans`, `Dengeli` ve `Pil Tasarrufu`.
- **12 Ayrı Priz / Pil Ayarı:** İşlemci alt/üst sınırları, ekran/uyku/disk süreleri ve ekran parlaklığı özelleştirmesi.
- **Gelişmiş Donanım Ayarları:** Nihai Performans şablonu (pilsiz cihazlarda), işlemci boost modu ve politikası (`PERFBOOSTMODE` / `PERFBOOSTPOL`), enerji tercihi (`PERFEPP`), çekirdek park etme (`CPMINCORES` + hibrit `Efficiency Class 1`), PCIe ASPM, USB seçmeli askıya alma, Wi-Fi güç modu ve soğutma politikası.
- **Güvenli Yedekleme:** İlk değişiklikten önce mevcut Windows güç planı ve kayıt defteri değerleri yedeklenir; **"Önceki ayarlara dön"** ile tüm değişiklikler eski haline getirilir.

### 2. Oyun ve FPS Hızlandırma
- **Oyun Zamanlama ve GPU Önceliği:** Windows MMCSS (`Tasks\Games`), `SystemResponsiveness`, `NetworkThrottlingIndex` ve `Win32PrioritySeparation` optimizasyonu.
- **EcoQoS / Güç Kısıtlamasını Kapatma:** `PowerThrottlingOff` ve hibrit işlemcilerde performans çekirdeklerini (`P-Core`) tercih eden zamanlama ilkeleri.
- **Oyunlara Yüksek GPU Önceliği:** Kurulu ve çalışan oyunlara Windows Grafik Ayarları üzerinden Yüksek Performanslı GPU tercihi (`GpuPreference=2`) atar.
- **Canlı Oyun Önceliği & Arka Plan Kısıtlama:** Açık oyun süreçlerinin önceliğini yükseltir (`AboveNormal` + EcoQoS kapalı), arka plandaki tarayıcı/başlatıcı süreçlerini (`BelowNormal` + EcoQoS açık) oyun süresince sınırlar; Power Boost V1 açıkken sonradan açılan oyunları da otomatik izler.
- **Bekleyen RAM Önbelleği Temizliği:** Aktif uygulamalara dokunmadan kullanılmayan *Standby* RAM önbelleğini temizler.
- **Windows Oyun & Masaüstü Ayarları:** Oyun Modu, Xbox Game DVR arka plan kaydını kapatma, Windows 11 22H2+ pencereli oyun ve VRR iyileştirmeleri, arka plan UWP uygulamalarını durdurma, animasyon/saydamlık kapatma ve siyah duvar kâğıdı seçenekleri.

### 3. Donanım Testi, Tahmini FPS ve Gerçek Oyun İçi Ölçüm
- **~7 Saniyelik Sentetik Benchmark (Oyun Açmadan):**
  - **İşlemci:** Tek çekirdek ve çok çekirdek matematiksel işlem hızı.
  - **RAM:** 64 MB bellek bloklarıyla kopyalama bant genişliği (`GB/sn`).
  - **Ekran Kartı:** `Vortice.Direct3D11` üzerinde 1080p off-screen ray-marching shader işleme süresi (`ms/kare`).
  - Sonuçlara ve seçilen çözünürlük/kaliteye göre 10 popüler oyun için tahmini FPS ve profiller arası karşılaştırma sunar.
- **Gerçek Oyun İçi FPS Ölçümü (PresentMon):** Gömülü (SHA-256 doğrulamalı) `PresentMon.exe` ile çalışan oyundan 30 saniyelik gerçek kare verisi toplayarak ortalama FPS ve `%1 düşük` değerlerini kaydeder.

### 4. 10 Oyun İçin Oyun İçi Grafik Ayarları (3 Hazır Mod)
Desteklenen 10 oyun (`Valorant`, `Counter-Strike 2`, `League of Legends`, `Fortnite`, `Apex Legends`, `Call of Duty: Warzone`, `Overwatch 2`, `GTA V`, `Cyberpunk 2077`, `Rocket League`) için:
- **Maksimum Performans**, **Dengeli** ve **Kalite** ayar tabloları.
- Yerel yapılandırma dosyası desteklenen 9 oyunda dosyaları otomatik tespit etme, **orijinali yedekleyip tek tıkla uygulama** ve **yedekten geri yükleme** (nişangâh, hassasiyet ve çözünürlük gibi kişisel ayarlar korunur).

### 5. 4 Dahili Arayüz Teması
- `Yılbaşı Sürümü` • `Siber Neon` • `Kızıl Turbo` • `Zümrüt Pro`

---

## 🛠️ Teknoloji Yığını
- **.NET 10 (`net10.0-windows`)** — WPF + Windows Forms (x64 self-contained single-file)
- **Vortice.Direct3D11 & Vortice.D3DCompiler (`3.9.0`)** — Donanım hızlandırmalı Direct3D 11 sentetik grafik testi
- **PresentMon** — İsteğe bağlı gerçek oyun içi kare süresi (`msBetweenPresents`) ölçümü
- **Windows Native / Registry / `powercfg.exe`** — Yönetici izni gereken işlemler yalnızca değişiklik uygulanırken UAC ile yürütülür

---

## 📦 Kurulum ve Kullanım
1. Releases sayfasından **Power Boost V1** `.exe` dosyasını indirin (kurulum gerektirmez, tek dosyadır).
2. Programı çalıştırın, istediğiniz **Tema** ve **Performans Profili** seçeneklerini düzenleyin.
3. Profil kartına tıklayıp Windows yönetici onayını (UAC) verin.
4. İsterseniz **"FPS testi"** ile donanım/oyun ölçümleri yapın veya oyun içi ayarlar bölümünden seçtiğiniz oyunun config dosyasına ön ayar uygulayın.
5. Tüm sistem değişikliklerini geri almak için sağ alttaki **"Önceki ayarlara dön"** düğmesini kullanın.

---

## ⚠️ Bilgilendirme
- *"Oyun açmadan FPS testi"* bölümündeki değerler sentetik donanım testi ve donanım puanı modeline dayalı **tahminlerdir**; gerçek oyun içi sonuçlar için **Gerçek oyun testi (PresentMon)** bölümünü kullanabilirsiniz.
- Zaten `Nihai Performans` gibi tam güç planı kullanan masaüstü sistemlerde en belirgin FPS artışı, oyun içi grafik ön ayarlarının (`Maksimum Performans`) uygulanmasıyla elde edilir.



English



# ⚡ Power Boost V1

**Power Boost V1** is a Windows 10 and Windows 11 utility featuring fully backed-up, one-click reversible **power plans, system & gaming optimizations, hardware/FPS benchmarking, and in-game graphics presets**.

---

## ✨ Features

### 1. Smart Power Plans & Hybrid CPU Support
- **3 Built-in Profiles:** `Maximum Performance` (*Maksimum Performans*), `Balanced` (*Dengeli*), and `Battery Saver` (*Pil Tasarrufu*).
- **12 Customizable AC / Battery Settings:** Min/max CPU limits, display/sleep/disk timeouts, and screen brightness per power source.
- **Advanced Hardware Controls:** Ultimate Performance template (on desktop systems without a battery), CPU boost mode and policy (`PERFBOOSTMODE` / `PERFBOOSTPOL`), Energy Performance Preference (`PERFEPP`), core parking (`CPMINCORES` + hybrid `Efficiency Class 1`), PCIe ASPM, USB selective suspend, Wi-Fi power mode, and cooling policy.
- **Safe Backup & Restore:** Your original Windows power scheme and registry values are backed up before the first change; **"Restore previous settings"** (*Önceki ayarlara dön*) cleanly reverts everything.

### 2. Gaming & FPS Optimization
- **Game Scheduling & GPU Priority:** Optimizes Windows MMCSS (`Tasks\Games`), `SystemResponsiveness`, `NetworkThrottlingIndex`, and `Win32PrioritySeparation`.
- **Disable Power Throttling (EcoQoS):** Sets `PowerThrottlingOff` and prefers performance cores (`P-Core`) on hybrid CPUs.
- **High-Performance GPU Assignment:** Assigns High-Performance GPU preference (`GpuPreference=2`) in Windows Graphics Settings for detected and running games.
- **Live Game Boost & Background Throttling:** Elevates running game processes (`AboveNormal` + EcoQoS Off) while throttling background browsers/launchers (`BelowNormal` + EcoQoS On) during gameplay, and watches for newly launched games while Power Boost V1 is open.
- **Standby RAM Cache Cleanup:** Purges unused *Standby* memory cache without closing or affecting active applications.
- **Windows Gaming & Desktop Tweaks:** Toggles Game Mode, disables Xbox Game DVR background recording, enables Windows 11 22H2+ windowed optimizations & VRR, disables UWP background apps, and optionally turns off animations, transparency, or sets a solid black wallpaper.

### 3. Hardware Benchmark, Estimated FPS & Live In-Game Capture
- **~7-Second Synthetic Benchmark (No Game Launch Required):**
  - **CPU:** Single-core and multi-core compute throughput.
  - **RAM:** 64 MB memory copy bandwidth (`GB/s`).
  - **GPU:** `Vortice.Direct3D11` 1080p off-screen ray-marched shader render time (`ms/frame`).
  - Generates estimated FPS and cross-profile comparisons across 10 popular games based on selected resolution and quality.
- **Real In-Game FPS Measurement (PresentMon):** Extracts embedded (SHA-256 verified) `PresentMon.exe` to record 30 seconds of real frame times from a running game and logs average FPS and `1% low` metrics.

### 4. In-Game Graphics Presets for 10 Games (3 Modes)
Includes tailored presets for 10 popular games (`Valorant`, `Counter-Strike 2`, `League of Legends`, `Fortnite`, `Apex Legends`, `Call of Duty: Warzone`, `Overwatch 2`, `GTA V`, `Cyberpunk 2077`, `Rocket League`):
- **Maximum Performance**, **Balanced**, and **Quality** comparison tables.
- Automatic local config detection for 9 supported games with **one-click backup & apply** and **restore from backup** (personal settings such as crosshairs, sensitivity, and resolution remain untouched).

### 5. 4 Built-in UI Themes
- `Christmas Edition` (*Yılbaşı Sürümü*) • `Cyber Neon` (*Siber Neon*) • `Crimson Turbo` (*Kızıl Turbo*) • `Emerald Pro` (*Zümrüt Pro*)

---

## 🛠️ Tech Stack
- **.NET 10 (`net10.0-windows`)** — WPF + Windows Forms (x64 self-contained single-file)
- **Vortice.Direct3D11 & Vortice.D3DCompiler (`3.9.0`)** — Hardware-accelerated Direct3D 11 synthetic graphics benchmark
- **PresentMon** — Optional live in-game frame-time (`msBetweenPresents`) capture
- **Windows Native API / Registry / `powercfg.exe`** — Elevation (UAC) is requested only when applying or restoring system changes

---

## 📦 Installation & Usage
1. Download the **Power Boost V1** `.exe` from the Releases page (portable single-file executable, no installation required).
2. Launch the app and choose your preferred **Theme** and **Performance Profile** options.
3. Click a profile card and approve the Windows UAC prompt.
4. Optionally run **"FPS test"** (*FPS testi*) to benchmark your hardware or apply a graphics preset directly to a game's config file.
5. Click **"Restore previous settings"** (*Önceki ayarlara dön*) at the bottom right anytime to revert all system changes.

---

## ⚠️ Disclaimer
- Values shown under *"FPS test without opening a game"* are heuristic **estimates** based on synthetic hardware workloads and hardware scoring; use the **Real game test (PresentMon)** section for actual in-game measurements.
- On desktop systems already running a full-power plan such as *Ultimate Performance*, the largest real-world FPS gains come from applying the **Maximum Performance** in-game graphics presets.


Virus test
https://www.virustotal.com/gui/file/be92fe6e7712c0476690400b0da7e527e53e6bd65374b9b63925277817dd246b?nocache=1

https://www.filescan.io/uploads/6b2adb22d0d411e976eaba4d

https://virusscan.jotti.org/en-US/filescanjob/qduke1w45u





Dowland Link 

https://github.com/MrKyze/Power-Boost-PB/releases/tag/v1.0
