# Chapter 2 — Development Environment ပြင်ဆင်ခြင်း

**AetherCode Academy — C# Fundamentals**

[သင်ရိုးစာရင်း](./00-Tableof_Contents.md) | [Chapter 1](./01-Chapter%201.md)

## 2.1 အခန်းမိတ်ဆက်

C# Code ရေးသား၊ Build၊ Run နှင့် Debug လုပ်နိုင်ရန် .NET SDK နှင့် IDE ကို ပြင်ဆင်မည်။ AuthCourse နှင့် တူညီစေရန် .NET 10 (net10.0) နှင့် C# 14 ကို ဆက်လက်အသုံးပြုမည်။ ဤသင်ခန်းစာသည် supported Windows 11 နှင့် Visual Studio 2026 Community ကို အခြေခံထားသည်။ Mac/Linux သုံးသူများသည် .NET SDK နှင့် VS Code/C# Dev Kit ကို သက်ဆိုင်ရာ OS အတွက် Microsoft လမ်းညွှန်အတိုင်း အသုံးပြုနိုင်သည်။

## 2.2 Learning Objectives

- SDK၊ Runtime၊ IDE တို့၏ တာဝန်ကို ခွဲခြားနိုင်ရန်။
- Visual Studio နှင့် .NET 10 SDK ကို တပ်ဆင်နိုင်ရန်။
- .NET CLI ဖြင့် တပ်ဆင်ထားသော SDK များကို စစ်ဆေးနိုင်ရန်။
- Course workspace နှင့် global.json ကို ပြင်ဆင်နိုင်ရန်။
- SDK Version နှင့် Target Framework မတူကြောင်း နားလည်ရန်။

## 2.3 လိုအပ်သော Tools

| Tool | အသုံးပြုပုံ |
| --- | --- |
| .NET 10 SDK | Project ဖန်တီးခြင်း၊ Build၊ Run၊ Test |
| Visual Studio 2026 Community | Code Editor၊ Debugger၊ Project Management |
| PowerShell | Command Line ဖြင့် SDK စစ်ဆေးခြင်း |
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

### Step 4 — .NET 10 SDK ရှိမရှိ စစ်ခြင်း

PowerShell အသစ်ဖွင့်ပြီး —

```powershell
dotnet --list-sdks
```

10.0.xxx SDK တစ်ခုရှိပါက SDK ကို သီးခြားထပ်တပ်ဆင်ရန် မလိုပါ။ မရှိပါက [.NET 10 Download](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) စာမျက်နှာမှ Windows SDK installer (x64 သို့မဟုတ် Arm64) ကို ရွေး၍ တပ်ဆင်ပါ။ Runtime သက်သက် မရွေးပါနှင့်။ တပ်ဆင်ပြီး Terminal အသစ်ဖွင့်ကာ ထပ်စစ်ပါ။

2026-12-13 တွင် Official Download page ၌ SDK 10.0.405 ကို တွေ့ရှိရသည်။ နောင်ဖတ်သူများသည် .NET 10 အတွက် လက်ရှိ supported servicing release ကို ရွေးပါ။ နမူနာ version နံပါတ်ကို အတိအကျတူရန် မလိုအပ်ပါ။

## 2.5 Part B — .NET CLI စစ်ဆေးခြင်း

CLI ဆိုသည်မှာ Command-line Interface ဖြစ်ပြီး dotnet command ဖြင့် .NET Tools ကို စာသားညွှန်ကြားချက်များ အသုံးပြု၍ ကိုင်တွယ်နိုင်သည်။

```powershell
dotnet --list-sdks
dotnet --list-runtimes
dotnet --version
dotnet --info
```

| Command | တာဝန် |
| --- | --- |
| dotnet --list-sdks | တွေ့ရှိနိုင်သော SDK များကို ပြသည် |
| dotnet --list-runtimes | တွေ့ရှိနိုင်သော Runtime များကို ပြသည် |
| dotnet --version | လက်ရှိ directory အတွက် ရွေးချယ်ထားသော SDK ကို ပြသည် |
| dotnet --info | SDK၊ Runtime၊ OS နှင့် architecture အချက်အလက်များကို ပြသည် |

နမူနာ output (စက်အလိုက် version နှင့် path ကွာနိုင်သည်) —

```text
10.0.405 [C:\Program Files\dotnet\sdk]
11.0.101 [C:\Program Files\dotnet\sdk]
```

