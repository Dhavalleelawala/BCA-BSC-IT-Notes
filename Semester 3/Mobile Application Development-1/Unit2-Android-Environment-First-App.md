# Unit 2: Setting up Android Environment & Creating First App

**Course:** Mobile Application Development – 1 (006302301)  
**Hours:** 6 | **Weightage:** 20%  
**COs covered:** CO4, CO5  

---

## Learning Outcomes

- Install JDK and Android Studio  
- Use SDK Manager and create AVD (emulator)  
- Create first Android app with Activity and Layout  
- Understand project structure basics  

---

# 2.1 Android Emulator

> An **Android Emulator** is a virtual device on PC that simulates an Android phone/tablet so you can run and test apps without a physical device.

### Advantages

1. No need of real phone initially  
2. Multiple device configurations (screen sizes, API levels)  
3. Easy debugging with Android Studio  
4. Safe testing environment  

### Disadvantages

1. Can be slow on low-RAM PCs  
2. Some hardware features limited (real camera/sensors differ)  
3. Needs virtualization enabled (BIOS / Hyper-V / HAXM as applicable)

---

## 2.1.1 Setting up JDK and Android Studio

### Step A: Install JDK

1. Download JDK from Oracle / OpenJDK (version recommended by current Android Studio docs)  
2. Install and set `JAVA_HOME` if required  
3. Verify:

```text
java -version
```

### Step B: Install Android Studio

1. Download from official site: https://developer.android.com/studio  
2. Run installer → Standard installation  
3. Let it download Android SDK components  
4. Finish setup wizard  

### First launch checklist

- Android SDK installed  
- Platform tools installed  
- Emulator packages installed  
- Accept licenses  

---

## 2.1.2 Android SDK Manager

> **SDK Manager** is used to download/update Android platforms, build tools, emulator images, and extras.

Open: **Tools → SDK Manager** in Android Studio

### Important parts

| Tab / Area | Contains |
|---|---|
| SDK Platforms | Android versions (API levels) |
| SDK Tools | Build-tools, Emulator, Platform-tools (adb) |
| SDK Update Sites | Download sources |

### Must-have for beginners

1. At least one recent Android API platform  
2. Android SDK Build-Tools  
3. Android Emulator  
4. Android SDK Platform-Tools  

`adb` (Android Debug Bridge) is used to communicate with device/emulator.

---

# 2.2 Creating Android Virtual Device (AVD)

> **AVD** = configuration of a virtual Android phone (hardware profile + system image + settings).

### Steps

1. Tools → **Device Manager** (or AVD Manager)  
2. Create Device  
3. Select hardware profile (e.g., Pixel 6)  
4. Select system image (download if needed)  
5. Configure AVD name, orientation, RAM (if shown)  
6. Finish → Click Play to start emulator  

### Tips

- Prefer x86_64 / Google APIs images for speed  
- Enable virtualization in BIOS for better performance  
- Close heavy apps while emulator runs  

---

# 2.3 Creating First App

## New Project (overview)

1. File → New → New Project  
2. Choose **Empty Activity**  
3. Configure:

| Field | Example |
|---|---|
| Name | HelloWorldApp |
| Package name | com.example.helloworldapp |
| Language | Java (or Kotlin as taught) |
| Minimum SDK | API 24+ (as instructed) |
| Build config | Groovy/Kotlin DSL as default |

4. Finish → wait for Gradle sync  
5. Run ▶️ on emulator/device  

---

## 2.3.1 Activity

> An **Activity** is a single screen with a user interface in an Android app.

Examples:

- Login screen Activity  
- Home screen Activity  
- Settings Activity  

### Key points

1. Every UI screen is typically one Activity (or Fragment inside Activity)  
2. Declared in `AndroidManifest.xml`  
3. Has lifecycle: `onCreate`, `onStart`, `onResume`, ...  
4. Main/Launcher Activity starts when app opens  

### Simple Java idea

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
}
```

`setContentView(...)` connects Activity with its XML layout.

---

## 2.3.2 Layout

> A **Layout** defines the structure/arrangement of UI controls (buttons, text fields) on screen.

Layouts are usually XML files in:

```text
app/src/main/res/layout/activity_main.xml
```

### Common layout types

| Layout | Use |
|---|---|
| LinearLayout | Items in row or column |
| RelativeLayout | Position relative to parent/siblings |
| ConstraintLayout | Flexible modern positioning (default often) |
| FrameLayout | Stack children |
| TableLayout | Table-like arrangement |

### Simple LinearLayout example

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvHello"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World" />

    <Button
        android:id="@+id/btnClick"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me" />
</LinearLayout>
```

### Width/Height values

- `match_parent` — take parent size  
- `wrap_content` — take content size  
- exact dp values — fixed size  

---

# Android Project Structure (Must Know)

```text
AppName/
 └─ app/
     └─ src/main/
         ├─ java/.../MainActivity.java
         ├─ res/
         │   ├─ layout/activity_main.xml
         │   ├─ values/strings.xml, colors.xml, themes.xml
         │   ├─ drawable/
         │   └─ mipmap/ (icons)
         └─ AndroidManifest.xml
```

| File / Folder | Purpose |
|---|---|
| `MainActivity` | Screen logic |
| `activity_main.xml` | UI design |
| `strings.xml` | Text resources |
| `AndroidManifest.xml` | App configuration / components |
| `Gradle` files | Build & dependencies |

---

# First App Checklist (Lab)

1. JDK installed  
2. Android Studio installed  
3. SDK platform + emulator installed  
4. AVD created and starts successfully  
5. Empty Activity project created  
6. Message shown on screen  
7. App runs on emulator  

---

# Exam Practice Questions — Unit 2

## Short (2–5 marks)

1. What is Android Emulator? List advantages.  
2. Why is JDK required for Android development?  
3. What is Android SDK Manager?  
4. What is AVD? Write steps to create it.  
5. Define Activity in Android.  
6. What is a Layout? Name four layout types.  
7. Differentiate `match_parent` and `wrap_content`.  
8. Write use of `setContentView()`.  

## Long (8–12 marks)

1. Explain complete setup of Android development environment (JDK, Android Studio, SDK Manager, AVD).  
2. Explain Activity and Layout with example of first Android application.  
3. Explain Android project structure and role of important files/folders.  

## Practical Tasks

1. Install tools and create Hello World app.  
2. Create AVD and run app.  
3. Change TextView message and re-run.  
4. Add a Button in layout XML.  

---

# Quick Revision Box

- Emulator = virtual Android device  
- SDK Manager = download platforms/tools  
- AVD = emulator configuration  
- Activity = one screen  
- Layout XML = UI design  
- `setContentView(R.layout.activity_main)` links both  

---

**End of Unit 2**
