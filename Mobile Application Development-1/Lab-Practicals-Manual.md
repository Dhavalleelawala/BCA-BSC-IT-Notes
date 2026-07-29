# Lab Practicals Manual — Mobile Application Development – 1

**Course Code:** 006302301  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  
**Assessment:** Laboratory Assessment + Context problems/programs  

---

## Practical Index

| No. | Practical | Unit Link | Duration |
|---|---|---|---|
| 1 | Install Android + Hello World | 1–2 | 6 |
| 2 | Current Date and Time app | 1–2 | 6 |
| 3 | Simple Calculator | 2–5 | 6 |
| 4 | Multi-screen app (Button redirect) | 4 | 6 |
| 5 | Activity Life Cycle demo | 4 | 6 |
| 6 | Toast Class demo | 5 | 6 |
| 7 | Notifications demo | 5 | 6 |
| 8 | User data → JSON array → new Activity | 3–4 | 6 |
| 9 | Display pictures | 5 | 6 |
| 10 | Play music on user choice | 5 | 6 |
| | **Total** | | **60** |

---

# Practical 1: Install Android + Hello World

## Objective
Set up environment and create first app displaying “Hello World”.

## Steps
1. Install JDK; verify `java -version`  
2. Install Android Studio (standard setup)  
3. Open SDK Manager → install platform + emulator packages  
4. Create AVD and start emulator  
5. New Project → Empty Activity → name `HelloWorldApp`  
6. Ensure TextView shows `Hello World`  
7. Run on emulator  

## Expected Output
App opens and shows **Hello World**.

## Viva
- What is AVD?  
- What file contains UI XML?  

---

# Practical 2: Current Date and Time

## Objective
Display current date and time to user.

## Logic
Use `Calendar` / `Date` / `SimpleDateFormat` or `java.time` (if enabled).

### Sample Java

```java
TextView tvDateTime = findViewById(R.id.tvDateTime);
String current = new SimpleDateFormat("dd-MM-yyyy HH:mm:ss", Locale.getDefault())
        .format(new Date());
tvDateTime.setText(current);
```

Optional: Button “Refresh” to update time.

## Expected Output
Screen shows today’s date and current time.

---

# Practical 3: Simple Calculator

## Objective
Create calculator for +, −, ×, ÷.

## UI
- Two EditTexts (`etNum1`, `etNum2`)  
- Buttons: Add, Sub, Mul, Div  
- TextView for result  

## Sample Add logic

```java
double a = Double.parseDouble(etNum1.getText().toString());
double b = Double.parseDouble(etNum2.getText().toString());
tvResult.setText(String.valueOf(a + b));
```

## Handle
- Empty input  
- Division by zero → Toast error  

---

# Practical 4: Multi-screen Application

## Objective
On button click, move user to another screen.

## Steps
1. Create `MainActivity` and `SecondActivity`  
2. Declare both in `AndroidManifest.xml`  
3. Button in first activity:

```java
Intent i = new Intent(MainActivity.this, SecondActivity.class);
startActivity(i);
```

Optional: pass data

```java
i.putExtra("username", name);
```

In second activity:

```java
String name = getIntent().getStringExtra("username");
```

---

# Practical 5: Activity Life Cycle Demo

## Objective
Demonstrate lifecycle callbacks.

## Method
In each method show Toast and/or Log:

```java
@Override protected void onCreate(Bundle b) { super.onCreate(b); setContentView(...); toast("onCreate"); }
@Override protected void onStart() { super.onStart(); toast("onStart"); }
@Override protected void onResume() { super.onResume(); toast("onResume"); }
@Override protected void onPause() { super.onPause(); toast("onPause"); }
@Override protected void onStop() { super.onStop(); toast("onStop"); }
@Override protected void onRestart() { super.onRestart(); toast("onRestart"); }
@Override protected void onDestroy() { super.onDestroy(); toast("onDestroy"); }
```