.NET 10 နှင့် .NET 11 တို့ကို အတူတပ်ဆင်နိုင်သည်။ Version 11 ရှိခြင်းကြောင့် Version 10 ကို ဖျက်ရန် မလိုပါ။ global.json မရှိပါက CLI သည် ပုံမှန်အားဖြင့် နောက်ဆုံး installed SDK ကို ရွေးသည်။

## 2.6 Course Workspace ဖန်တီးခြင်း

PowerShell တွင် မိမိ project များ သိမ်းမည့် Folder ကို ပြောင်းပါ။ အောက်ပါနမူနာသည် Documents အောက်တွင် Folder အသစ်တစ်ခု ဖန်တီးသည်။ Repository ကို clone လုပ်ထားသူများသည် အသစ်မဖန်တီးဘဲ clone လုပ်ထားသော root သို့ cd လုပ်ပါ။

```powershell
cd ([Environment]::GetFolderPath('MyDocuments'))
mkdir AetherCode.CSharpFundamental
cd AetherCode.CSharpFundamental
```

Folder ရှိပြီးသားဆိုလျှင် mkdir မလုပ်ဘဲ cd ဖြင့် ဝင်ပါ။ Command အားလုံးကို တစ်ကြောင်းစီ Run ပါ။

```powershell
Get-Location
```

လက်ရှိနေရာသည် AetherCode.CSharpFundamental Folder ဖြစ်ကြောင်း စစ်ပါ။ ဒီ Folder အောက်တွင် Chapter 3 မှာ Solution နှင့် src/ Console Project တည်ဆောက်မည်။

## 2.7 global.json ဖန်တီးခြင်း

Workspace root ထဲတွင် AuthCourse ပုံစံအတိုင်း SDK ရွေးချယ်မှုကို သတ်မှတ်မည်။ global.json ရှိပြီးသားဆိုလျှင် ထပ်ဖန်တီးခြင်းမပြုဘဲ ဖိုင်ကို စစ်ပါ။

```powershell
dotnet new globaljson --sdk-version 10.0.100 --roll-forward latestFeature
```

