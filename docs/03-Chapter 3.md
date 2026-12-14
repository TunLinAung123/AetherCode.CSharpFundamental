# Chapter 3 — ပထမဆုံး Console Application တည်ဆောက်ခြင်း

**AetherCode Academy — C# Fundamentals**

[သင်ရိုးစာရင်း](./00-Tableof_Contents.md) | [Chapter 2](./02-Chapter%202.md)

## 3.1 အခန်းမိတ်ဆက်

Chapter 2 တွင် ပြင်ဆင်ခဲ့သော .NET 10 SDK၊ Visual Studio နှင့် Course Root Folder ကို အသုံးပြုပြီး ပထမဆုံး Console Application တည်ဆောက်မည်။ Console Application သည် Terminal မှတစ်ဆင့် စာသားများကို ပြသနိုင်ပြီး နောက်ပိုင်းတွင် အသုံးပြုသူ၏ Input ကိုလည်း လက်ခံနိုင်သည်။

## 3.2 Learning Objectives

- Solution၊ Project နှင့် Source Code တို့၏ တာဝန်ကို ခွဲခြားနိုင်ရန်။
- Visual Studio GUI ဖြင့် Solution နှင့် Console Project တည်ဆောက်နိုင်ရန်။
- .slnx၊ .csproj၊ Program.cs နှင့် global.json တို့ကို နားလည်ရန်။
- Top-level Statements နှင့် Main Method တို့ကို ခွဲခြားနိုင်ရန်။
- Code ရေးသားပြီး Build၊ Run နှင့် Expected Output စစ်ဆေးနိုင်ရန်။

## 3.3 Solution နှင့် Project

| အစိတ်အပိုင်း | တာဝန် |
| --- | --- |
| Solution | Project တစ်ခု သို့မဟုတ် အများအပြားကို စုစည်းစီမံခြင်း |
| Project | Source Files၊ Dependencies၊ Target Framework နှင့် Build Settings စီမံခြင်း |
| Source Code | Application Logic ရေးသားခြင်း |

Course reference သည် .slnx XML-based solution နှင့် AuthCourse ပုံစံ src/ structure ကို အသုံးပြုသည်။ Visual Studio setting အလိုက် .sln ဖိုင် ရနိုင်ပြီး အောက်တွင် နှစ်မျိုးလုံးကို ဖွင့်နိုင်ပုံ ရှင်းပြထားသည်။

## 3.4 Part A — Visual Studio GUI ဖြင့် Solution နှင့် Project တည်ဆောက်ခြင်း

### Step 1 — Workspace စစ်ပါ

Chapter 2 တွင် ဖန်တီးထားသော AetherCode.CSharpFundamental folder နှင့် src/ folder ရှိကြောင်း File Explorer ဖြင့် စစ်ပါ။ Reference ZIP ကို Extract လုပ်ပြီး Solution ရှိသူများသည် ထပ်မဖန်တီးဘဲ .slnx ကို ဖွင့်၍ Section 3.7 သို့ ဆက်နိုင်သည်။ ကိုယ်တိုင် ဖန်တီးလေ့ကျင့်လိုသူများသည် အောက်ပါအတိုင်း ဆောင်ရွက်ပါ။

### Step 2 — Blank Solution ဖန်တီးပါ

Visual Studio → Create a new project → Search: Blank Solution → Next.
Solution name: CSharpFundamental.
Location: Chapter 2 မှ workspace ကို ရွေးပါ။ Visual Studio က solution name ဖြင့် subfolder ထပ်ဖန်တီးနိုင်သည်။ Create ပြီး File Explorer မှ .slnx သို့မဟုတ် .sln ရှိသည့် actual solution root ကို စစ်ပါ။ Solution root မှာ global.json နှင့် src/ ရှိရမည်။ မရှိပါက Chapter 2 အတိုင်း global.json ကို copy/save လုပ်၍ src folder ဖန်တီးပါ။ Workspace နှင့် solution root တူရန် မဖြစ်မနေ မလိုပါ။

Solution format ကို .sln ရရှိလျှင်လည်း လေ့ကျင့်နိုင်သည်။ Visual Studio တွင် SLNX ပြောင်းရန် command/menu ရှိသည့် version များ၌ Solution node ၏ context menu မှ သက်ဆိုင်ရာ Save/Migrate as SLNX ကို ရွေးနိုင်သည်။ Course repository တွင် .slnx ကို သီးခြားထားရှိပြီး beginner အနေဖြင့် format ပြောင်းရန် မလိုအပ်ပါ။

### Step 3 — Console Project ထည့်ပါ

Solution Explorer → Solution node ကို Right-click → Add → New Project.
Search: Console App. C# အမျိုးအစားနှင့် modern .NET template ကို ရွေးပါ။ Console App (.NET Framework) ကို မရွေးပါနှင့်။
Next → Project name: CSharpFundamental.Console.
Location: actual solution root ထဲက src folder ကို Browse ဖြင့် ရွေးပါ။
Next → Framework: .NET 10.0 (Long Term Support).
Do not use top-level statements အမှန်ခြစ် မထားပါနှင့်။ Create ကိုနှိပ်ပါ။

