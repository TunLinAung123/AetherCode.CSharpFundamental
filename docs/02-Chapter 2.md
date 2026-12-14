# Chapter 2 — Development Environment ပြင်ဆင်ခြင်း

**AetherCode Academy — C# Fundamentals**

[သင်ရိုးစာရင်း](./00-Tableof_Contents.md) | [Chapter 1](./01-Chapter%201.md)

## 2.1 အခန်းမိတ်ဆက်

C# Code ရေးသား၊ Build၊ Run နှင့် Debug လုပ်နိုင်ရန် .NET SDK နှင့် IDE ကို ပြင်ဆင်မည်။ AuthCourse နှင့် တူညီစေရန် .NET 10 (net10.0) နှင့် C# 14 ကို ဆက်လက်အသုံးပြုမည်။ ဤသင်ခန်းစာသည် supported Windows 11 နှင့် Visual Studio 2026 Community ကို အခြေခံထားသည်။ Mac/Linux သုံးသူများသည် .NET SDK နှင့် VS Code/C# Dev Kit ကို သက်ဆိုင်ရာ OS အတွက် Microsoft လမ်းညွှန်အတိုင်း အသုံးပြုနိုင်သည်။

## 2.2 Learning Objectives

- SDK၊ Runtime၊ IDE တို့၏ တာဝန်ကို ခွဲခြားနိုင်ရန်။
- Visual Studio နှင့် .NET 10 SDK ကို တပ်ဆင်နိုင်ရန်။
- Visual Studio Installer နှင့် File Explorer ဖြင့် Development Environment ကို စစ်ဆေးနိုင်ရန်။
- Course workspace နှင့် global.json ကို ပြင်ဆင်နိုင်ရန်။
- SDK Version နှင့် Target Framework မတူကြောင်း နားလည်ရန်။

## 2.3 လိုအပ်သော Tools

| Tool | အသုံးပြုပုံ |
| --- | --- |
| .NET 10 SDK | Project ဖန်တီးခြင်း၊ Build၊ Run၊ Test |
| Visual Studio 2026 Community | Code Editor၊ Debugger၊ Project Management |
| Notepad | global.json စာသားဖိုင် ပြင်ဆင်ခြင်း |
| PowerShell (Optional) | SDK diagnostics အတွက်သာ |
| File Explorer | Project Folder စီမံခြင်း |

Visual Studio 2026 သည် .NET 10 ကို support လုပ်သည်။ Community Edition ကို ကိုယ်ပိုင်လေ့လာရေးအတွက် အသုံးပြုနိုင်သည်။ လုပ်ငန်းအဖွဲ့အစည်းများအတွက် Community license စည်းကမ်းများကို သီးခြားစစ်ဆေးရမည်။ Supported OS နှင့် hardware requirements ကို တပ်ဆင်မီ စစ်ပါ။

## 2.4 Part A — Visual Studio နှင့် SDK တပ်ဆင်ခြင်း

### Step 1 — စက်အမျိုးအစား စစ်ခြင်း

Windows Settings → System → About တွင် System type ကို စစ်ပါ။ Intel/AMD 64-bit စက်အများစုအတွက် x64၊ ARM64 စက်အတွက် Arm64 package ကို အသုံးပြုပါ။

### Step 2 — Visual Studio Download