Generated file ကို File Explorer သို့မဟုတ် Text Editor ဖြင့် ဖွင့်ပါ။ sdk object အတွင်း allowPrerelease ကို false အဖြစ် ထည့်သွင်းပြီး အောက်ပါအတိုင်း Save ပါ။ Course repository တွင်လည်း ဤဖိုင်ကို ပြင်ဆင်ထားသည်။

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature",
    "allowPrerelease": false
  }
}
```

| Setting | အဓိပ္ပါယ် |
| --- | --- |
| version | SDK အနိမ့်ဆုံး baseline 10.0.100 |
| rollForward: latestFeature | လိုက်ဖက်သော 10.0 SDK feature band နှင့် patch များအနက် အမြင့်ဆုံးကို အသုံးပြုနိုင်စေသည် |
| allowPrerelease: false | Preview SDK မရွေးစေရန် သတ်မှတ်သည် |

ဒီ configuration သည် 11.0 SDK သို့ roll forward မလုပ်ပါ။ 10.0.100 ကို သီးခြားတပ်ဆင်ရန်မလိုဘဲ 10.0.405 ကဲ့သို့ လိုက်ဖက်သော stable 10.0 SDK ကို သုံးနိုင်သည်။ global.json ကို လက်ရှိ directory နှင့် အထက် parent directories များတွင် CLI က ရှာဖွေသည်။

## 2.8 SDK Version ပြန်စစ်ခြင်း

```powershell
Get-Content global.json
dotnet --version
```

Expected example —

```text
10.0.405
```

10.0.xxx stable SDK တစ်ခု ပြသပါက Course SDK selection အဆင်ပြေသည်။ Version မတွေ့ပါက 10.0 SDK တပ်ဆင်ထားခြင်းနှင့် လက်ရှိ Folder မှန်ခြင်းကို စစ်ပါ။

## 2.9 SDK နှင့် Target Framework ကွာခြားချက်

global.json သည် Build အတွက် SDK ရွေးချယ်မှုကို သတ်မှတ်ခြင်းဖြစ်သည်။ Application target ကို သတ်မှတ်ခြင်း မဟုတ်ပါ။ Chapter 3 တွင် .csproj ထဲ၌ အောက်ပါ setting ကို တွေ့ရမည်။

```xml
<TargetFramework>net10.0</TargetFramework>
```

ယခု XML စာကြောင်းကို သီးခြား File အဖြစ် မရေးရပါ။ Project ဖန်တီးချိန်တွင် .csproj အတွင်း အသုံးပြုမည်။ net10.0 ၏ default language version သည် C# 14 ဖြစ်သည်။

## 2.10 Common Mistakes နှင့် Troubleshooting

| ပြဿနာ | စစ်ဆေးဖြေရှင်းရန် |
| --- | --- |
| dotnet is not recognized | SDK တပ်ဆင်ခြင်း၊ Terminal အသစ်ဖွင့်ခြင်း၊ Get-Command dotnet / where.exe dotnet ဖြင့် PATH စစ်ခြင်း |
| dotnet --list-sdks တွင် 10.0 မရှိ | Runtime သက်သက်မဟုတ်ဘဲ သက်ဆိုင်ရာ architecture SDK တပ်ဆင်ထားကြောင်း စစ်ပါ |
| dotnet --version က 11.0 ပြ | Get-Location နှင့် Get-Content global.json ဖြင့် root folder နှင့် config စစ်ပါ |
| A compatible .NET SDK was not found | 10.0 stable SDK ရှိမရှိ၊ global.json version/rollForward မှန်မမှန် စစ်ပါ |
| Visual Studio တွင် Console App မတွေ့ | Visual Studio Installer → Modify → .NET desktop development နှင့် .NET 10 components စစ်ပါ |
| global.json.txt ဖြစ်နေ | File Explorer တွင် file name extensions ပြ၍ အမည်ကို global.json ဟု ပြင်ပါ |

## 2.11 Best Practices နှင့် Design Decisions

- SDK ကို Official Microsoft Download page မှသာ ရယူပါ။
- Stable SDK ကို အသုံးပြုပြီး supported security patches များ တပ်ဆင်ပါ။
- global.json ဖြင့် developer တစ်ဦးချင်း၏ SDK ရွေးချယ်မှုကို တူညီသော major/minor version အတွင်း ထိန်းထားပါ။ latestFeature သည် patch အတိအကျတူညီမှုကို မအာမခံပါ။
- မလိုအပ်သော Workloads များကို မတပ်ဆင်ဘဲ လိုအပ်ချိန်မှ Modify လုပ်ပါ။
- Chapter 3 မရောက်မီ Solution/Project ကို အလျင်စလို မဖန်တီးပါနှင့်။

## 2.12 Exercises နှင့် Completion Checklist

- [ ] Visual Studio 2026 ကို ဖွင့်နိုင်သည်။
- [ ] dotnet --list-sdks တွင် 10.0.xxx SDK ပါသည်။
- [ ] dotnet --list-runtimes နှင့် dotnet --info ကို စမ်းပြီးပြီ။
- [ ] Course root folder ရှိသည်။
- [ ] global.json ကို root တွင် သိမ်းထားသည်။
- [ ] Course root တွင် dotnet --version က 10.0.xxx ပြသည်။
- [ ] SDK နှင့် Target Framework ကွာခြားချက်ကို ရှင်းပြနိုင်သည်။

Exercise: Course Folder အပြင်နှင့် အတွင်းတွင် dotnet --version ကို Run ကြည့်ပါ။ စက်တွင် SDK တစ်မျိုးတည်းရှိလျှင် output တူနိုင်သည်။ SDK 11 ပါရှိပြီး parent global.json မရှိလျှင် output ကွာနိုင်သည်။

## 2.13 Summary

SDK သည် Development Tools များ၊ Runtime သည် execution environment ဖြစ်ပြီး Visual Studio သည် IDE ဖြစ်သည်။ .NET 10 SDK နှင့် global.json ပြင်ဆင်ပြီးလျှင် Chapter 3 တွင် Console Application တည်ဆောက်နိုင်ပြီ။

Verification note: Commands နှင့် JSON configuration ကို Microsoft documentation နှင့် တိုက်ဆိုင်စစ်ဆေးထားသည်။ Windows installer ကို ကိုယ်တိုင် run စမ်းသပ်ခြင်းမပြုထားသဖြင့် actual UI/screenshots သည် အသုံးပြုသူ၏ release အလိုက် ကွာနိုင်သည်။ Output များသည် expected examples ဖြစ်သည်။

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
Development Environment Setup
C# ရေးဖို့ လိုအပ်တဲ့ Tools တွေ အတူတူ ပြင်ဆင်ကြမယ်။

### 02/10 — Tools
.NET 10 SDK — Build / Run / Test
Visual Studio 2026 — Code ရေးရန် IDE
PowerShell — Commands အသုံးပြုရန်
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
PowerShell ကို အသစ်ဖွင့်ပါ။
```powershell
dotnet --list-sdks
```
10.0.xxx ပါရင် SDK ထပ်သွင်းဖို့ မလိုပါ။

### 09/10 — SDK မရှိသေးရင်
dotnet.microsoft.com/download/dotnet/10.0
Windows .NET 10 SDK ကို ရွေးပါ။
စက်အမျိုးအစားအလိုက် x64 / Arm64 ရွေးပါ။
Runtime သက်သက် မရွေးပါနဲ့။
တပ်ဆင်ပြီး PowerShell အသစ်ဖွင့်ပါ။

### 10/10 — Check & Next
```powershell
dotnet --list-sdks
```
Expected: 10.0.xxx
Visual Studio ဖွင့်နိုင်ပြီး SDK 10 ရှိရင် Part B ဆက်ပါ။
NEXT: SDK Verification & global.json

## 2.16 TikTok Photo Slide Content — Part B

### 01/10 — Cover
C# FUNDAMENTALS · CHAPTER 02B
SDK Verification & Configuration
.NET 10 ကို Course တစ်လျှောက် အသုံးပြုနိုင်အောင် ပြင်ဆင်မယ်။

### 02/10 — Check Installed SDKs
PowerShell အသစ်ဖွင့်ပါ။
```powershell
dotnet --list-sdks
dotnet --list-runtimes
```
SDK နဲ့ Runtime စာရင်းတွေကို စစ်ပါ။

### 03/10 — Check Active SDK
```powershell
dotnet --version
dotnet --info
```
--version = ရွေးချယ်ထားတဲ့ SDK
--info = စက်နဲ့ .NET အချက်အလက်
11.0.xxx ပြရင်လည်း 10 ကို ဖျက်စရာမလိုပါ။

### 04/10 — Create Workspace
PowerShell တွင် တစ်ကြောင်းစီ Run ပါ။
```powershell
cd ([Environment]::GetFolderPath(
  'MyDocuments'))
