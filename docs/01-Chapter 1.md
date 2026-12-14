# Chapter 1 — Programming၊ C# နှင့် .NET မိတ်ဆက်

**AetherCode Academy — C# Fundamentals**

[သင်ရိုးစာရင်း](./00-Tableof_Contents.md)

## 1.1 အခန်းမိတ်ဆက်

Calculator၊ ဖုန်း Application၊ စာရင်းကိုင် Software နှင့် Website တို့သည် အသုံးပြုသူပေးလိုက်သည့် အချက်အလက်များကို သတ်မှတ်ထားသော စည်းမျဉ်းများအတိုင်း ကိုင်တွယ်ပြီး ရလဒ်ထုတ်ပေးကြသည်။ ဒီအခန်းမှာ ကွန်ပျူတာကို အလုပ်တစ်ခု လုပ်ဆောင်စေရန် ဘယ်လိုစဉ်းစားရသလဲဆိုတာမှ စပြီး C# နှင့် .NET တို့၏ တာဝန်ကို လေ့လာမည်။

Programming အတွေ့အကြုံ မလိုအပ်ပါ။ ယနေ့အတွက် စာရွက်နှင့် ဘောပင် သို့မဟုတ် ဖုန်း Calculator ဖြင့် လေ့ကျင့်နိုင်သည်။ Software တပ်ဆင်ခြင်းကို Chapter 2 တွင် လုပ်မည်။

## 1.2 Learning Objectives

- Programming၊ Program နှင့် Algorithm တို့ကို ခွဲခြားနားလည်ရန်။
- Input၊ Process၊ Output သဘောတရားဖြင့် ပြဿနာတစ်ခုကို ဖြေရှင်းနိုင်ရန်။
- C# Language နှင့် .NET Platform တို့၏ တာဝန်ကို ခွဲခြားနိုင်ရန်။
- Source Code၊ Compiler၊ CLR၊ SDK နှင့် Runtime တို့ကို အခြေခံနားလည်ရန်။
- AuthCourse တွင် အသုံးချမည့် User Management Logic အတွက် အခြေခံတည်ဆောက်ရန်။

## 1.3 Programming ဆိုတာဘာလဲ

Programming ဆိုသည်မှာ ပြဿနာတစ်ခုကို ဖြေရှင်းရန် သို့မဟုတ် လုပ်ငန်းတစ်ခုကို အလိုအလျောက် ဆောင်ရွက်ရန် လိုအပ်သော ညွှန်ကြားချက်များကို စီစဉ်ရေးသားပြီး စမ်းသပ်ပြုပြင်သည့် လုပ်ငန်းစဉ်ဖြစ်သည်။ Program ဆိုသည်မှာ ကွန်ပျူတာက လုပ်ဆောင်နိုင်သော ညွှန်ကြားချက်များဖြင့် ဖွဲ့စည်းထားသည့် အစီအစဉ်ဖြစ်သည်။

ဥပမာ — ဆိုင်တစ်ဆိုင်တွင် ပစ္စည်းတစ်ခု၏ ဈေးနှုန်းနှင့် အရေအတွက်ကို ထည့်သွင်းလိုက်လျှင် စုစုပေါင်းကျသင့်ငွေကို အလိုအလျောက်တွက်ပေးသော Program တစ်ခု လိုအပ်သည်။ Programmer သည် ရလဒ်တစ်ခုကိုသာ ရေးထည့်ခြင်းမဟုတ်ဘဲ ဈေးနှုန်းနှင့် အရေအတွက် ပြောင်းလဲသော်လည်း မှန်ကန်စွာ တွက်ချက်နိုင်သည့် စည်းမျဉ်းကို ရေးသားရသည်။

## 1.4 Input၊ Process နှင့် Output

| အဆင့် | တာဝန် | ဥပမာ |
| --- | --- | --- |
| Input | လိုအပ်သော Data ကို ရယူခြင်း | Unit price = 1,500၊ Quantity = 3 |
| Process | သတ်မှတ်ထားသော Logic ဖြင့် တွက်ချက်ခြင်း | 1,500 × 3 |
| Output | ရရှိလာသော ရလဒ် | 4,500 MMK |

