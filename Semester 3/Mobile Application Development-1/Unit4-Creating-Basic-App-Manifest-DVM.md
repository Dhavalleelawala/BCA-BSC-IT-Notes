# Unit 4: Creating Basic App, Components, DVM & Manifest

**Course:** Mobile Application Development – 1 (006302301)  
**Hours:** 6 | **Weightage:** 20%  
**COs covered:** CO2, CO4, CO5  

---

## Learning Outcomes

- Create and run a basic Android Studio project  
- Identify major Android components  
- Explain Dalvik Virtual Machine (DVM)  
- Read and understand `AndroidManifest.xml`  

---

# 4.1 Basic App using Android Studio

Goal: build a simple app that displays a message and runs on emulator/device.

### High-level flow

```text
Create Project → Design Layout (XML) → Write Activity code →
Sync Gradle → Run on AVD/Device → Test
```

---

# 4.2 Create New Android Project

### Steps

1. Open Android Studio  
2. **New Project** → **Empty Activity**  
3. Enter:

| Field | Example |
|---|---|
| Name | BasicMessageApp |
| Package | com.college.basicmessageapp |
| Language | Java |
| Minimum SDK | as instructed in lab |

4. Click Finish  
5. Wait for Gradle sync success  

### If sync fails (common lab issues)

- Check internet for dependency download  
- Invalidate caches / restart  
- Verify correct JDK  
- Update SDK tools  

---

# 4.3 Write Message and Run

## Method 1: Change text in Layout XML

`res/layout/activity_main.xml`

```xml
<TextView
    android:id="@+id/tvMessage"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Welcome to Android!"
    android:textSize="22sp" />
```

## Method 2: Set text from Java

```java
TextView tv = findViewById(R.id.tvMessage);
tv.setText("Welcome to Android!");
```

## Run

1. Start AVD or connect phone with USB debugging  
2. Click Run ▶️  
3. Select device → OK  
4. App installs and opens  

### Using string resource (best practice)

`res/values/strings.xml`

```xml
<string name="welcome">Welcome to Android!</string>
```

In layout:

```xml
android:text="@string/welcome"
```

---

# 4.4 Understanding Different Components

Android apps are built from core **application components**.

## 1) Activity

Single screen with UI. Entry point of most beginner apps.

## 2) Service

Runs background tasks without UI (music play, download).

## 3) Broadcast Receiver

Listens for system/app events (battery low, boot completed, custom broadcasts).

## 4) Content Provider

Shares data between apps (contacts-like sharing model).

### Extra building blocks (also asked)

| Component / Concept | Role |
|---|---|
| Intent | Message to start Activity/Service or send broadcast |
| Fragment | Reusable UI portion inside Activity |
| View / ViewGroup | UI widgets and layouts |
| Manifest | Declares all components & permissions |

### Intent (intro)

```java
Intent i = new Intent(MainActivity.this, SecondActivity.class);
startActivity(i);
```

Used for multi-screen apps (Practical 4).

---

# 4.5 Dalvik Virtual Machine (DVM)

> **DVM** is the process virtual machine historically used by Android to run applications.

## Key points for exams

1. Designed for mobile devices with limited memory/CPU  
2. Executes **DEX** files (`.dex` — Dalvik Executable)  
3. Java source → `.class` → converted to `.dex` (via build tools)  
4. Each Android app typically runs in its own Linux process with its own VM instance  
5. Provides isolation and security between apps  
6. On modern Android, **ART** (Android Runtime) is used, but DVM concept remains in syllabus  

### DVM vs JVM (comparison table)

| Point | JVM | DVM |
|---|---|---|
| Platform | General Java | Android (classic) |
| Bytecode format | `.class` / JAR | `.dex` |
| Design goal | Desktops/servers | Low-resource mobiles |
| Register/Stack | Stack-based | Register-based (DEX) |

### App execution idea

```text
Java/Kotlin code
   ↓ compile
Bytecode / intermediate
   ↓ convert (dx/d8)
.dex file inside APK
   ↓ run
DVM / ART on device
```

---

# 4.6 Understanding AndroidManifest.xml

> **AndroidManifest.xml** is the app’s configuration file. Every Android app must have it.

Location:

```text
app/src/main/AndroidManifest.xml
```

## Why Manifest is important

1. Declares app package / components  
2. Specifies launcher Activity  
3. Declares permissions (Internet, Camera, etc.)  
4. Declares hardware/software features  
5. Sets app icon, label, theme  
6. Defines intent filters  

## Sample Manifest (simplified)

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.BasicMessageApp">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".SecondActivity" />

    </application>
</manifest>
```

## Important tags

| Tag | Meaning |
|---|---|
| `<manifest>` | Root of manifest |
| `<application>` | App-level settings |
| `<activity>` | Declares an Activity |
| `<service>` | Declares a Service |
| `<receiver>` | Declares BroadcastReceiver |
| `<provider>` | Declares ContentProvider |
| `<uses-permission>` | Requests permission |
| `<intent-filter>` | Says how component can be started |

### Launcher Activity

The Activity with:

```xml
<action android:name="android.intent.action.MAIN" />
<category android:name="android.intent.category.LAUNCHER" />
```

appears as app icon and opens first.

> If Activity is not declared in Manifest, app will crash when starting it.

---

# Activity Lifecycle (for Practical 5)

Important callback methods:

```text
onCreate() → onStart() → onResume()  ⟶  (running)
                 ↑             |
                 |          onPause()
                 |             ↓
              onRestart()   onStop()
                               ↓
                           onDestroy()
```

| Method | When |
|---|---|
| `onCreate` | Activity created |
| `onStart` | Becoming visible |
| `onResume` | Interactive / foreground |
| `onPause` | Partially obscured |
| `onStop` | Hidden |
| `onRestart` | Coming back from stopped |
| `onDestroy` | Activity finishing |

Use `Log` or Toast in each method to demonstrate lifecycle in lab.

---

# Exam Practice Questions — Unit 4

## Short (2–5 marks)

1. Write steps to create a new Android project.  
2. How do you display a message on screen in Android?  
3. List four Android application components.  
4. What is an Intent?  
5. Explain Dalvik Virtual Machine.  
6. Differentiate JVM and DVM.  
7. What is AndroidManifest.xml? Why is it required?  
8. What is a launcher Activity?  
9. Write any four tags used in Manifest.  
10. List Activity lifecycle methods.  

## Long (8–12 marks)

1. Explain creation and running of a basic Android application in Android Studio.  
2. Explain Android application components with examples.  
3. Explain DVM in detail and how Android apps execute.  
4. Explain AndroidManifest.xml structure, important tags, and launcher configuration with example.  

## Practical Tasks

1. Hello World / custom message app  
2. Multi-screen app with button + Intent  
3. Lifecycle logger app  
4. Read Manifest and identify launcher Activity  

---

# Quick Revision Box

- New Project → Empty Activity → Run  
- Components: Activity, Service, BroadcastReceiver, ContentProvider  
- Intent connects components/screens  
- DVM runs DEX on classic Android runtime model  
- Manifest declares everything important about the app  

---

**End of Unit 4**