### Step 4 — Solution Folder (Optional)

Solution Explorer မှာ project ပေါ်လာမည်။ Reference နှင့်တူစေရန် Solution node → Add → New Solution Folder → src ဟု အမည်ပေးပြီး project node ကို src solution folder ထဲ drag လုပ်နိုင်သည်။ Solution Folder သည် IDE အတွင်း အုပ်စုဖွဲ့ရန်ဖြစ်ပြီး disk ရှိ project folder ကို မရွှေ့ပေးပါ။ Disk path ကို Step 3 မှာ သတ်မှတ်ထားရမည်။

### Step 5 — Project စစ်ဆေးပါ

Solution Explorer မှ project ကို Right-click → Edit Project File ဖြင့် TargetFramework သည် net10.0 ဖြစ်ကြောင်း စစ်ပါ။ File Explorer မှ actual root/src/CSharpFundamental.Console/Program.cs ရှိကြောင်း စစ်ပါ။ Project တစ်ခုသာ ရှိပါက startup project အဖြစ် အလိုအလျောက် ရွေးထားနိုင်သည်။ မဟုတ်ပါက project ကို Right-click → Set as Startup Project. File → Save All လုပ်ပါ။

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

Visual Studio menu → Build → Build Solution ကို ရွေးပါ။ View → Output (Show output from: Build) နှင့် Error List မှ ရလဒ်ကို စစ်ပါ။

Build သည် source code ကို compile လုပ်ပြီး application artifacts ထုတ်ပေးသည်။ Syntax မှားပါက compiler diagnostics ပြမည်။ Restore လိုအပ်လျှင် ပုံမှန်အားဖြင့် အလိုအလျောက် ဆောင်ရွက်ပေးသည်။

Expected: Build succeeded (0 Error(s)).

### Step 4 — Run

Visual Studio → Debug → Start Without Debugging (Ctrl + F5) ကို ရွေးပါ။ Toolbar ရှိ Start button (F5) ဖြင့်လည်း Debug mode မှာ Run နိုင်သည်။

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

Save ပြီး Debug → Start Without Debugging ကို ပြန်ရွေးပါ။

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

Build သည် Code ကို စစ်ဆေးပြီး executable artifacts ထုတ်ပေးခြင်း၊ Run သည် Application ကို အလုပ်လုပ်စေခြင်း ဖြစ်သည်။ Visual Studio မှ Run လုပ်ရာတွင် လိုအပ်ပါက build ပြုလုပ်ပေးသည်။ Build အောင်မြင်ခြင်းတစ်ခုတည်းဖြင့် Business Logic မှန်ကန်မှုကို အာမခံမပေးနိုင်ပါ။

## 3.10 Common Mistakes

| ပြဿနာ | ဖြေရှင်းနည်း |
| --- | --- |
| SDK not found | Chapter 2 အတိုင်း SDK 10 နှင့် global.json စစ်ပါ |
| Project already exists | အသစ်ထပ်ဖန်တီးမည့်အစား ရှိပြီးသားဖိုင်ကို ဖွင့်ပါ |
| CS1002 ; expected | Statement အဆုံး semicolon ထည့်ပါ |
| CS0103 name does not exist | Console စာလုံးအကြီးအသေးနှင့် အမည်စစ်ပါ |
| Start မရ / Project မမှန် | Solution Explorer တွင် Console project ကို Set as Startup Project လုပ်ပါ |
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

Verification note: Visual Studio GUI လမ်းညွှန်နှင့် C# syntax ကို Microsoft Learn နှင့် စစ်ဆေးထားသည်။ Windows Visual Studio ကို ကိုယ်တိုင်ဖွင့်၍ Build/Run မစမ်းသပ်ထားပါ။ Output များသည် expected output ဖြစ်ပြီး screenshot များကို လက်တွေ့စက်မှ ယူရန် လိုသည်။

### Optional CLI Reference — လိုက်လုပ်ရန် မလိုပါ

အောက်ပါ commands သည် GUI workflow နှင့် သီးခြား alternative ဖြစ်သည်။ Project ရှိပြီးသားဆို creation commands မသုံးပါနှင့်။

```powershell
dotnet new sln -n CSharpFundamental
dotnet new console -n CSharpFundamental.Console -o src/CSharpFundamental.Console -f net10.0
dotnet sln CSharpFundamental.slnx add src/CSharpFundamental.Console
dotnet build CSharpFundamental.slnx
dotnet run --project src/CSharpFundamental.Console
```

## 3.14 Official References