[Visual Studio Downloads](https://visualstudio.microsoft.com/downloads/) ကို ဖွင့်ပါ။ Visual Studio 2026 Community (stable release) ကို ရွေးချယ်၍ Installer ကို Download လုပ်ပါ။ Preview/Insiders မလိုအပ်ပါ။

### Step 3 — Workload ရွေးခြင်း

Visual Studio Installer ကို Run လုပ်ပြီး Workloads tab မှ **.NET desktop development** ကို ရွေးချယ်ပါ။ Installation details / Individual components တွင် .NET 10 development components ပါဝင်ကြောင်း စစ်ပါ။ အမည်နှင့် UI နေရာသည် installer release အလိုက် အနည်းငယ်ကွာနိုင်သည်။

ASP.NET and web development workload ကို AuthCourse အတွက် ကြိုတင်ရွေးချယ်နိုင်သော်လည်း ယခု Console Course အတွက် မလိုအပ်ပါ။ C++၊ MAUI၊ SQL Server စသည်တို့ကို ယခုအဆင့်တွင် မတပ်ဆင်လည်း ရသည်။

Install ကိုနှိပ်၍ တပ်ဆင်ပါ။ တပ်ဆင်ပြီး Visual Studio ကို ဖွင့်နိုင်ကြောင်း စစ်ပါ။ Sign-in နှင့် license prompt များကို installer လမ်းညွှန်အတိုင်း ဆောင်ရွက်ပါ။

### Step 4 — .NET 10 SDK ရှိမရှိ GUI ဖြင့် စစ်ခြင်း

Visual Studio Installer → Modify → Individual components / Installation details တွင် .NET 10 နှင့် သက်ဆိုင်သော development components ကို စစ်ပါ။ File Explorer address bar တွင် `C:\Program Files\dotnet\sdk` ကို ဖွင့်၍ ပုံမှန် x64 installation အတွက် 10.0.xxx folder ရှိမရှိ ကြည့်နိုင်သည်။ Custom install သို့မဟုတ် အခြား architecture ဖြစ်ပါက path ကွာနိုင်သည်။ Folder ရှိခြင်းတစ်ခုတည်းက SDK selection အလုပ်လုပ်ကြောင်း မအာမခံပါ။ Chapter 3 တွင် .NET 10 ကို ရွေး၍ Build လုပ်ခြင်းဖြင့် အတည်ပြုမည်။

မရှိပါက [.NET 10 Download](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) မှ stable Windows SDK installer (x64 / Arm64) ကို ရွေး၍ တပ်ဆင်ပါ။ Runtime သက်သက် မရွေးပါနှင့်။ Visual Studio ကို ပိတ်ပြီး ပြန်ဖွင့်ပါ။

## 2.5 Part B — Visual Studio Start Window

Visual Studio ကို ဖွင့်ပါ။ Start Window တွင် Create a new project၊ Open a project or solution နှင့် Clone a repository စသည့် ရွေးချယ်မှုများကို တွေ့နိုင်သည်။ Git Clone မဖြစ်မနေ မလိုပါ။ Chapter 3 မှာ ကိုယ်တိုင် project အသစ်ဖန်တီးမည်။ ရှိပြီးသား reference source ကို ဖွင့်လိုပါက README မှ Chapter ZIP ရယူ၍ Extract လုပ်ပြီး .slnx ကို ဖွင့်နိုင်သည်။

## 2.6 Course Workspace ဖန်တီးခြင်း — File Explorer

1. Documents သို့မဟုတ် မိမိ Project သိမ်းမည့် folder ကို File Explorer ဖြင့် ဖွင့်ပါ။
2. Right-click → New → Folder ဖြင့် AetherCode.CSharpFundamental ဟု အမည်ပေးပါ။ ရှိပြီးသားဆို ထပ်မဖန်တီးပါနှင့်။
3. ထို folder ထဲတွင် src ဟု folder တစ်ခု ဖန်တီးပါ။

ဤ folder သည် practice workspace ဖြစ်သည်။ Reference ZIP ကို ရယူထားသူများသည် သီးခြားနေရာတွင် Extract လုပ်ပါ။ GitHub repo နှင့် တိုက်ရိုက် sync လုပ်ရန် မလိုပါ။

## 2.7 global.json ဖန်တီးခြင်း — GUI

[Course global.json](../global.json) တွင်ရှိသော content ကို ကူးယူ၍ Notepad တွင် Paste လုပ်ပါ။ File → Save As → Course root ကို ရွေးပါ။ File name: global.json၊ Save as type: All files (*.*)၊ Encoding: UTF-8 သတ်မှတ်၍ Save ပါ။ ရှိပြီးသားဖိုင်ကို ဖွင့်စစ်ရုံသာ လိုပါသည်။

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature",
    "allowPrerelease": false
  }
}
```

version သည် baseline၊ latestFeature သည် လိုက်ဖက်သော 10.0 SDK feature band/patch အသစ်ကို ရွေးရန်၊ allowPrerelease false သည် preview SDK မရွေးရန် ဖြစ်သည်။ .NET 11 သို့ roll forward မလုပ်ပါ။ 10.0.100 ကို အတိအကျ ထပ်သွင်းရန် မလိုပါ။

## 2.8 Workspace စစ်ဆေးခြင်း

File Explorer → View → Show → File name extensions ကို ဖွင့်ပါ။ global.json.txt မဖြစ်ကြောင်း စစ်ပါ။ Workspace root တွင် global.json နှင့် src/ ရှိပါက Chapter 3 သို့ ဆက်ပါ။ .NET 10 SDK ရွေးချယ်မှုကို CLI ဖြင့် ထပ်မံစစ်လိုပါက အောက်ရှိ optional မှတ်စုကို ဖတ်နိုင်သည်။

## 2.9 SDK နှင့် Target Framework ကွာခြားချက်

global.json သည် Build အတွက် SDK ရွေးချယ်မှုကို သတ်မှတ်ခြင်းဖြစ်သည်။ Application target ကို သတ်မှတ်ခြင်း မဟုတ်ပါ။ Chapter 3 တွင် .csproj ထဲ၌ အောက်ပါ setting ကို တွေ့ရမည်။

```xml
<TargetFramework>net10.0</TargetFramework>
```

ယခု XML စာကြောင်းကို သီးခြား File အဖြစ် မရေးရပါ။ Project ဖန်တီးချိန်တွင် .csproj အတွင်း အသုံးပြုမည်။ net10.0 ၏ default language version သည် C# 14 ဖြစ်သည်။

## 2.10 Common Mistakes နှင့် Troubleshooting

| ပြဿနာ | ဖြေရှင်းနည်း |
| --- | --- |
| Console App template မတွေ့ | Visual Studio Installer → Modify → .NET desktop development စစ်ပါ |
| .NET 10 Framework မတွေ့ | .NET 10 SDK တပ်ဆင်ပြီး IDE ကို ပြန်ဖွင့်ပါ |
| global.json.txt ဖြစ်နေ | File name extensions ဖွင့်ပြီး .txt ဖယ်ပါ |
| Compatible SDK မတွေ့ | SDK 10 stable နှင့် global.json baseline စစ်ပါ |
| Visual Studio တွင် .NET 11 ရှိ | .NET 10 ကို တွဲတပ်နိုင်သည်။ ရှိပြီးသား SDK မဖျက်ပါနှင့် |

## 2.11 Best Practices နှင့် Design Decisions

- Microsoft Official Download မှသာ installer ယူပါ။ Supported stable SDK servicing updates ကို အသုံးပြုပါ။
- Visual Studio GUI ဖြင့် အရင်လေ့လာပြီး CLI ကို လိုအပ်မှ အသုံးပြုပါ။
- global.json နှင့် .csproj တာဝန်ကွာခြားကြောင်း မှတ်သားပါ။

## 2.12 Exercises နှင့် Completion Checklist

- [ ] Visual Studio 2026 ဖွင့်နိုင်သည်။
- [ ] .NET desktop development workload နှင့် .NET 10 SDK ရှိကြောင်း စစ်ပြီးပြီ။
- [ ] File Explorer ဖြင့် Course root နှင့် src/ ဖန်တီးပြီးပြီ။
- [ ] global.json ကို root တွင် မှန်ကန်စွာ Save ပြီးပြီ။
- [ ] SDK နှင့် Target Framework ကွာခြားချက်ကို ရှင်းပြနိုင်သည်။

Exercise: Notepad ဖြင့် global.json ဖွင့်၍ version၊ rollForward နှင့် allowPrerelease တို့ကို ရှာပါ။

## 2.13 Summary နှင့် Optional CLI Reference

Visual Studio၊ .NET 10 SDK နှင့် workspace အဆင်သင့်ဖြစ်ပါက Chapter 3 မှာ GUI ဖြင့် Project ဖန်တီးနိုင်ပြီ။ အောက်ပါ CLI commands များသည် diagnostics အတွက်သာ ဖြစ်ပြီး လိုက်လုပ်ရန် မလိုအပ်ပါ။

```powershell
dotnet --list-sdks
dotnet --list-runtimes
dotnet --version
dotnet --info
```

Course root တွင် dotnet --version ကို Run ပါက compatible stable 10.0.xxx ကို ပြသသင့်သည်။ SDK versions များ စက်အလိုက် ကွာနိုင်သည်။

Verification note: Microsoft Learn installation နှင့် SDK configuration လမ်းညွှန်များကို စစ်ဆေးထားသည်။ Visual Studio Installer ကို Windows စက်ပေါ်တွင် ကိုယ်တိုင် Run မစမ်းသပ်ထားပါ။ GUI အမည်၊ layout များသည် release အလိုက် ကွာနိုင်သည်။

## 2.14 Official References

- [Install .NET on Windows](https://learn.microsoft.com/dotnet/core/install/windows)
- [Download .NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual Studio downloads](https://visualstudio.microsoft.com/downloads/)
- [Visual Studio system requirements](https://learn.microsoft.com/visualstudio/releases/2026/system-requirements)
- [dotnet command](https://learn.microsoft.com/dotnet/core/tools/dotnet)
- [global.json overview](https://learn.microsoft.com/dotnet/core/tools/global-json)
- [C# language versioning](https://learn.microsoft.com/dotnet/csharp/language-reference/language-versioning)

---

## 2.15 TikTok Photo Slide Content — Part A

**1080 × 1920, Deep Navy / Cyan, AetherCode logo.** အောက်ပါစာသားကို editable text ဖြင့် ထည့်ပါ။ Installer screenshot များကို တကယ်တပ်ဆင်ထားသော စက်မှ ဖမ်းယူပြီး သက်ဆိုင်ရာ button ကို highlight လုပ်ပါ။

### 01/10 — Cover
C# FUNDAMENTALS · CHAPTER 02A
Visual Studio & .NET 10 Setup
C# ရေးဖို့ လိုအပ်တဲ့ Tools တွေ အတူတူ ပြင်ဆင်ကြမယ်။

### 02/10 — Tools
.NET 10 SDK — Build / Run / Test
Visual Studio 2026 — Code ရေးရန် IDE
File Explorer / Notepad — workspace ပြင်ဆင်ရန်
.NET 10 ကို AuthCourse နဲ့ တူညီအောင် သုံးမယ်။

### 03/10 — System Type
Settings → System → About
System type ကို စစ်ပါ။
Intel / AMD 64-bit → x64
ARM64 စက် → Arm64
Visual: About page crop.

### 04/10 — Download Visual Studio
visualstudio.microsoft.com/downloads/
Visual Studio 2026 Community (stable) ကို Download လုပ်ပါ။
Visual: Official download page screenshot.

### 05/10 — Open Installer
Download လုပ်ထားတဲ့ Installer ကို Run ပါ။
Workloads tab ကို ဖွင့်ပါ။
Visual: Installer screenshot.

### 06/10 — Select Workload
.NET desktop development ကို ရွေးပါ။
.NET 10 development components ပါကြောင်း စစ်ပါ။
ASP.NET and web development က AuthCourse အတွက် optional ဖြစ်ပါတယ်။
Visual: Workloads screenshot, highlight .NET desktop development.

### 07/10 — Install
Install ကို နှိပ်ပါ။
ပြီးရင် Visual Studio ကို ဖွင့်ကြည့်ပါ။
Visual: Actual install button / start window.

### 08/10 — Check .NET SDK
Visual Studio Installer → Modify → Individual components.
.NET 10 development components ကို စစ်ပါ။
File Explorer မှ sdk folder ကိုလည်း ကြည့်နိုင်သည်။
Visual: actual installer screenshot.

### 09/10 — SDK မရှိသေးရင်
dotnet.microsoft.com/download/dotnet/10.0
Windows .NET 10 SDK (x64 / Arm64) ကို Download → Install ပါ။
Runtime သက်သက် မရွေးပါနဲ့။
Visual: official download page.

### 10/10 — Check & Next
Visual Studio ဖွင့်နိုင်ပြီလား?
.NET 10 SDK တပ်ဆင်ပြီးပြီလား?
NEXT: 02B — GUI Workspace Setup

## 2.16 TikTok Photo Slide Content — Part B

### 01/10 — Cover
CHAPTER 02B — GUI Workspace Setup
Command မရိုက်ဘဲ C# ရေးဖို့ ပြင်ဆင်မယ်။

### 02/10 — Open Visual Studio
Start Menu → Visual Studio 2026.
Visual: Start Window.

### 03/10 — Know the Start Window
Create a new project — အသစ်ဆောက်ရန်။
Open a project or solution — ရှိပြီးသား ဖွင့်ရန်။
Git Clone လုပ်ရန် မလိုပါ။
Visual: highlight two buttons.

### 04/10 — Open File Explorer
Documents သို့မဟုတ် မိမိ Project သိမ်းမည့် folder ကို ဖွင့်ပါ။

### 05/10 — Create Course Folder
Right-click → New → Folder.
AetherCode.CSharpFundamental ဟု အမည်ပေးပါ။
ရှိပြီးသားဆို ကျော်ပါ။
Visual: folder creation.

### 06/10 — Create src Folder
Course root ထဲမှာ src ဟု Folder အသစ်တစ်ခု ဖန်တီးပါ။
Visual: folder tree.

### 07/10 — Prepare global.json
Notepad ဖွင့်ပါ။ GitHub မှ global.json စာသားကို ကူးထည့်ပါ။
```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature",
    "allowPrerelease": false
  }
}
```

### 08/10 — Save File
File → Save As.
Location: Course root.
File name: global.json.
Save as type: All files (*.*).
Encoding: UTF-8.
Visual: actual Save As dialog.

### 09/10 — Verify Folder
File Explorer → View → Show → File name extensions.
global.json.txt မဖြစ်ပါစေနဲ့။
Course root တွင် global.json နဲ့ src/ ရှိရမယ်။

### 10/10 — Ready to Code
Visual Studio ✓
.NET 10 SDK ✓
Course Folder ✓
global.json ✓
NEXT: Chapter 03 — Create Your First Console App with Visual Studio.
Full lesson: GitHub

## 2.17 TikTok Captions

### Part A

C# Fundamentals — Chapter 02A 💻

C# ရေးသားဖို့ .NET 10 SDK နဲ့ Visual Studio 2026 ကို အတူတူ တပ်ဆင်ကြမယ်။ Slide တွေကို အစဉ်လိုက် Swipe လုပ်ပြီး ကိုယ်တိုင် လိုက်လုပ်ပါ။

သင်ခန်းစာအပြည့်အစုံ (အခမဲ့):
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/02-Chapter%202.md

#AetherCodeAcademy #CSharp #DotNET #VisualStudio #MyanmarDeveloper

### Part B

C# Fundamentals — Chapter 02B 💻

Visual Studio Start Window၊ File Explorer နဲ့ Notepad သုံးပြီး Course Folder နဲ့ global.json ပြင်ဆင်ကြမယ်။ CLI မသိလည်း Slide အတိုင်း လိုက်လုပ်နိုင်ပါတယ်။

သင်ခန်းစာအပြည့်အစုံ (အခမဲ့):
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/02-Chapter%202.md

#AetherCodeAcademy #CSharp #DotNET #Programming #MyanmarDeveloper

---

[သင်ရိုးစာရင်းသို့ ပြန်ရန်](./00-Tableof_Contents.md)

Next — Chapter 3: ပထမဆုံး Console Application တည်ဆောက်ခြင်း

**AetherCode Academy — Learn. Build. Engineer.**
