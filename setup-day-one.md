# Day One: getting Flutter running on your Android phone

**The only goal today:** a blank Flutter app running on your physical phone, launched from your computer.

Not the Chinese app. Not any of your features. Just the default template app — a screen with a button that counts up. When you tap that button on your own phone and the number goes up, you're done for the day.

This will probably take 2–4 hours, most of it downloading. Some of it will fail the first time. That is normal and not a sign you're bad at this.

---

## Step 1 — Git

Flutter won't install without it.

Go to **git-scm.com**, download Git for Windows, run the installer. Click Next through every screen — all the defaults are correct.

---

## Step 2 — Turn on Windows Developer Mode

Skip this and you'll hit a confusing error later when you add plugins.

Press **Windows key**, type `Developer settings`, open it, turn **Developer Mode** on.

---

## Step 3 — VS Code

This is where you'll write code. Download from **code.visualstudio.com** and install.

Then inside VS Code:
1. Click the **Extensions** icon in the left sidebar (four squares).
2. Search `Flutter`, install the one published by Dart Code.
3. Press `Ctrl+Shift+P`, type `Flutter: New Project`.
4. It will notice you don't have the Flutter SDK and offer to download it. **Say yes.** Put it somewhere simple like `C:\dev\flutter` — avoid any folder with spaces in the name or anything inside OneDrive.

This is the easy path. You *can* install the SDK by hand and edit your PATH, but there's no reason to.

---

## Step 4 — Android Studio

You won't write code in it, but it owns the Android SDK, and Flutter needs that.

Download from **developer.android.com/studio**, install with defaults, open it once and let it finish its first-run setup.

Then, still in Android Studio:
- Open **SDK Manager** (it's in the settings menu, or on the welcome screen).
- Go to the **SDK Tools** tab.
- Tick **Android SDK Command-line Tools**. This is not on by default and Flutter will complain without it.
- Apply, let it download.

---

## Step 5 — Ask Flutter what's broken

Open a terminal (press Windows key, type `cmd`, Enter) and run:

```
flutter doctor
```

You'll get a checklist with ticks and crosses. Crosses are expected right now. Read what each one says — the messages are unusually good and usually tell you the exact command to run.

The one you'll almost certainly hit:

```
flutter doctor --android-licenses
```

Press `y` and Enter repeatedly until it stops asking.

Re-run `flutter doctor` until the Android line has a tick. Ignore any crosses about Visual Studio, Xcode, or Chrome — you don't need those.

---

## Step 6 — Unlock your phone for development

On the Android phone:

1. **Settings → About phone**
2. Find **Build number** and tap it **seven times**. It'll count down and then say you're a developer.
3. Go back to Settings. **Developer options** now exists — find it (sometimes under System).
4. Turn on **USB debugging**.

Plug the phone into your computer with a USB cable. A prompt will appear on the phone asking whether to trust this computer — accept it, and tick "always allow".

> If your phone doesn't show up in the next step, it's usually the cable (some are charge-only) or a missing manufacturer USB driver. Search "OEM USB drivers Android" plus your phone brand.

Check it worked:

```
flutter devices
```

Your phone should be listed by name.

---

## Step 7 — Run something

In your terminal, navigate to the project VS Code made in Step 3, then:

```
flutter run
```

First run is slow — several minutes, and it may look frozen. It isn't.

An app appears on your phone with a counter and a **+** button. Tap it.

That's day one. Go do something else.

---

## Step 8 — Save your work properly (10 minutes, do it now)

Before you write a single line of your own code, make a GitHub account and put this project in a repository. It costs nothing and it means you can never permanently destroy your work — which, at some point in the next few months, you will try very hard to do.

---

## What to ignore for now

You will see people online talking about state management, Riverpod, Bloc, clean architecture, and testing. All of it is real and none of it matters yet. Building the wrong thing carefully is worse than building the right thing roughly.

## When you get stuck

Copy the **entire** error message, not a summary of it. The exact text is almost always the answer.