```text
Input
  ↓
Process
  ↓
Output
```

ဤပုံစံသည် ရိုးရှင်းသော Program များကို နားလည်ရန် အသုံးဝင်သည့် Model ဖြစ်သည်။ ပိုမိုရှုပ်ထွေးသော Application များတွင် Data သိမ်းဆည်းခြင်း၊ ထပ်ခါထပ်ခါ လုပ်ဆောင်ခြင်း၊ Network ဆက်သွယ်ခြင်းနှင့် အမှားကိုင်တွယ်ခြင်းတို့လည်း ပါဝင်နိုင်သည်။

## 1.5 Algorithm ဆိုတာဘာလဲ

Algorithm ဆိုသည်မှာ သတ်မှတ်ထားသော ပြဿနာတစ်ခုကို ဖြေရှင်းရန် တိကျစွာ စီစဉ်ထားသည့် အဆင့်များဖြစ်သည်။ Programming Language တစ်ခုဖြင့် မရေးမီ သာမန်စာသား သို့မဟုတ် Pseudocode ဖြင့် စီစဉ်နိုင်သည်။

စုစုပေါင်းကျသင့်ငွေ တွက်ချက်မည့် Algorithm —

1. ပစ္စည်းတစ်ခု၏ ဈေးနှုန်းကို ရယူပါ။
2. ဝယ်ယူမည့် အရေအတွက်ကို ရယူပါ။
3. ဈေးနှုန်းနှင့် အရေအတွက်ကို မြှောက်ပါ။
4. ရရှိသော ရလဒ်ကို ပြသပါ။

Pseudocode —

```text
START
  INPUT unitPrice
  INPUT quantity
  total = unitPrice * quantity
  OUTPUT total
END
```

Pseudocode သည် Logic ကို စီစဉ်ဖော်ပြရန် အသုံးပြုသော လူဖတ်နိုင်သည့် စာသားပုံစံဖြစ်ပြီး အထက်ပါစာသားကို C# Compiler ဖြင့် တိုက်ရိုက် Run၍ မရပါ။

## 1.6 C# ဆိုတာဘာလဲ

C# (C Sharp) သည် .NET နှင့် အဓိကတွဲဖက်အသုံးပြုသော General-purpose၊ statically typed Programming Language တစ်ခုဖြစ်သည်။ Data နှင့် Logic ကို ဘယ်လိုရေးရမည်ဆိုသည့် Syntax နှင့် Language Rules များ ပါဝင်သည်။

| Application | နည်းပညာဥပမာ |
| --- | --- |
| Console Application | .NET Console |
| Web API | ASP.NET Core |
| Windows Desktop | Windows Forms၊ WPF |
| Mobile / Cross-platform | .NET MAUI |
| Cloud / Background Services | .NET Worker Services |

ဒီ Course မှာ C# Language ကို Console Application ဖြင့် အခြေခံလေ့လာပြီး AuthCourse တွင် ASP.NET Core Web API အဖြစ် ဆက်လက်အသုံးချမည်။

## 1.7 .NET ဆိုတာဘာလဲ

.NET သည် Application တည်ဆောက်ခြင်းနှင့် Run လုပ်ခြင်းတို့အတွက် လိုအပ်သော Runtime၊ Libraries နှင့် Development Tools တို့ပါဝင်သည့် Development Platform ဖြစ်သည်။

| အစိတ်အပိုင်း | တာဝန် |
| --- | --- |
| C# | Program Logic ရေးသားရန် Language |
| .NET Libraries | စာသား၊ Collection၊ File၊ Network စသည်တို့ ကိုင်တွယ်ရန် အသင့်သုံး API များ |
| .NET Runtime | Application ကို အလုပ်လုပ်စေရန် Execution Environment |
| .NET SDK | Application ဖန်တီး၊ Build၊ Test၊ Publish လုပ်ရန် Development Tools နှင့် လိုအပ်သည့် Runtime များ |

