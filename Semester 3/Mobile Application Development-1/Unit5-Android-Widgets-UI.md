# Unit 5: Android Widgets (UI)

**Course:** Mobile Application Development – 1 (006302301)  
**Hours:** 6 | **Weightage:** 20%  
**COs covered:** CO5  

---

## Learning Outcomes

- Hide title/action bar and handle screen orientation  
- Use Form Widget palette: TextFields, Buttons  
- Handle button click events  
- Display messages using Toast  
- Use ToggleButton and CheckBox with event methods  

---

# 5.1 Hiding Title Bar / Action Bar

Older apps used Title Bar; modern apps use **ActionBar / AppBar / Toolbar** via themes.

### Method 1: In Activity (Java) — request no title (older style)

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    requestWindowFeature(Window.FEATURE_NO_TITLE); // before setContentView
    setContentView(R.layout.activity_main);
}
```

### Method 2: Hide ActionBar in code

```java
if (getSupportActionBar() != null) {
    getSupportActionBar().hide();
}
```

### Method 3: Theme in `themes.xml` / Manifest (preferred)

Use a NoActionBar theme:

```xml
Theme.MaterialComponents.DayNight.NoActionBar
```

or in Manifest application/activity:

```xml
android:theme="@style/Theme.AppCompat.Light.NoActionBar"
```

**Exam tip:** Mention at least one code method and one theme method.

---

# 5.2 Screen Orientation (Portrait, Landscape)

## Portrait

Device held vertically (height > width). Default for many phones.

## Landscape

Device held horizontally (width > height).

### Lock orientation in Manifest

```xml
<activity
    android:name=".MainActivity"
    android:screenOrientation="portrait" />
```

Values: `portrait`, `landscape`, `unspecified`, `sensor`, etc.

### Detect orientation in code (concept)

```java
int orientation = getResources().getConfiguration().orientation;
if (orientation == Configuration.ORIENTATION_LANDSCAPE) {
    // landscape layout behavior
}
```

### Different layouts per orientation (advanced lab idea)

```text
res/layout/activity_main.xml
res/layout-land/activity_main.xml
```

Android auto-selects based on orientation.

---

# 5.3 Form Widget Palette

In Android Studio Design view, **Palette** contains ready UI widgets.

Common form widgets:

- TextView  
- EditText (text field)  
- Button  
- CheckBox  
- RadioButton / RadioGroup  
- ToggleButton  
- Switch  
- ImageView  
- ProgressBar  

Drag-drop to layout or write XML.

---

## 5.3.1 Placing TextFields and Button

### XML example

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:padding="16dp"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <EditText
        android:id="@+id/etName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Name" />

    <EditText
        android:id="@+id/etEmail"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:inputType="textEmailAddress"
        android:hint="Enter Email" />

    <Button
        android:id="@+id/btnSubmit"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Submit" />
</LinearLayout>
```

### Important EditText attributes

| Attribute | Use |
|---|---|
| `android:hint` | Placeholder text |
| `android:inputType` | keyboard type (number, phone, email) |
| `android:maxLines` | limit lines |
| `android:id` | findViewById reference |

---

## 5.3.2 Button onClick Event

### Method A: In Java with `setOnClickListener`

```java
Button btnSubmit = findViewById(R.id.btnSubmit);
EditText etName = findViewById(R.id.etName);

btnSubmit.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        String name = etName.getText().toString().trim();
        Toast.makeText(MainActivity.this, "Hello " + name, Toast.LENGTH_SHORT).show();
    }
});
```

### Method B: XML `android:onClick`

```xml
<Button
    android:id="@+id/btnSubmit"
    android:text="Submit"
    android:onClick="onSubmitClick"
    ... />
```

```java
public void onSubmitClick(View view) {
    // handle click
}
```

---

## 5.3.3 Displaying Notification (Intro)

> **Notification** is a message shown outside app UI (status bar / notification shade) to inform the user.

Used for:

- New message alerts  
- Download completed  
- Reminder alarms  

Basic modern apps use `NotificationCompat.Builder` + `NotificationManager` and a notification channel (Android 8+).

### Beginner conceptual steps

1. Create notification channel (API 26+)  
2. Build notification with title, text, icon  
3. Notify using NotificationManager  

(Detailed code can be taught in lab Practical 7.)

> Difference for exams:  
> **Toast** = temporary popup inside app  
> **Notification** = system-level alert outside current screen focus  

---

## 5.3.4 Toast Class

> **Toast** displays a short message temporarily on screen and then disappears automatically.

It does not block user interaction.

### 5.3.5 Displaying message on Toast

```java
Toast.makeText(context, "Message", Toast.LENGTH_SHORT).show();
```

Example:

```java
Toast.makeText(MainActivity.this, "Data Saved", Toast.LENGTH_SHORT).show();
Toast.makeText(getApplicationContext(), "Invalid input", Toast.LENGTH_LONG).show();
```

