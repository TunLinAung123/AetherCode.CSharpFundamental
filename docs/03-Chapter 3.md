# Chapter 3 — ပထမဆုံး Console Application တည်ဆောက်ခြင်း

**AetherCode Academy — C# Fundamentals**

[သင်ရိုးစာရင်း](./00-Tableof_Contents.md) | [Chapter 2](./02-Chapter%202.md)

## 3.1 အခန်းမိတ်ဆက်

Chapter 2 တွင် ပြင်ဆင်ခဲ့သော .NET 10 SDK၊ Visual Studio နှင့် Course Root Folder ကို အသုံးပြုပြီး ပထမဆုံး Console Application တည်ဆောက်မည်။ Console Application သည် Terminal မှတစ်ဆင့် စာသားများကို ပြသနိုင်ပြီး နောက်ပိုင်းတွင် အသုံးပြုသူ၏ Input ကိုလည်း လက်ခံနိုင်သည်။

## 3.2 Learning Objectives

- Solution၊ Project နှင့် Source Code တို့၏ တာဝန်ကို ခွဲခြားနိုင်ရန်။
- .NET CLI ဖြင့် Solution နှင့် Console Project တည်ဆောက်နိုင်ရန်။
- .slnx၊ .csproj၊ Program.cs နှင့် global.json တို့ကို နားလည်ရန်။
- Top-level Statements နှင့် Main Method တို့ကို ခွဲခြားနိုင်ရန်။
- Code ရေးသားပြီး Build၊ Run နှင့် Expected Output စစ်ဆေးနိုင်ရန်။

## 3.3 Solution နှင့် Project

| အစိတ်အပိုင်း | တာဝန် |
| --- | --- |
| Solution | Project တစ်ခု သို့မဟုတ် အများအပြားကို စုစည်းစီမံခြင်း |
| Project | Source Files၊ Dependencies၊ Target Framework နှင့် Build Settings စီမံခြင်း |
| Source Code | Application Logic ရေးသားခြင်း |

.NET 10 တွင် dotnet new sln က .slnx XML-based solution ကို default အဖြစ် ဖန်တီးသည်။ AuthCourse နှင့် တူညီသော src/ structure ကို အသုံးပြုမည်။

## 3.4 Part A — Solution နှင့် Console Project တည်ဆောက်ခြင်း

### Step 1 — Workspace စစ်ဆေးခြင်း

Chapter 2 တွင် ဖန်တီးခဲ့သော AetherCode.CSharpFundamental root folder ကို File Explorer တွင် ဖွင့်ပြီး ထိုနေရာမှ PowerShell ဖွင့်ပါ။

```powershell
Get-Location
dotnet --version
```

10.0.xxx ပြသကြောင်းနှင့် global.json root တွင်ရှိကြောင်း စစ်ပါ။ Course repository ကို clone/download လုပ်ထားပြီး Solution နှင့် Project ရှိနေပါက Step 2–4 ကို ထပ်မလုပ်ဘဲ Step 5 သို့ သွားပါ။ ဖိုင်တစ်ခုချင်း ရှိပြီးသားဖြစ်ပါက သက်ဆိုင်ရာ ဖန်တီးသည့် command ကို ကျော်ပါ။ --force မသုံးပါနှင့်။

### Step 2 — Solution ဖန်တီးခြင်း

Root folder တွင် Run ပါ။

```powershell
dotnet new sln -n CSharpFundamental
```

CSharpFundamental.slnx ဖိုင် ပေါ်လာမည်။

### Step 3 — Console Project ဖန်တီးခြင်း

Root folder တွင် ဆက်လက် Run ပါ။

```powershell
dotnet new console -n CSharpFundamental.Console -o src/CSharpFundamental.Console -f net10.0
```

| Option | အဓိပ္ပါယ် |
| --- | --- |
| console | Console Application template |
| -n | Project name |
| -o | Output folder |
| -f | Target Framework |

Project နှင့် Program.cs ကို src/CSharpFundamental.Console ထဲတွင် ဖန်တီးပေးမည်။ Restore လုပ်စဉ် အင်တာနက် သို့မဟုတ် NuGet source လိုအပ်နိုင်သည်။

### Step 4 — Solution ထဲ Project ထည့်ခြင်း

Root folder မှ Run ပါ။

```powershell
dotnet sln CSharpFundamental.slnx add src/CSharpFundamental.Console
```

Project directory ထဲတွင် .csproj တစ်ခုသာ ရှိသဖြင့် directory path ကို အသုံးပြုနိုင်သည်။