mkdir AetherCode.CSharpFundamental
cd AetherCode.CSharpFundamental
```
Folder ရှိပြီးသားဆို mkdir ကျော်ပါ။ Repo clone ရှိရင် root ကို ဝင်ပါ။

### 05/10 — Confirm Folder
```powershell
Get-Location
```
AetherCode.CSharpFundamental Folder ထဲ ရောက်နေကြောင်း စစ်ပါ။
ဒီ Folder က Course root ဖြစ်ပါတယ်။

### 06/10 — Create global.json
Root folder ထဲမှာ Run ပါ။
```powershell
dotnet new globaljson `
  --sdk-version 10.0.100 `
  --roll-forward latestFeature
```
PowerShell line continuation အတွက် backtick ကို သုံးထားပါတယ်။ global.json ရှိပြီးသားဆို ဖိုင်ကိုသာ စစ်ပါ။

### 07/10 — Edit global.json
Text Editor ဖြင့် ဖွင့်ပြီး Save ပါ။
```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature",
    "allowPrerelease": false
  }
}
```
Visual: Code panel, exact file name.

### 08/10 — Understand the Settings
version — အနိမ့်ဆုံး SDK baseline
latestFeature — လိုက်ဖက်တဲ့ 10.0 SDK အသစ်ကို သုံးနိုင်တယ်။
allowPrerelease: false — Preview SDK မသုံးဘူး။
.NET 11 သို့ မပြောင်းဘူး။

### 09/10 — Verify
Root folder ထဲမှာ Run ပါ။
```powershell
dotnet --version
```
Expected example: 10.0.405
10.0.xxx ဆိုရင် အဆင်ပြေပြီ။
မတွေ့ရင် SDK နဲ့ folder ကို ပြန်စစ်ပါ။

### 10/10 — Ready to Code
Visual Studio ✓
.NET 10 SDK ✓
Course Folder ✓
global.json ✓
NEXT: Chapter 03 — Your First Console Application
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

.NET SDK Version စစ်ဆေးတာ၊ Course Folder ဖန်တီးတာနဲ့ global.json ပြင်ဆင်တာကို လက်တွေ့လိုက်လုပ်ကြမယ်။ .NET 11 ရှိပြီးသားဆိုလည်း .NET 10 ကို တွဲသုံးနိုင်ပါတယ်။

သင်ခန်းစာအပြည့်အစုံ (အခမဲ့):
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/02-Chapter%202.md

#AetherCodeAcademy #CSharp #DotNET #Programming #MyanmarDeveloper

---

[သင်ရိုးစာရင်းသို့ ပြန်ရန်](./00-Tableof_Contents.md)

Next — Chapter 3: ပထမဆုံး Console Application တည်ဆောက်ခြင်း

**AetherCode Academy — Learn. Build. Engineer.**
