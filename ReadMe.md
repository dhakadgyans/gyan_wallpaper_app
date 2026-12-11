# AetherGlass Studio & Live Shaders

AetherGlass is a state-of-the-art Android personalization suite built with Jetpack Compose, offering 4K AI-curated wallpapers, kinetic live shaders, haptic edge-collision feedback, frosted depth blur effects, and automated rotation scheduling.

---

## 🌟 Core Features

### 1. 🖼️ Curated 4K & OLED Wallpapers
- **6 Diverse Categories**: Nature & Landscapes, Abstract & Fluid, AMOLED & Dark, Architecture & Urban, Minimal & Pastel, and Cosmic & Sci-Fi.
- **540+ Free Wallpapers**: High-resolution 4K and OLED optimized imagery with precise color palettes and instant download & apply capabilities.

### 2. ⚡ Kinetic Live Shaders & Edge Haptics
- **4 Interactive Shader Engines**:
  - *Kinetic Orbs* (Real-time edge bounce physics)
  - *Aurora Mesh* (Fluid gradient waves)
  - *Bioluminescence* (Floating luminous particles)
  - *Prism Glass* (Geometric glass refractions)
- **Haptic & Audio Feedback**: Configurable haptic collision feedback (Subtle, Crisp, Pulse) and audio ticks when orbs bounce off device screen borders.

### 3. 🕒 Auto-Rotate Scheduler
- Automated wallpaper rotation at custom intervals (from 1 hour up to 168 hours).
- Flexible source pooling: rotate exclusively from your **Favorites** collection or across specific **Categories**.

### 4. 🎛️ Frosted Depth Blur & Settings
- Real-time Gaussian blur adjustments (`0dp - 20dp`) on live previews.
- Dedicated **Settings Modal Sheet** accessed via the top-right toolbar for easy access to rotation schedulers and preferences.
- Quick audio SFX mute/unmute and favorites management.

### 5. ✨ Splash Screen & Haptics
- Immersive startup screen featuring the AetherGlass brand logo, mountain theme icon (`Icons.Rounded.Landscape`), startup haptics, "Welcome!" footer greeting, and an interactive "Get Started" pill button.

---

## 📱 Tech Stack & Architecture
- **UI Toolkit**: Jetpack Compose & Material 3
- **Language**: Kotlin
- **Image Loading**: Coil
- **Concurrency**: Kotlin Coroutines & Flow
- **System Integration**: Native `WallpaperManager` API supporting Home and Lock screen flags (`FLAG_SYSTEM | FLAG_LOCK`), VibratorManager, and ToneGenerator.

---

## 🚀 Getting Started & Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/AetherGlass.git
   ```
2. Open the project in **Android Studio** (Koala / Ladybug or newer).
3. Connect your Android device (enable USB Debugging) or start an emulator (API 24+).
4. Build and run the app or build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
   The generated APK will be located at:
   `app/build/outputs/apk/debug/app-debug.apk`

---

## 📄 License
AetherGlass is open-source software released under the [MIT License](LICENSE).
