<div align="center">
  <img src="assets/icon.png" alt="" width="88">
  <h1>Crucere</h1>
  <p><b>You collected the research. Crucere reads it.</b><br>Five AI researchers read every source and argue it out, and a Judge rules. All of it on your own computer.</p>
  <p>
    <a href="https://github.com/MichaelLisboa/crucere-releases/releases/latest"><img src="https://img.shields.io/github/v/release/MichaelLisboa/crucere-releases?label=version&color=ff884d" alt="Latest version"></a>
    <img src="https://img.shields.io/badge/for-Windows%20%C2%B7%20Mac%20%C2%B7%20Android-5b6470" alt="Windows, Mac and Android">
    <img src="https://img.shields.io/badge/runs%20on-your%20computer-5b6470" alt="Runs on your computer">
    <img src="https://img.shields.io/badge/stage-alpha-5b6470" alt="Alpha">
  </p>
  <p>
    <a href="https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.29/Crucere-0.5.29-windows.exe"><img src="assets/windows.svg" alt="Download for Windows" width="113"></a>
    <a href="https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.29/Crucere-0.5.29-mac.dmg"><img src="assets/mac.svg" alt="Download for Mac" width="80"></a>
    <a href="https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.19/Crucere-0.5.19-android.apk"><img src="assets/android.svg" alt="Download for Android" width="107"></a>
  </p>
</div>

<p align="center">
  <a href="https://crucere.com/judgments"><img src="assets/crucere.png" alt="Crucere on three screens: the sources compared side by side, the room's ruling, and the five researchers mid-debate" width="100%"></a>
</p>

<table>
  <tr>
    <td width="33%" valign="top"><b>The sources</b><br>Where they agree, and where they collide.</td>
    <td width="34%" valign="top"><b>The ruling</b><br>The answer, and the reasoning behind it.</td>
    <td width="33%" valign="top"><b>The room</b><br>Five AI researchers argue it out. A Judge rules.</td>
  </tr>
</table>

Be honest. That folder of PDFs, reports and spreadsheets? You haven't read it.

Nobody has. So, hand it over.

A room of five AI researchers reads every source. They show you where your sources agree, where they collide, and which ones never mention the thing at all. They suggest the questions worth asking. Then they argue it out, and a Judge rules on what was actually said.

You get the answer, the reasoning behind it, and a report you can hand to someone else. PDF, PowerPoint, audio or video. (The phone doesn't make the PDF yet.)

And all of it runs on your own computer. Nothing you upload or ask goes anywhere. No account. No sign-in. No cloud.

## Don't take my word for it

Here's what the room actually ruled. Real questions, real sources, nothing tidied up.

| The question | Research it saved |
| --- | --- |
| [The world has survived a brewing energy crisis for seven months. What should we watch next?](https://crucere.com/judgments/1790932590-dca5ad) | 32 hours, 5 minutes |
| [What is the difference between the dot-com boom and the AI boom?](https://crucere.com/judgments/1790269687-3b45f0) | 14 hours, 2 minutes |
| [Will the Fed Chair lower rates?](https://crucere.com/judgments/1790267642-4767fd) | 9 hours, 22 minutes |

Each one shows the answer, who argued what, and the sources it came from. There are [nine more](https://crucere.com/judgments) where those came from.

## Get it

| | Download | Runs on | Size |
| --- | --- | --- | --- |
| **Windows** | [Crucere-0.5.29-windows.exe](https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.29/Crucere-0.5.29-windows.exe) | Windows 10 or 11, 64-bit | 176 MB |
| **Mac** | [Crucere-0.5.29-mac.dmg](https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.29/Crucere-0.5.29-mac.dmg) | Apple silicon, macOS 15 or later | 147 MB |
| **Android** | [Crucere-0.5.19-android.apk](https://github.com/MichaelLisboa/crucere-releases/releases/download/v0.5.19/Crucere-0.5.19-android.apk) | Android 12 or later | 133 MB |

Windows and Mac are on version 0.5.29. Android is still on 0.5.19, and catching up. It's an alpha. Things will break.

## The installers went on a diet

Windows was 1.7 GB. Mac was 382 MB. Now Windows is 176 MB and the Mac 147 MB.

Crucere needs something to run the AI models. On Windows and Mac that something is [Ollama](https://ollama.com), a free program, and the installers used to bring it along whether you needed it or not.

Not anymore. Crucere fetches Ollama the first time it opens, and only if you don't have it.

Already have Ollama? Crucere leaves yours alone.

Android doesn't use Ollama at all. It runs its own model, Google's Gemma, built to run directly on a phone.

## Installing it

The Windows installer and the Mac disk image are signed. Android isn't yet, so your phone will ask if you're sure. You're sure.

- **Windows.** Run the file. It's signed by MAL from 0.5.25, but Windows is slow to trust a new name. If you still see "Windows protected your PC", choose **More info**, then **Run anyway**.
- **Mac.** Open the disk image and drag Crucere into Applications. No installer, no password. It's signed and notarised by Apple, so there are no trips to Privacy & Security.
- **Android.** Open the file, and let your browser or file manager install apps when it asks.

## One more download

Sorry. Crucere fetches its AI model the first time it opens. On Windows and Mac, it fetches Ollama too if you don't have it.

Go make a coffee. After that, it works without an internet connection.

## It updates itself

On Windows, from 0.5.20, a button shows up beside the version number when there's a new version. One click, and Crucere comes back on the new one.

From 0.5.28, the Mac looks for you. Once a day it checks, shows you what changed, installs it and opens again. Or choose **Check for Updates…** in the Crucere menu.

On anything older, or on a Mac before 0.5.28, install the new one yourself. After that, updates arrive in the app.

Android doesn't do this yet. For that, you download the new installer.

## Something broke?

Good. That's what an alpha is for.

[Open an issue](https://github.com/MichaelLisboa/crucere-releases/issues) and tell me what happened. Questions, revelations and insults are all welcome.

Thanks for trying it.

---

<p align="center">
  <sub><a href="https://crucere.com">crucere.com</a> · <a href="https://crucere.com/privacy">Privacy</a> · <a href="https://github.com/MichaelLisboa/crucere-releases/issues">Report a problem</a> · <a href="https://github.com/MichaelLisboa/crucere-releases/releases">All versions</a></sub>
</p>