### Step 5 — Project စာရင်းစစ်ခြင်း

```powershell
dotnet sln CSharpFundamental.slnx list
```

Expected project path —

```text
src/CSharpFundamental.Console/CSharpFundamental.Console.csproj
```

Path separator သည် OS အလိုက် ကွာနိုင်သည်။

## 3.5 File Structure

```text
AetherCode.CSharpFundamental/
├── .gitignore
├── README.md
├── global.json
├── CSharpFundamental.slnx
├── docs/
│   ├── 00-Tableof_Contents.md
│   ├── 01-Chapter 1.md
│   ├── 02-Chapter 2.md
│   └── 03-Chapter 3.md
└── src/
    └── CSharpFundamental.Console/
        ├── CSharpFundamental.Console.csproj
        └── Program.cs
```

Build ပြုလုပ်သောအခါ bin/ နှင့် obj/ folders ပေါ်လာနိုင်သည်။ ၎င်းတို့သည် generated files ဖြစ်ပြီး source code ကဲ့သို့ Git တွင် သိမ်းရန် မလိုအပ်ပါ။ Repository တွင် .gitignore ထည့်ထားသည်။ Local project အသစ်ဖန်တီးသူများသည်လည်း repository ရှိ .gitignore ကို root တွင် ကူးယူနိုင်သည်။

## 3.6 Project File ကို နားလည်ခြင်း

src/CSharpFundamental.Console/CSharpFundamental.Console.csproj ကို ဖွင့်ပါ။

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

| Setting | တာဝန် |
| --- | --- |
| Microsoft.NET.Sdk | ပုံမှန် .NET project အတွက် SDK build configuration |
| OutputType | Exe — executable application |
| TargetFramework | .NET 10 ကို target လုပ်သည် |
| ImplicitUsings | System ကဲ့သို့ အသုံးများသော namespace imports အချို့ အလိုအလျောက် ထည့်ပေးသည် |
| Nullable | Nullable reference type analysis ကို enable လုပ်သည် |

global.json က SDK ရွေးချယ်မှု၊ .csproj က Project Target Framework နှင့် Build Settings ကို စီမံခြင်းဖြစ်သည်။ Nullable ကို Chapter 18 တွင် ဆက်လေ့လာမည်။

## 3.7 Part B — Program.cs ရေးသားခြင်း

### Step 1 — Visual Studio တွင် Solution ဖွင့်ခြင်း

File Explorer မှ CSharpFundamental.slnx ကို Visual Studio 2026 ဖြင့် ဖွင့်ပါ။ Solution Explorer ရှိ CSharpFundamental.Console Project အောက်မှ Program.cs ကို ဖွင့်ပါ။

### Step 2 — Hello World

Program.cs ထဲက စာသားအားလုံးကို အောက်ပါ Code ဖြင့် အစားထိုး၍ Save (Ctrl + S) လုပ်ပါ။

```csharp
Console.WriteLine("Hello, C#!");
```

| Code | အလုပ်လုပ်ပုံ |
| --- | --- |
| Console | System namespace ရှိ Console class |
| . | Member access operator |
| WriteLine | စာသားထုတ်ပြပြီး စာကြောင်းအသစ်သို့ ဆင်းပေးသည့် method |
| "Hello, C#!" | String literal |
| ; | Statement အဆုံးသတ် |

C# သည် case-sensitive ဖြစ်သောကြောင့် Console နှင့် console၊ WriteLine နှင့် writeline တို့ မတူပါ။

### Step 3 — Build

PowerShell ကို Course root တွင် ပြန်ဖွင့်ပြီး —

```powershell
dotnet build CSharpFundamental.slnx
```

Build သည် source code ကို compile လုပ်ပြီး application artifacts ထုတ်ပေးသည်။ Syntax မှားပါက compiler diagnostics ပြမည်။ Restore လိုအပ်လျှင် ပုံမှန်အားဖြင့် အလိုအလျောက် ဆောင်ရွက်ပေးသည်။

Expected: Build succeeded (0 Error(s)).

### Step 4 — Run

```powershell
dotnet run --project src/CSharpFundamental.Console
```

Expected output —

```text
Hello, C#!
```

Visual Studio တွင် Startup Project ကို CSharpFundamental.Console အဖြစ် သတ်မှတ်ပြီး Ctrl + F5 ဖြင့်လည်း Run Without Debugging လုပ်နိုင်သည်။ Terminal output တွင် IDE မှ ထပ်ဖြည့်ထားသော စာသားများ ပါနိုင်သည်။

### Step 5 — စာကြောင်းများ ထပ်ထည့်ခြင်း