Visual Studio သည် Code ရေးသားခြင်း၊ Debugging နှင့် Project စီမံခြင်းတို့အတွက် IDE ဖြစ်ပြီး C# Language သို့မဟုတ် .NET Runtime နှင့် အတူတူမဟုတ်ပါ။

AuthCourse နှင့် တူညီစေရန် ဒီ Course တွင် .NET 10 နှင့် C# 14 ကို အသုံးပြုမည်။

## 1.8 Source Code မှ Application အလုပ်လုပ်သည်အထိ

ပုံမှန် .NET managed execution အတွက် ရိုးရှင်းစွာ ကြည့်လျှင် —

```text
C# Source Code (.cs)
        |
        v
C# Compiler
        |
        v
Assembly (IL + Metadata)
        |
        v
.NET Runtime (CLR / JIT)
        |
        v
Native Machine Code Execution
```

Source Code ဆိုသည်မှာ Developer ရေးသားထားသော C# စာသားဖြစ်သည်။ Compiler သည် Language Rules နှင့် Type Rules အပါအဝင် Code ကို စစ်ဆေးပြီး ပုံမှန်အားဖြင့် Intermediate Language (IL) နှင့် Metadata ပါဝင်သည့် Assembly ကို ထုတ်ပေးသည်။ CLR (Common Language Runtime) သည် managed code ကို အလုပ်လုပ်စေရန် အခြေခံ Execution Services များ ပံ့ပိုးပြီး ပုံမှန် JIT execution တွင် လိုအပ်သည့် IL ကို CPU အတွက် Native Machine Code အဖြစ် ပြောင်းပေးသည်။ Runtime သည် Memory Management နှင့် Exception Handling ကဲ့သို့သော ဝန်ဆောင်မှုများကိုလည်း ပံ့ပိုးသည်။

ဤပုံစံသည် ပုံမှန် JIT Execution ကို ရှင်းပြခြင်းဖြစ်သည်။ Native AOT ကဲ့သို့သော အခြား Compilation နည်းလမ်းများလည်း ရှိသည်။ ယခုအဆင့်တွင် အသေးစိတ် မလိုအပ်သေးပါ။

## 1.9 လက်တွေ့ဥပမာ — Algorithm ကို C# Code ပြောင်းကြည့်ခြင်း

အထက်ပါ Logic ကို C# ဖြင့် အောက်ပါအတိုင်း ရေးနိုင်သည်။

```csharp
int unitPrice = 1500;
int quantity = 3;

int total = unitPrice * quantity;

Console.WriteLine(total);
```

မျှော်မှန်းရလဒ် —

```text
4500
```

| Code | အလုပ်လုပ်ပုံ |
| --- | --- |
| `int unitPrice = 1500;` | ဈေးနှုန်းကို ကိန်းပြည့်အဖြစ် သိမ်းထားသည်။ |
| `int quantity = 3;` | အရေအတွက်ကို သိမ်းထားသည်။ |
| `int total = unitPrice * quantity;` | တန်ဖိုးနှစ်ခုကို မြှောက်ပြီး ရလဒ်သိမ်းသည်။ |
| `Console.WriteLine(total);` | ရလဒ်ကို Console တွင် ပြသသည်။ |

ဒီနမူနာမှာ Input ကို Code အတွင်း သတ်မှတ်ထားသည်။ User က Keyboard ဖြင့် Input ထည့်နိုင်သည့် Program ကို Chapter 7 တွင် လေ့လာမည်။ ယခု C# Syntax အားလုံးကို မှတ်သားရန် မလိုပါ။ Chapter 2 တွင် Environment ပြင်ဆင်ပြီး Chapter 3 မှစ၍ Visual Studio GUI ဖြင့် Project တည်ဆောက်ကာ Program.cs အတွင်း ကိုယ်တိုင်ရေး၍ Run လုပ်မည်။ CLI မသိလည်း လိုက်လုပ်နိုင်သည်။

