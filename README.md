# Screen Estate TV Launcher

> **Reclaim your TV's screen real estate.**  
> A minimalist, ad-free Android TV / Google TV launcher built around atmosphere—not algorithmic clutter.

[![Latest Release](https://img.shields.io/github/v/release/baliboyish/Screen-Estate-TV-Launcher-Releases?label=Download%20APK&style=for-the-badge&color=f59e0b)](https://github.com/baliboyish/Screen-Estate-TV-Launcher-Releases/releases)
![Downloader Code](https://img.shields.io/badge/Downloader%20Code-5296203-10b981?style=for-the-badge)
[![Support Screen Estate on Ko-fi](https://img.shields.io/badge/Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/baliboyish)

> **Quick Install on Android TV / Google TV:** Open the **Downloader** app (by AFTVnews) and enter code **`5296203`** (`aftv.news/5296203`) to download the latest APK directly.

---

## The Screen Estate Philosophy

Modern TV home screens bury your living room's biggest display under sponsored banners, endless recommendation rows, and permanent app-grid clutter.

**Screen Estate** flips that around:
- **Wallpaper first, UI second.** Your TV Home screen stays clean and calm—full-bleed live looping video or crisp photography, with zero ads and zero recommendation rows.
- **No permanent app-drawer pollution.** Your apps stay tucked away in an on-demand **Apps Drawer** that glides in smoothly only when you press the Apps button, and disappears the moment you're back on Home.
- **Glanceable essentials, only when you want them.** Clock, manual-city weather (zero GPS), live Sports Schedule, and Now Playing media controls—all optional, repositionable, and fade-friendly in Idle mode.

---

## Visual Tour (Captured on Sony BRAVIA 4K Google TV)

### 1. Clean Home Screen
Full-bleed live video wallpaper (*Night Beach*) paired with clock, date, weather & memory widgets and a minimal shortcut deck—leaving most of your TV untouched.
![Home Screen](screenshots/01-home-screen.png)

### 2. On-Demand Apps Drawer
Your apps live in a dedicated, GPU-accelerated drawer with rounded icons, a shape-hugging focus glow, buttery 130 ms focus transitions, and **manual D-pad reordering** that never auto-rearranges your tiles.
![Apps Drawer](screenshots/02-apps-drawer.png)

### 3. Bundled Offline Wallpapers (3 Photos + 7 Live Videos)
Ready out of the box with **3 high-res photos** (*Tokyo Bay*, *Top Hill*, *Tokyo Bay City*) and **7 seamless looping live videos** (*Tokyo Bay BBQ*, *Night Beach*, *Milky Way Camp*, *Beach Cabana*, *Cliff Beach*, *Gladioator*, *Purple Glow*)—plus a local picker for your own photos and videos, and a **Video Playback Mode** selector (Always / Idle Only / Eco Poster) for live videos.
![Wallpaper Gallery](screenshots/03-wallpaper-gallery.png)

### 4. Now Playing Music Panel & Smart Audio Yielding
Control Spotify, YouTube Music, SmartTube, and other media apps right from Home. When external music starts playing, your live video wallpaper **automatically mutes its audio** (without pausing the video) and restores it once playback stops.
![Now Playing Panel](screenshots/04-now-playing.png)

### 5. Glanceable Sports Schedule
Check **Today** and **This Week** fixtures across Football, NFL, Tennis, and Motorsport in a clean translucent overlay—no need to open a browser or phone.
![Sports Schedule Panel](screenshots/05-sports-schedule.png)

### 6. Flexible Widget & Appearance Customization
Choose from **10 widget layouts**, custom positioning, 5 bundled typefaces, accent/text color presets, surface opacity, customizable **Remote Capture** buttons (record & screenshot), and built-in **GitHub Releases Update Checker**.
![Launcher Settings](screenshots/06-widgets-settings.png)

### 7. Latest Digital — Movies & Seasons
Track new movie and season releases day by day in a clean overlay, with Movies / Series / On My TV filters—never miss premiere day.
![Latest Digital](screenshots/07-latest-digital.png)

---

## Download & Install

### What's new in v1.0.6
- **Updates now stay on internal storage:** in-app updates explicitly install to the TV's internal storage (unless you have explicitly chosen prefer-external storage in system settings), so adoptable USB can never silently take over the launcher and strand it at cold boot
- **More reliable in-app updates** (from v1.0.5): installs now go through Android's official PackageInstaller session API — the system confirmation opens directly with no “Open with” chooser, even on TVs where the installer screen cannot be launched directly by apps (some Sony/Google TV models)
- **Smoother updates** (from v1.0.4): the in-app updater now opens the system installer directly — no more “Open with” chooser when a file manager also handles APK files (especially helpful on generic/OEM TVs)
- **Quick Setup fixes for generic TVs:** Notification Access and Accessibility shortcuts now fall back gracefully on TVs whose Settings don't expose the standard screens (e.g. TCL/Realtek Android TV sets)
- **Recording fix** (from v1.0.3): screen recordings report their true duration in players
- **Longer video loops** (from v1.0.3): 30s loop segment (Segment Start adjustable), clearer repeat icon (“1” / “∞” / grey Off)
- **New bundled wallpapers** (from v1.0.3): Cliff Beach, Gladioator, and Purple Glow (Japan Rain Koi retired)
- **Video Playback Mode** (from v1.0.1): Always / Idle Only / Eco Poster, with automatic migration from the old Eco Poster setting
- Internal cleanup and performance polish

1. **Fastest way (On-TV Downloader App):**
   - Open **Downloader** (by AFTVnews) on your Android TV / Google TV and enter code: **`5296203`** (always points to the latest signed release).
2. **Or download manually:**
   - Grab `ScreenEstate-TV-Launcher-v1.0.6.apk` from [**Releases**](https://github.com/baliboyish/Screen-Estate-TV-Launcher-Releases/releases) and install via File Manager / Send Files to TV, or via ADB:
     ```bash
     adb install -r -f ScreenEstate-TV-Launcher-v1.0.6.apk
     ```
     *(Passing `-f` keeps the launcher on internal storage on TVs with USB adoptable storage so cold boots stay reliable.)*
3. On first launch, follow the optional **1-screen Quick Setup** to set Screen Estate as your Default Home, enable Notification Access (for Now Playing), or enable Accessibility (for customizable Remote Capture).
4. **Future updates:** Open **Launcher Settings → Advanced → App Updates (GitHub)** to check, download, and install new releases directly from your TV while keeping all your settings, wallpapers, and app order intact.

Verify APK integrity anytime against the attached `SHA256SUMS.txt`.

---

## Privacy & Permissions
- **Zero ads, zero analytics, zero telemetry.**
- **Zero GPS:** Weather uses manual city search only (Open-Meteo public API) and automatically retries when your TV reconnects to Wi-Fi after a cold boot.
- **100% opt-in system permissions:** Default Home, Notification Access (Now Playing), and Accessibility (Remote Capture) are completely optional and controlled by Android TV's standard system settings.