Program.cs အားလုံးကို အောက်ပါ Code ဖြင့် အစားထိုးပါ။

```csharp
Console.WriteLine("Hello, C#!");
Console.WriteLine("Welcome to AetherCode Academy.");
Console.WriteLine("Learn. Build. Engineer.");
```

Save ပြီး dotnet run command ကို ပြန်သုံးပါ။

Expected output —

```text
Hello, C#!
Welcome to AetherCode Academy.
Learn. Build. Engineer.
```

ဒီအခြေအနေကို Repository ၏ Chapter 3 Source Code အဖြစ် သိမ်းထားမည်။

## 3.8 Top-level Statements နှင့် Main Method

ပုံမှန် console template သည် Top-level Statements ကို အသုံးပြုသည်။ Developer က class နှင့် Main method ကို ကိုယ်တိုင် မရေးဘဲ compiler က entry point ကို စီစဉ်ပေးသည်။

အောက်ပါ Code သည် Hello World ကို explicit Main method ဖြင့် ရေးထားသော နှိုင်းယှဉ်နမူနာသာ ဖြစ်သည်။ ယခု project ထဲ ထပ်မထည့်ပါနှင့်။

```csharp
using System;

internal class Program
{
    private static void Main(string[] args)
    {
        Console.WriteLine("Hello, C#!");
    }
}
```

Top-level Statements သည် Project တစ်ခုတွင် file တစ်ခု၌သာ ရှိနိုင်သည်။ ယခု Course တွင် Program.cs ကို top-level ပုံစံဖြင့် ဆက်လက်အသုံးပြုမည်။ Classes နှင့် Methods ကို နောက်ပိုင်း Chapter များတွင် အသေးစိတ်လေ့လာမည်။

## 3.9 Build နှင့် Run ကွာခြားချက်

Build သည် Code ကို စစ်ဆေးပြီး executable artifacts ထုတ်ပေးခြင်း၊ Run သည် Application ကို အလုပ်လုပ်စေခြင်း ဖြစ်သည်။ dotnet run သည် ပုံမှန်အားဖြင့် လိုအပ်သော restore နှင့် build ကိုလည်း လုပ်ပေးသည်။ Build အောင်မြင်ခြင်းတစ်ခုတည်းဖြင့် Business Logic မှန်ကန်မှုကို အာမခံမပေးနိုင်ပါ။

## 3.10 Common Mistakes

| ပြဿနာ | ဖြေရှင်းနည်း |
| --- | --- |
| SDK not found | Chapter 2 အတိုင်း SDK 10 နှင့် global.json စစ်ပါ |
| Project already exists | အသစ်ထပ်ဖန်တီးမည့်အစား ရှိပြီးသားဖိုင်ကို ဖွင့်ပါ |
| CS1002 ; expected | Statement အဆုံး semicolon ထည့်ပါ |
| CS0103 name does not exist | Console စာလုံးအကြီးအသေးနှင့် အမည်စစ်ပါ |
| Couldn't find a project | Root မှ dotnet run --project src/CSharpFundamental.Console သုံးပါ |
| Output မပြောင်း | Program.cs ကို Save လုပ်ပြီး ပြန် Run ပါ |

## 3.11 Exercises

1. Program.cs တွင် ကိုယ့်နာမည်နှင့် မြို့အမည်ကို သီးခြားစာကြောင်းနှစ်ကြောင်းဖြင့် ထုတ်ပါ။ Run ပြီး ရလဒ်စစ်ပါ။
2. Semicolon တစ်ခုကို ခဏဖယ်ပြီး Build လုပ်ပါ။ Compiler message ကို ဖတ်ပြီး semicolon ပြန်ထည့်ပါ။ Build အောင်မြင်ကြောင်း ပြန်စစ်ပါ။
3. Console.WriteLine နှစ်ကြောင်း၏ အစီအစဉ်ကို ပြောင်းပြီး Output order ပြောင်းလဲပုံကို ကြည့်ပါ။ ပြီးလျှင် Chapter 3 final code ကို ပြန်ထားပါ။

## 3.12 Completion Checklist

- [ ] Solution ဖန်တီးပြီး Project ထည့်ထားသည်။
- [ ] .csproj တွင် net10.0 ရှိသည်။
- [ ] Program.cs ကို ကိုယ်တိုင် ပြင်ရေးနိုင်သည်။
- [ ] Build နှင့် Run ပြုလုပ်နိုင်သည်။
- [ ] Expected Output နှင့် Actual Output တိုက်ဆိုင်စစ်ဆေးပြီးပြီ။
- [ ] Top-level Statements နှင့် Main ကို အခြေခံခွဲခြားနိုင်သည်။

