# Mini LLM — Android App

A native Android app (Kotlin, classic Views — no Compose, no React
Native) for the Mini LLM: a small language model built and trained
from scratch on the complete works of William Shakespeare.

The phone cannot run the model itself — the model is a PyTorch
checkpoint that needs a real computer. So this app is the face and
the Mini LLM web app is the brain:

1. You type a starting line in the app, pick a temperature and a
   length, and tap **Write**.
2. The app sends the line to the Mini LLM web app running on a
   computer (`POST /generate`).
3. The model writes there, and the text comes back to the phone.

Nothing is faked: if the server cannot be reached, the app says so
in plain words instead of inventing text.

## Screens

- **Write** — a prompt box (it starts with `ROMEO:`), a temperature
  slider (0.2 to 1.2 — low is careful and repetitive, high is wild
  and invents more words), a length choice (Short 200 / Medium 500 /
  Long 1000 characters), and the result in a warm parchment panel.
- **History** — every generation is saved on the device. Tap one to
  read it in full; the **Clear history** button deletes them all.
- **Settings** — the model server address, a **Test connection**
  button (it asks the server's `/health` endpoint and reports the
  model's size), and an honest About section.

## Install the APK on a phone

A ready-made APK, `Mini-LLM.apk`, sits in the root of this project.

1. Copy `Mini-LLM.apk` to the phone (USB, email it to yourself, a
   file-sharing app — any way you like).
2. On the phone, open the file with the Files app. Android will ask
   you to allow installs from that app ("Install unknown apps") —
   allow it for this install.
3. Tap **Install**. The app appears in the launcher as **Mini LLM**.

It needs Android 7.0 (API 24) or newer. The APK is signed with a
debug key, which is fine for personal use and testing; it is not a
Play Store release build.

## The two-part setup

The app only works together with the model server:

1. **Start the server.** On a computer, run the Mini LLM web app
   (the `mini-llm-app` project) with the trained checkpoint in
   place:
   ```
   pip install -r requirements.txt
   python app.py
   ```
   It serves on port 5000.
2. **Point the app at it.** In the app's **Settings** screen, enter
   the computer's address on your Wi-Fi network, for example
   `http://192.168.1.10:5000`, and save. The exact numbers depend on
   your network — the computer and the phone must be on the same
   Wi-Fi. (The address filled in by default, `http://10.0.2.2:5000`,
   only works from the Android emulator, where 10.0.2.2 means "the
   computer the emulator runs on".)
3. Use **Test connection** in Settings to confirm the phone can
   reach the model, then go to **Write** and tap **Write**.

## About the model — honest limits

- The model has **9.96 million parameters** and was trained from
  scratch — no pre-trained parts — on the complete works of
  Shakespeare, about 5.4 million characters of text.
- It learned the *patterns* of Shakespeare's writing one character
  at a time: character names in capitals, old-fashioned English,
  real words mixed with invented ones.
- It did **not** learn facts or meaning. It cannot answer questions
  or hold a conversation. It only continues the text you give it,
  in that style.
- Generation happens on the server's CPU and takes a few seconds
  for longer outputs.

## Building the project

### Android Studio (the normal way)

Open this folder in Android Studio and let it sync. It is a standard
Gradle project:

- Gradle 8.9 (wrapper included), Android Gradle Plugin 8.5.2,
  Kotlin 2.0.20
- compileSdk / targetSdk 34, minSdk 24
- Package: `com.aryanch.minillm`

Run **Build > Build APK(s)** or use the Gradle `assembleDebug` task.
Android Studio will write its own `local.properties` with your SDK
path (the one in this folder points at the machine the APK was
first built on — it is safe to let Studio replace it).

### Manual build (no Gradle)

`build-apk.sh` in this folder builds the APK directly with the
Android SDK build tools and the Kotlin compiler (aapt2, javac,
kotlinc, d8, zipalign, apksigner). It exists for environments where
Gradle itself cannot run. It needs `ANDROID_SDK`, `KOTLINC`, and
`JAVA_HOME` (JDK 17) set, and writes
`app/build/manual/app-debug.apk`.

## Dependencies

Deliberately almost none: the Kotlin standard library is the only
one. Networking is `HttpURLConnection`, JSON is the `org.json`
built into Android, and storage is `SharedPreferences`.

## License

MIT License — Copyright (c) 2026 Aryanmouli Cherupalli. See
`LICENSE`.