**Verification note:** ဤအခန်းအတွက် ဥပမာကို C# syntax နှင့် arithmetic အရ ပြန်လည်စစ်ဆေးထားသော်လည်း .NET SDK ဖြင့် Build / Run မစမ်းသပ်ထားပါ။ ဤဥပမာသည် သတ်မှတ်ထားသော ကိန်းပြည့် MMK တန်ဖိုးများအတွက်သာ ဖြစ်သည်။ လက်တွေ့ငွေကြေးတွက်ချက်မှုအတွက် decimal၊ rounding၊ range နှင့် input validation တို့ကို သီးခြားစဉ်းစားရမည်။

## 1.10 AuthCourse နှင့် ဘယ်လိုဆက်စပ်သလဲ

နောက်ပိုင်း Authentication System တွင်လည်း Input → Process → Output ပုံစံဖြင့် စဉ်းစားနိုင်သည်။

| အဆင့် | Login ဥပမာ |
| --- | --- |
| Input | Username နှင့် Password |
| Process | Account စစ်ဆေးခြင်း၊ Password Hash Verify လုပ်ခြင်း၊ Account Status စစ်ဆေးခြင်း |
| Output | သင့်လျော်သော Success သို့မဟုတ် Failure Response |

Login သည် ပိုမိုရှုပ်ထွေးပြီး Security Rules လိုအပ်သော Application Logic ဖြစ်သည်။ ယခုအခန်းတွင် Login System အမှန်တကယ် မတည်ဆောက်သေးပါ။

## 1.11 Best Practices နှင့် Common Mistakes

- Code မရေးမီ Input၊ Process၊ Output ကို ခွဲခြားပါ။
- ရလဒ်တစ်ခုကို Code တွင် တိုက်ရိုက်ရေးထားခြင်းထက် ပြန်လည်အသုံးချနိုင်သော Logic ကို စဉ်းစားပါ။
- Pseudocode ကို C# Code အဖြစ် မရောထွေးပါနှင့်။
- C#၊ .NET၊ Visual Studio ကို တူညီသောအရာများဟု မမှတ်ယူပါနှင့်။
- အမှားမပြသော Program ဖြစ်ရုံနှင့် Logic မှန်ကန်ပြီဟု မယူဆပါနှင့်။ မျှော်မှန်းရလဒ်နှင့် တိုက်ဆိုင်စစ်ဆေးပါ။

## 1.12 Practical Exercises

### Exercise 1 — စုစုပေါင်းဈေးနှုန်း တွက်ချက်ခြင်း

ပစ္စည်းဈေးနှုန်း 2,500 MMK၊ အရေအတွက် 4 ဖြစ်လျှင် Input၊ Process၊ Output ကို ခွဲရေးပါ။ Pseudocode ဖြင့် ဖြေရှင်းပြီး Calculator ဖြင့် ရလဒ်စစ်ပါ။

### Exercise 2 — Discount တွက်ချက်ခြင်း

ပစ္စည်းစုစုပေါင်းဈေး 20,000 MMK ဖြစ်ပြီး 10% Discount ရရှိမည်ဆိုပါက နောက်ဆုံးပေးရမည့်ငွေကို တွက်မည့် Algorithm ကို စာရွက်ပေါ် ရေးပါ။

### Exercise 3 — Concept Check

C#၊ .NET SDK၊ Runtime နှင့် Visual Studio တို့၏ တာဝန်ကို ကိုယ့်စကားဖြင့် တစ်ကြောင်းစီ ရှင်းပြပါ။

### Self-check — မိမိအဖြေကို စစ်ဆေးရန်

<details>
<summary>Exercise 1 နှင့် 2 အဖြေကြည့်ရန်</summary>

Exercise 1: Input = 2500, 4; Process = 2500 × 4; Output = 10000 MMK.

Exercise 2: Discount amount = 20000 × 10 / 100 = 2000 MMK; Final amount = 20000 − 2000 = 18000 MMK.

</details>

## 1.13 Chapter Summary