## 3.13 Summary

Solution သည် Project များကို စုစည်းပြီး Project file သည် Build Settings ကို သတ်မှတ်သည်။ Program.cs သည် Application Logic ရေးသားရန်ဖြစ်သည်။ ယခု ပထမဆုံး Console Application ကို တည်ဆောက်နိုင်ပြီဖြစ်၍ Chapter 4 တွင် Variables၊ Constants နှင့် Data Types ကို ဆက်လေ့လာမည်။

Verification note: Commands နှင့် syntax ကို Microsoft Learn documentation နှင့် တိုက်ဆိုင်စစ်ဆေးထားသည်။ လက်ရှိရေးသားသည့် environment တွင် .NET SDK မရှိသဖြင့် actual Build/Run မစမ်းသပ်နိုင်ပါ။ Output များသည် expected output ဖြစ်သည်။

## 3.14 Official References

- [dotnet new templates](https://learn.microsoft.com/dotnet/core/tools/dotnet-new-sdk-templates)
- [dotnet sln](https://learn.microsoft.com/dotnet/core/tools/dotnet-sln)
- [SLNX default in .NET 10](https://learn.microsoft.com/dotnet/core/compatibility/sdk/10.0/dotnet-new-sln-slnx-default)
- [C# program structure](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/)
- [Top-level statements](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/top-level-statements)
- [dotnet build](https://learn.microsoft.com/dotnet/core/tools/dotnet-build)
- [dotnet run](https://learn.microsoft.com/dotnet/core/tools/dotnet-run)

---

## 3.15 TikTok Photo Slide — Part A

Design: 1080 × 1920, navy/cyan, AetherCode logo, Chapter 03A, 10 slides. Commands ကို editable text ဖြင့် ရေးပါ။ ရှည်သော command များကို PowerShell backtick ဖြင့် ခွဲထားသည်။ backtick နောက်တွင် space မထည့်ပါနှင့်။ Actual IDE screenshot ကို ကိုယ်တိုင်ဖမ်းယူပါ။

### 01/10 — Cover
C# FUNDAMENTALS · CHAPTER 03A
Your First Console Application
Solution နဲ့ Project ကို အတူတူ ဆောက်ကြမယ်။

### 02/10 — Solution vs Project
Solution — Project တွေကို စုစည်းတယ်။
Project — Source Code နဲ့ Build Settings ကို စီမံတယ်။
Program.cs — Logic ရေးတဲ့ File။
Visual: Solution → Project → Program.cs.

### 03/10 — Check Workspace
Chapter 2 က Course Folder ထဲ PowerShell ဖွင့်ပါ။
```powershell
Get-Location
dotnet --version
```
10.0.xxx ပြရမယ်။ Repo မှာ Project ရှိပြီးသားဆို Slide 07 ကနေ ဆက်ပါ။

### 04/10 — Create Solution
```powershell
dotnet new sln -n CSharpFundamental
```
CSharpFundamental.slnx ပေါ်လာမယ်။
.NET 10 ရဲ့ default solution format က SLNX ဖြစ်ပါတယ်။

### 05/10 — Create Console Project
Root folder မှ command တစ်ခုအဖြစ် Run ပါ။
```powershell
dotnet new console `
  -n CSharpFundamental.Console `
  -o src/CSharpFundamental.Console `
  -f net10.0
```
Project ရှိပြီးသားဆို ကျော်ပါ။

### 06/10 — Add Project
```powershell
dotnet sln CSharpFundamental.slnx `
  add src/CSharpFundamental.Console
```
Solution ထဲ Console Project ထည့်တာပါ။

### 07/10 — Verify Project
```powershell
dotnet sln CSharpFundamental.slnx list
```
Expected: CSharpFundamental.Console.csproj ပါတဲ့ project path.

### 08/10 — Folder Structure
Root
  CSharpFundamental.slnx
  global.json
  src/
    CSharpFundamental.Console/
      CSharpFundamental.Console.csproj
      Program.cs
Visual: folder tree; wrap long filenames visually without altering them.

### 09/10 — Check Framework
.csproj ဖိုင်ကို ဖွင့်ကြည့်ပါ။
```xml
<TargetFramework>net10.0</TargetFramework>
```
ဒီစာကြောင်းက .NET 10 target ဖြစ်ကြောင်း ပြပါတယ်။ ဖိုင်အပြည့်အစုံကို GitHub မှာ ကြည့်နိုင်ပါတယ်။

### 10/10 — Ready for Coding
Solution ✓
Console Project ✓
.NET 10 Target ✓
CSharpFundamental.slnx ကို Visual Studio နဲ့ ဖွင့်ပါ။
NEXT: Chapter 03B — Write & Run C# Code

## 3.16 TikTok Photo Slide — Part B

### 01/10 — Cover
C# FUNDAMENTALS · CHAPTER 03B
Hello, C#!
ပထမဆုံး C# Program ကို ရေးပြီး Run ကြမယ်။

### 02/10 — Open Program.cs
Visual Studio မှာ Solution Explorer ကို ကြည့်ပါ။
CSharpFundamental.Console → Program.cs
Visual: actual Solution Explorer screenshot.

### 03/10 — Write Code
Program.cs ထဲက စာအားလုံး အစားထိုးပါ။
```csharp
Console.WriteLine("Hello, C#!");
```
Ctrl + S ဖြင့် Save ပါ။

### 04/10 — Understand Code
Console — Class
WriteLine — စာသားထုတ်တဲ့ Method
"Hello, C#!" — String
; — Statement အဆုံး
စာလုံးအကြီးအသေး မှန်ပါစေ။

### 05/10 — Build
Root folder မှ Run ပါ။
```powershell
dotnet build CSharpFundamental.slnx
```
Expected: Build succeeded.
Build က Code ကို compile လုပ်ပါတယ်။

### 06/10 — Run
```powershell
dotnet run `
  --project src/CSharpFundamental.Console
```
Expected output:
Hello, C#!
Visual Studio: Ctrl + F5 ဖြင့်လည်း Run နိုင်သည်။

### 07/10 — Add More Lines
Program.cs အားလုံးကို အစားထိုးပါ။
```csharp
Console.WriteLine("Hello, C#!");
Console.WriteLine("Welcome to AetherCode Academy.");
Console.WriteLine("Learn. Build. Engineer.");
```
Save ပြီး Slide 06 က Run command ကို ပြန်သုံးပါ။

### 08/10 — Verify Output
```text
Hello, C#!
Welcome to AetherCode Academy.
Learn. Build. Engineer.
```
Expected output သုံးကြောင်း။ ကိုယ့် Terminal နဲ့ တိုက်စစ်ပါ။
Top-level statements မှာ Main ကို compiler က စီစဉ်ပေးတယ်။

### 09/10 — Fix Your First Error
အောက်ပါမှားနေတဲ့ Code ကို သီးခြားစမ်းပါ။
```csharp
Console.WriteLine("Hello")
```
Build လုပ်ကြည့်ပါ။ Semicolon ပျောက်နေပါတယ်။
```csharp
Console.WriteLine("Hello");
```
ပြင်ပြီး ပြန် Build ပါ။ ပြီးရင် Slide 07 code ပြန်ထားပါ။

### 10/10 — Try It Yourself
ကိုယ့်နာမည်နဲ့ မြို့အမည်ကို Console မှာ နှစ်ကြောင်း ထုတ်ပါ။
Save → Build → Run → Check
NEXT: Chapter 04 — Variables & Data Types
Full lesson / source code: GitHub

## 3.17 TikTok Captions

### Part A
C# Fundamentals — Chapter 03A 💻

.NET 10 နဲ့ ပထမဆုံး Console Project ကို တည်ဆောက်ကြမယ်။ Solution၊ Project နဲ့ Program.cs တို့ကို အခြေခံကနေ လေ့လာပြီး Slide အတိုင်း လက်တွေ့လိုက်လုပ်ပါ။

အခမဲ့ သင်ခန်းစာ:
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/03-Chapter%203.md

#AetherCodeAcademy #CSharp #DotNET #VisualStudio #MyanmarDeveloper

### Part B
C# Fundamentals — Chapter 03B 💻

ပထမဆုံး C# Code ကို ကိုယ်တိုင်ရေးပြီး Build / Run လုပ်ကြမယ်။ Hello World ကနေ Error တစ်ခုကို ကိုယ်တိုင်ပြင်တဲ့အထိ Slide အတိုင်း လိုက်လုပ်ပါ။

အခမဲ့ သင်ခန်းစာနှင့် Source Code:
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/03-Chapter%203.md

#AetherCodeAcademy #CSharp #DotNET #LearnProgramming #MyanmarDeveloper

---

[သင်ရိုးစာရင်းသို့ ပြန်ရန်](./00-Tableof_Contents.md)

Next — Chapter 4: Variables၊ Constants နှင့် Data Types

**AetherCode Academy — Learn. Build. Engineer.**
