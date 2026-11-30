# Inat Box Android Client

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:11998E&height=220&section=header&text=Inat%20Box%20Android%20Client&fontSize=55&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Stream%20Live%20Tv%20Movies%20And%20Series%20On%20Your%20Phone&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.2-11998E?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-97.4K-00C9FF?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-android%20%7C%20tv%20box-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## 📺 The Ultimate Entertainment Hub

Cable TV is dying, but the demand for live sports, news, and blockbuster movies is higher than ever. Inat Box has become a massive phenomenon, offering a huge library of Turkish, Arabic, and international content for free. But the official app is often filled with ads, bloatware, and requires constant updates.

**Inat Box Android Client** is a clean, open-source alternative client for the Inat Box service. This repository provides a lightweight, ad-free Android application that connects directly to the Inat Box API. It gives you the full library of live channels, movies, and series, but in a beautiful, modern interface.

This client is designed for speed. It loads in under two seconds, even on older Android devices. It features a built-in video player with support for subtitles, a real-time EPG (Electronic Program Guide), and a favorites system to pin your most-watched channels. It is the perfect app for your phone, tablet, or Android TV box.

---

## 🏗️ The Three Layers Of The App

We have structured the client to be lightweight, fast, and reliable.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The UI** | A sleek, intuitive interface for browsing content | Kotlin, Jetpack Compose |
| **The Engine** | Fetches the channel list and stream URLs | Retrofit, OkHttp |
| **The Player** | Renders the video stream with subtitles | ExoPlayer, FFmpeg |

<img width="1280" height="720" alt="f3582de9ed9fe6d123733bfb7ce92590_screen" src="https://github.com/user-attachments/assets/cdb02f5d-ce76-4edd-8309-300a3b7b0a56" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Live TV** | Stream hundreds of live channels from around the world |
| **Movies & Series** | Access the full VOD library with subtitles |
| **EPG Support** | See what's playing now and next on every channel |
| **Favorites** | Pin your most-watched channels for quick access |
| **Ad-Free** | No pop-ups, no banners, no interruptions |
| **Android TV Ready** | Optimized for TV boxes with remote control support |

---

<div align="center">

### 🔗 Ready to start streaming?

[![Get Client](https://img.shields.io/badge/📺_GET_CLIENT-00C9FF?style=for-the-badge&logoColor=white)](https://share.google/TMQSvg2W5tVkEfMYj)

</div>

---

## ⚙️ Quick Setup

You can download the pre-built APK or build it from source.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/inat-box-android-client.git

# Step 2: Open the project in Android Studio
# Step 3: Build the APK
./gradlew assembleRelease

# Step 4: Install the APK on your device
adb install app/build/outputs/apk/release/app-release.apk
```

Once installed, open the app. It will automatically fetch the latest channel list. You can browse the categories, click on a channel, and the built-in player will start streaming instantly.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-11998E?style=for-the-badge&logoColor=white)](https://share.google/TMQSvg2W5tVkEfMYj)

</div>

---

## 🧠 Under The Hood: The API Integration

Inat Box uses a standard REST API to serve its content. When the app launches, it sends a GET request to the Inat Box servers. The server responds with a JSON payload containing the list of channels, their logos, and their stream URLs.

Our client parses this JSON and caches it locally. This means the app loads instantly on subsequent launches. When you click a channel, the app passes the stream URL to ExoPlayer. ExoPlayer supports HLS (HTTP Live Streaming), which is the protocol used by most IPTV services. It automatically adapts the video quality based on your internet speed.

---

## 🛠️ Tech Stack

<div align="center">

![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![ExoPlayer](https://img.shields.io/badge/ExoPlayer-FF0000?style=flat-square&logo=googleplay&logoColor=white)
![Jetpack](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=flat-square&logo=square&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We are a community of cord-cutters and Android developers. If you have found a bug in the API integration, improved the player, or want to add support for a new feature, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your setups, ask for help with the build process, and discuss the latest trends in streaming.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@inat-box.dev.

---

<div align="center">

### ⭐ If this client improves your streaming, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/inat-box-android-client)

---

### 🚀 Start streaming today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-3DDC84?style=for-the-badge&logoColor=white)](https://share.google/TMQSvg2W5tVkEfMYj)

<sub>Crafted with precision and ❤️ by the Inat Box Android Client community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:11998E,100:00C9FF&height=120&section=footer)

</div>