| Constant | Duration |
|---|---|
| `Toast.LENGTH_SHORT` | ~2 seconds |
| `Toast.LENGTH_LONG` | ~3.5 seconds |

### Custom Toast (optional)

Can set custom view, but basic Toast is enough for Sem-3.

---

# 5.4 Toggle Button

> **ToggleButton** is a button with two states: ON and OFF (checked / unchecked).

## 5.4.1 ToggleButton Attributes

| Attribute | Meaning |
|---|---|
| `android:textOn` | Text when ON |
| `android:textOff` | Text when OFF |
| `android:checked` | Initial state true/false |

```xml
<ToggleButton
    android:id="@+id/tgBluetooth"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:textOn="Bluetooth ON"
    android:textOff="Bluetooth OFF"
    android:checked="false" />
```

## 5.4.2 Event Methods

| Method | Use |
|---|---|
| `getTextOn()` | Returns ON text |
| `getTextOff()` | Returns OFF text |
| `setChecked(boolean)` | Set state programmatically |
| `isChecked()` | Returns current state |
| `setTextOn()` / `setTextOff()` | Change labels in code |

### Example click handling

```java
ToggleButton tg = findViewById(R.id.tgBluetooth);
tg.setOnClickListener(v -> {
    if (tg.isChecked()) {
        Toast.makeText(this, tg.getTextOn(), Toast.LENGTH_SHORT).show();
    } else {
        Toast.makeText(this, tg.getTextOff(), Toast.LENGTH_SHORT).show();
    }
});
```

Or use `OnCheckedChangeListener`:

```java
tg.setOnCheckedChangeListener((buttonView, isChecked) -> {
    Toast.makeText(this, isChecked ? "ON" : "OFF", Toast.LENGTH_SHORT).show();
});
```

---

# CheckBox

> **CheckBox** allows selecting one option independently (multiple can be selected in a form).

```xml
<CheckBox
    android:id="@+id/cbTerms"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="I accept Terms" />
```

## 5.4.3 Event Methods

| Method | Use |
|---|---|
| `isChecked()` | true if selected |
| `setChecked(boolean)` | select/unselect by code |
| `setText()` | change label |
| `setOnCheckedChangeListener(...)` | listen state change |

### Example

```java
CheckBox cbTerms = findViewById(R.id.cbTerms);
Button btnGo = findViewById(R.id.btnGo);

btnGo.setOnClickListener(v -> {
    if (cbTerms.isChecked()) {
        Toast.makeText(this, "Accepted", Toast.LENGTH_SHORT).show();
    } else {
        Toast.makeText(this, "Please accept terms", Toast.LENGTH_SHORT).show();
    }
});
```

### CheckBox vs ToggleButton vs RadioButton

| Widget | Typical use |
|---|---|
| CheckBox | Agree terms / multi select interests |
| ToggleButton | Feature ON/OFF (Wi-Fi style) |
| RadioButton | Choose only one from group |

---

# Mini UI Form Example (Combine widgets)

Fields: Name (EditText), Newsletter (CheckBox), Alerts (ToggleButton), Submit (Button)  
On submit → validate + Toast message.

This style question is common in practicals/viva.

---

# Exam Practice Questions — Unit 5

## Short (2–5 marks)

1. How do you hide the title/action bar in Android?  
2. Differentiate portrait and landscape orientation.  
3. How to fix activity orientation in Manifest?  
4. What is Form Widget Palette?  
5. Write XML for EditText and Button.  
6. Explain button click event handling in Android.  
7. What is Toast? Write syntax to display Toast.  
8. Differentiate Toast and Notification.  
9. Explain ToggleButton attributes `textOn` and `textOff`.  
10. Explain CheckBox methods `isChecked()` and `setChecked()`.  

## Long (8–12 marks)

1. Explain screen orientation handling and hiding title/action bar with examples.  
2. Explain Form widgets: TextField, Button, click event, and Toast with code.  
3. Explain ToggleButton and CheckBox with attributes, methods, and event handling.  
4. Design a registration UI in Android XML and explain event handling for Submit.  

## Practical Tasks

1. Form with Name + Button → Toast greeting  
2. ToggleButton demo with ON/OFF Toast  
3. CheckBox terms validation  
4. Simple notification demo (Practical 7)  
5. Image display / music play apps (Practical 9 & 10)  

---

# Quick Revision Box

- Hide ActionBar: theme or `getSupportActionBar().hide()`  
- Orientation lock: `android:screenOrientation`  
- EditText = input; Button = action  
- Toast = temporary message  
- ToggleButton = ON/OFF with `textOn`/`textOff`  
- CheckBox = `isChecked()` / `setChecked()`  

---

**End of Unit 5**