## Test
Open app, press Home, return, rotate (if not locked), back button — observe callbacks.

---

# Practical 6: Toast Class

## Objective
Demonstrate Toast messages.

## Tasks
1. Short Toast on button click  
2. Long Toast for error  
3. Toast showing EditText value  

```java
Toast.makeText(this, "Welcome", Toast.LENGTH_SHORT).show();
```

---

# Practical 7: Notifications

## Objective
Show a system notification.

## Outline (Android 8+)
1. Create NotificationChannel  
2. Build NotificationCompat  
3. Notify via NotificationManager  

### Minimal idea

```java
NotificationCompat.Builder builder = new NotificationCompat.Builder(this, CHANNEL_ID)
    .setSmallIcon(R.mipmap.ic_launcher)
    .setContentTitle("MAD Lab")
    .setContentText("This is a notification demo")
    .setPriority(NotificationCompat.PRIORITY_DEFAULT);

NotificationManagerCompat.from(this).notify(1, builder.build());
```

(Create channel before notify on API 26+.)

---

# Practical 8: User Data → JSON Array → New Activity

## Objective
Take user input, store in JSON array, display on next Activity.

## UI
EditTexts: Name, Email, Phone + Button Save/Show

## Sample logic

```java
JSONArray arr = new JSONArray();
JSONObject obj = new JSONObject();
obj.put("name", name);
obj.put("email", email);
obj.put("phone", phone);
arr.put(obj);

Intent i = new Intent(this, DetailsActivity.class);
i.putExtra("jsonData", arr.toString());
startActivity(i);
```

In DetailsActivity, parse string back to JSONArray/JSONObject and show in TextViews.

### Note
This practical connects **XML UI + Java + JSON data transfer**.

---

# Practical 9: Display Pictures

## Objective
Display images in app.

## Options
1. ImageView with drawable resource:

```xml
<ImageView
    android:id="@+id/imgPhoto"
    android:src="@drawable/sample"
    android:layout_width="200dp"
    android:layout_height="200dp" />
```

2. Button to switch images:

```java
imgPhoto.setImageResource(R.drawable.image2);
```

Place images in `res/drawable`.

---

# Practical 10: Play Music on User Choice

## Objective
Play/stop music based on user action.

## Outline
1. Put `song.mp3` in `res/raw/`  
2. Use `MediaPlayer`

```java
MediaPlayer mp = MediaPlayer.create(this, R.raw.song);
btnPlay.setOnClickListener(v -> mp.start());
btnPause.setOnClickListener(v -> mp.pause());
btnStop.setOnClickListener(v -> { mp.stop(); /* recreate player if needed */ });
```

### Important
Release MediaPlayer in `onDestroy()` to avoid memory leaks.

```java
@Override
protected void onDestroy() {
    if (mp != null) { mp.release(); mp = null; }
    super.onDestroy();
}
```

---

# Lab Record Format (Suggested)

For each practical write:

1. Aim  
2. Apparatus / Software  
3. Theory (4–6 lines)  
4. Procedure  
5. Program (XML + Java key parts)  
6. Output (screenshot)  
7. Conclusion  

---

# Common Lab Errors & Fixes

| Problem | Fix |
|---|---|
| Emulator too slow | Enable virtualization; reduce AVD RAM; use lower API image |
| App not installed | Enable USB debugging / select correct device |
| `findViewById` null | Wrong id / setContentView missing |
| ActivityNotFound | Activity not in Manifest |
| JSONException | Check put/get keys and try-catch |
| Notification not showing | Create channel; check icon; app notification permission on newer Android |

---

# Continuous Assessment Tips (Practical)

- Keep one Git/folder backup of all 10 apps  
- Use clear package names: `com.college.practical1` ...  
- Same UI style across practicals (padding, button sizes)  
- Be ready for viva on Toast vs Notification, Intent extras, Lifecycle  

---

**End of Lab Manual**
