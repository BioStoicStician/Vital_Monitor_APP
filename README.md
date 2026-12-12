# Vital_Monitor_APP

> **Status: Archived / Not Maintained (2020)**
> This is a legacy Android (**Kotlin**) application built in **2020** for regular monitoring of health vitals and is preserved here strictly for archival and reference purposes. It is no longer actively maintained.

## Overview

An Android application built in Kotlin for monitoring and tracking health vitals, featuring:
- **Respiration Rate Measurement** (`Frag_rr.kt`, `Frag_rr_linear.kt`, `Frag_rr_main.kt`)
- **SpO₂ & Temperature Tracking** (`Frag_sp.kt`, `Frag_temp.kt`)
- **Vitals Visualization & Recording** (`Frag_graph.kt`, `Frag_record.kt` powered by `MPAndroidChart`)
- **Risk Assessment & Multi-Fragment Navigation** (`Frag_risk_1.kt`, `Frag_risk_2.kt`, `MainActivity.kt`, custom RecyclerView adapters)

## Android & Build Environment (Original 2020 Configuration)

| Component | Version |
|---|---|
| **Target / Compile SDK** | **Android 10** (`API Level 29`) |
| **Minimum SDK** | **Android 4.1 Jelly Bean** (`API Level 16`) |
| **Build Tools** | `29.0.2` |
| **Language** | Kotlin `1.3.61` (with Data Binding enabled) |
| **Android Gradle Plugin (AGP)** | `3.6.1` |
| **Gradle Wrapper** | `5.6.4` |
| **Key Libraries** | AndroidX (`appcompat:1.1.0`, `core-ktx:1.2.0`, `recyclerview:1.1.0`, `cardview:1.0.0`, `constraintlayout:1.1.3`), `MPAndroidChart:v3.1.0` |

## Legacy Build Note

Because this project dates back to 2020, `build.gradle` references the now-deprecated `jcenter()` repository, `kotlin-android-extensions`, and older Gradle/AGP versions. Building in a modern Android Studio installation requires migrating `jcenter()` to `mavenCentral()`, replacing Kotlin synthetics with View/Data Binding, and updating Gradle/AGP/SDK versions.

## Author

**Sakib Abrar Hossain** — [biostoicstician.github.io](https://biostoicstician.github.io/)