- [Create a .NET console application in Visual Studio](https://learn.microsoft.com/dotnet/core/tutorials/with-visual-studio)
- [Visual Studio projects and solutions](https://learn.microsoft.com/visualstudio/get-started/tutorial-projects-solutions)
- [Create a new project](https://learn.microsoft.com/visualstudio/ide/create-new-project)

- [dotnet new templates](https://learn.microsoft.com/dotnet/core/tools/dotnet-new-sdk-templates)
- [dotnet sln](https://learn.microsoft.com/dotnet/core/tools/dotnet-sln)
- [SLNX default in .NET 10](https://learn.microsoft.com/dotnet/core/compatibility/sdk/10.0/dotnet-new-sln-slnx-default)
- [C# program structure](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/)
- [Top-level statements](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/top-level-statements)
- [dotnet build](https://learn.microsoft.com/dotnet/core/tools/dotnet-build)
- [dotnet run](https://learn.microsoft.com/dotnet/core/tools/dotnet-run)

---

## 3.15 TikTok Photo Slide — Part A

Design: 1080 × 1920, navy/cyan, AetherCode logo, Chapter 03A, 10 slides. Actual Visual Studio screenshots ကို crop လုပ်၍ click လုပ်ရမည့် UI ကို highlight ပါ။ Code ကို editable text ဖြင့် ရေးပါ။

### 01/10 — Cover
C# FUNDAMENTALS · CHAPTER 03A
Your First Console Application
Visual Studio နဲ့ Project ဆောက်ကြမယ်။

### 02/10 — Open Visual Studio
Create a new project ကို နှိပ်ပါ။
Visual: actual start window.

### 03/10 — Blank Solution
Search: Blank Solution → Next.
Visual: template selection.

### 04/10 — Configure Solution
Name: CSharpFundamental.
Location: Chapter 2 workspace.
Create ကိုနှိပ်ပါ။
Visual: configure dialog.

### 05/10 — Check Actual Root
File Explorer မှ solution file ရှိရာ root ကို စစ်ပါ။
global.json နဲ့ src/ ကို actual solution root မှာ ထားပါ။
Visual: actual folder tree.

### 06/10 — Add Console Project
Solution Explorer → Solution node Right-click → Add → New Project.
Search: Console App (C#).
.NET Framework template မရွေးပါနဲ့။
Visual: context menu + template.

### 07/10 — Configure Project
Project name: CSharpFundamental.Console.
Location: solution root ထဲက src/.
Next.
Visual: configure dialog.

### 08/10 — Select Framework
Framework: .NET 10.0 (Long Term Support).
Do not use top-level statements ကို အမှန်မခြစ်ပါနဲ့။
Create.
Visual: additional information screen.

### 09/10 — Verify Project
Solution Explorer → Console project → Program.cs.
Right-click project → Edit Project File.
```xml
<TargetFramework>net10.0</TargetFramework>
```
Visual: project tree, code inset.

### 10/10 — Ready to Code
Solution ✓
Console Project ✓
.NET 10 ✓
Program.cs ✓
NEXT: 03B — Write & Run C# Code
Reference ZIP ရှိသူများသည် project ထပ်မဆောက်ဘဲ .slnx ဖွင့်နိုင်ပါသည်။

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
Visual Studio → Build → Build Solution.
View → Output → Build.
Expected: Build succeeded.
Visual: actual Build menu / Output.

### 06/10 — Run
Debug → Start Without Debugging (Ctrl + F5).
Expected output: Hello, C#!
Visual: actual Debug menu + console output.

### 07/10 — Add More Lines
Program.cs အားလုံးကို အစားထိုးပါ။
```csharp
Console.WriteLine("Hello, C#!");
Console.WriteLine("Welcome to AetherCode Academy.");
Console.WriteLine("Learn. Build. Engineer.");
```
Save ပြီး Slide 06 က Debug → Start Without Debugging ကို ပြန်ရွေးပါ။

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
Build → Build Solution လုပ်ကြည့်ပါ။ Error List မှာ semicolon ပျောက်နေကြောင်း စစ်ပါ။
```csharp
Console.WriteLine("Hello");
```
ပြင်ပြီး ပြန် Build ပါ။ ပြီးရင် Slide 07 code ပြန်ထားပါ။

### 10/10 — Try It Yourself
ကိုယ့်နာမည်နဲ့ မြို့အမည်ကို Console မှာ နှစ်ကြောင်း ထုတ်ပါ။
Save → Build Solution → Start Without Debugging → Check
NEXT: Chapter 04 — Variables & Data Types
Full lesson / source code: GitHub

## 3.17 TikTok Captions

### Part A
C# Fundamentals — Chapter 03A 💻

Visual Studio GUI နဲ့ .NET 10 Console Project ကို တည်ဆောက်ကြမယ်။ Command မရိုက်ဘဲ Slide ထဲက Menu / Button အတိုင်း လက်တွေ့လိုက်လုပ်ပါ။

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