Programming သည် ပြဿနာဖြေရှင်းသည့် လုပ်ငန်းစဉ်ဖြစ်ပြီး Algorithm က လုပ်ဆောင်ရမည့် အဆင့်များကို သတ်မှတ်ပေးသည်။ C# ဖြင့် Logic ကို ရေးသားကာ .NET Platform ၏ Libraries၊ Runtime နှင့် SDK ကို အသုံးပြု၍ Application များ တည်ဆောက်နိုင်သည်။

### Completion Checklist

- [ ] Programming နှင့် Algorithm ကွာခြားချက်ကို ရှင်းပြနိုင်သည်။
- [ ] Input၊ Process၊ Output ကို ခွဲခြားနိုင်သည်။
- [ ] Pseudocode ဖြင့် ရိုးရှင်းသော Algorithm တစ်ခု ရေးနိုင်သည်။
- [ ] C#၊ .NET၊ SDK၊ Runtime၊ IDE တို့ကို ခွဲခြားနိုင်သည်။
- [ ] Exercise 1 နှင့် 2 ကို ကိုယ်တိုင်တွက်ချက်ပြီး စစ်ဆေးနိုင်သည်။

## 1.14 Official References

- [Microsoft Learn — A tour of C#](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/overview)
- [Microsoft Learn — Introduction to .NET](https://learn.microsoft.com/en-us/dotnet/core/introduction)
- [Microsoft Learn — .NET SDK overview](https://learn.microsoft.com/dotnet/core/sdk)
- [Microsoft Learn — C# program structure](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/)

---

## 1.15 TikTok Photo Slide Content

**Format:** 9:16, 1080 × 1920 px; Deep Navy / Cyan; AetherCode logo; Chapter 01; 10 slides. စာသားနှင့် Code ကို Editable Text ဖြင့် ထည့်ပါ။ အောက်ပါ စာသားသည် Slide ပေါ်တွင် တိုက်ရိုက်သုံးရန်ဖြစ်ပြီး Visual Direction သည် Design ပြုလုပ်သူအတွက်သာ ဖြစ်သည်။

### Slide 01/10 — Cover

**C# FUNDAMENTALS**

**CHAPTER 01**

Programming ဆိုတာဘာလဲ?

C# နဲ့ .NET ကို အခြေခံကနေ လေ့လာကြမယ်။

Programming အတွေ့အကြုံ မလိုပါ။

Visual: Chapter number ကို အကြီးထားပြီး Code brackets သေးသေးဖြင့် အလှဆင်ပါ။

### Slide 02/10 — Programming

**Programming = Problem Solving**

ကွန်ပျူတာကို အလုပ်တစ်ခု လုပ်ဆောင်စေဖို့ ညွှန်ကြားချက်တွေ စီစဉ်ရေးသားပြီး စမ်းသပ်တာကို Programming လို့ခေါ်ပါတယ်။

ဥပမာ — ပစ္စည်းဝယ်တဲ့အခါ ကျသင့်ငွေကို အလိုအလျောက် တွက်ပေးခြင်း။

Visual: Calculator → Result.

### Slide 03/10 — Input → Process → Output

**Program တစ်ခု ဘယ်လိုအလုပ်လုပ်လဲ?**

INPUT

ဈေးနှုန်း = 1,500 MMK

အရေအတွက် = 3

↓

PROCESS

1,500 × 3

↓

OUTPUT

4,500 MMK

Visual: Vertical three-step flow, large numbers.

### Slide 04/10 — Algorithm

**Code မရေးခင် Logic အရင်စဉ်းစားပါ**

1. ဈေးနှုန်းကို ရယူပါ။
2. အရေအတွက်ကို ရယူပါ။
3. တန်ဖိုးနှစ်ခုကို မြှောက်ပါ။
4. ရလဒ်ကို ပြပါ။

ဒီလို အဆင့်လိုက် ဖြေရှင်းတဲ့ နည်းလမ်းကို Algorithm လို့ ခေါ်ပါတယ်။

Visual: Four numbered steps.

### Slide 05/10 — Pseudocode

**Algorithm ကို စာသားနဲ့ ရေးကြည့်မယ်**

```text
START
  INPUT unitPrice
  INPUT quantity
  total = unitPrice * quantity
  OUTPUT total
END
```

စာရွက်ပေါ်မှာ လိုက်ရေးကြည့်ပါ။

Pseudocode ကို C# အဖြစ် တိုက်ရိုက် Run လို့မရပါ။

Visual: Dark code panel.

### Slide 06/10 — C# vs .NET

**C# နဲ့ .NET မတူပါ**

C# — Code ရေးသားတဲ့ Programming Language။

.NET — Application တည်ဆောက်ပြီး Run လုပ်နိုင်တဲ့ Platform။

SDK — Developer အတွက် Build / Test Tools။

Runtime — Application အလုပ်လုပ်စေတဲ့ Environment။

Visual: Four short blocks. Visual Studio is introduced on next slide.

### Slide 07/10 — Code ဘယ်လို Run လဲ?

**Source Code → Running App**

C# Source Code (.cs)

↓

Compiler

↓

IL + Metadata

↓

.NET Runtime / JIT

↓

Machine Code Execution

Visual Studio က Code ရေးဖို့သုံးတဲ့ IDE ဖြစ်ပါတယ်။

Visual: Vertical flow. Typical managed/JIT path only.

### Slide 08/10 — First C# Code (Preview)

**အပေါ်က Logic ကို C# နဲ့ရေးရင်**

```csharp
int unitPrice = 1500;
int quantity = 3;

int total = unitPrice * quantity;

Console.WriteLine(total);
```

Expected output: `4500`

အခု Syntax မှတ်ဖို့ မလိုသေးပါ။

Chapter 3 မှာ Visual Studio နဲ့ Program.cs ထဲ လိုက်ရေးပြီး Run မယ်။

Visual: Code as selectable text in design editor. Do not simulate a verified terminal run.

### Slide 09/10 — Try It Yourself

**စာရွက်ပေါ် လိုက်လုပ်ကြည့်ပါ**

ဈေးနှုန်း = 2,500 MMK

အရေအတွက် = 4

Input / Process / Output ကို ခွဲရေးပါ။

စုစုပေါင်း ကျသင့်ငွေ ဘယ်လောက်လဲ?

Calculator နဲ့ စစ်ဆေးပါ။

Visual: Empty result box with question mark.

### Slide 10/10 — Check & Next

**အဖြေစစ်ကြည့်ပါ**

2,500 × 4 = 10,000 MMK

ဒီနေ့ သင်ခဲ့တာ —

Programming • Algorithm • C# • .NET

**NEXT: Chapter 02**

Development Environment Setup

သင်ခန်းစာအပြည့်အစုံ — GitHub

Visual: Answer highlighted in cyan; chapter title and brand footer.

## 1.16 TikTok Caption

C# Fundamentals — Chapter 01 💻

Programming လုံးဝမသိသေးသူတွေအတွက် C# နဲ့ .NET ကို အခြေခံကနေ စတင်လေ့လာကြမယ်။

ဒီအခန်းမှာ Programming၊ Algorithm၊ Input → Process → Output နဲ့ C# / .NET ကွာခြားချက်ကို လေ့လာနိုင်ပါတယ်။ Slide တွေကို အစဉ်လိုက်ဖတ်ပြီး Exercise ကို ကိုယ်တိုင်လုပ်ကြည့်ပါ။

သင်ခန်းစာအပြည့်အစုံ (အခမဲ့):
https://github.com/TunLinAung123/AetherCode.CSharpFundamental/blob/main/docs/01-Chapter%201.md

#AetherCodeAcademy #CSharp #DotNET #LearnProgramming #MyanmarDeveloper

---

[သင်ရိုးစာရင်းသို့ ပြန်ရန်](./00-Tableof_Contents.md)

Next — Chapter 2: Development Environment ပြင်ဆင်ခြင်း

**AetherCode Academy — Learn. Build. Engineer.**
