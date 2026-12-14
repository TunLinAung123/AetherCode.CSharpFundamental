# C# Fundamentals — Table of Contents

AetherCode Academy ၏ C# Programming အခြေခံသင်ရိုးဖြစ်ပြီး Programming မလေ့လာဖူးသူများမှစ၍ ASP.NET Core Authentication & Authorization (AuthCourse) ကို ဆက်လက်လေ့လာနိုင်ရန် ရည်ရွယ်သည်။

## သင်ရိုးအချက်အလက်

- Language — Myanmar with English Technical Terminology
- Level — Absolute Beginner to Intermediate Foundation
- Technology — C# 14 / .NET 10 (net10.0)
- Development Tools — Visual Studio 2026 Community (GUI-first); .NET CLI (optional)
- Practical Application — Console Application
- Prerequisites — အခြေခံကွန်ပျူတာအသုံးပြုတတ်ရန်သာ လိုအပ်သည်။ Programming၊ SQL နှင့် Web API အတွေ့အကြုံ မလိုအပ်ပါ။
- Chapter စုစုပေါင်း — 40

## သင်ကြားမှုပုံစံ — GUI-first, Code-focused, CLI-optional

Visual Studio GUI ဖြင့် Project ဖန်တီးခြင်း၊ Source File ထည့်ခြင်း၊ Build၊ Run နှင့် Debug လုပ်ခြင်းကို အဓိက သင်ကြားမည်။ Console Application ကို C# Logic လေ့ကျင့်ရန် ဆက်သုံးမည်။ Console Output နှင့် CLI Command သည် မတူပါ။ CLI သို့မဟုတ် Git Clone မသိလည်း မူလသင်ခန်းစာအတိုင်း လိုက်လုပ်နိုင်သည်။ CLI command များကို optional မှတ်စုအဖြစ်သာ ထည့်မည်။ NuGet Package Manager၊ Project References၊ Test Explorer တို့ကိုလည်း GUI ဖြင့် ဦးစားပေးမည်။

## ဖတ်ရှုလေ့လာရန် လမ်းညွှန်

- Chapter များကို အပေါ်မှအောက်သို့ အစဉ်လိုက် ဖတ်ပြီး Code ကို ကိုယ်တိုင်ရေး၍ စမ်းသပ်ပါ။
- သဘောတရားကို အရင်နားလည်ပြီးမှ Modern C# Syntax နှင့် Application Design ကို အဆင့်ဆင့် လေ့လာပါ။
- Chapter တစ်ခုစီတွင် လက်တွေ့နမူနာ၊ Code Explanation၊ Common Mistakes၊ Exercises နှင့် References များ ပါဝင်မည်။
- **ဖတ်ရှုနိုင်ပြီ** ဟု ဖော်ပြထားသော Chapter များတွင် File Link ပါရှိမည်။ **စီစဉ်ထားဆဲ** ဟု ဖော်ပြထားသော Chapter များသည် သင်ခန်းစာဖိုင် မထည့်ရသေးခြင်းကို ဆိုလိုသည်။
- SQL၊ PostgreSQL၊ Dapper၊ HTTP၊ JWT၊ BCrypt၊ Docker နှင့် Git Labs များကို AuthCourse တွင် ဆက်လက်လေ့လာမည်။

## အပိုင်း ၁ — Programming နှင့် C# စတင်လေ့လာခြင်း

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 1 | [Programming၊ C# နှင့် .NET မိတ်ဆက်](./01-Chapter%201.md) | Algorithm၊ Source Code၊ Compiler၊ CLR၊ SDK နှင့် Runtime | ဖတ်ရှုနိုင်ပြီ |
| Chapter 2 | [Development Environment ပြင်ဆင်ခြင်း](./02-Chapter%202.md) | .NET 10 SDK၊ Visual Studio Installer၊ GUI Workspace၊ global.json (CLI optional) | ဖတ်ရှုနိုင်ပြီ |
| Chapter 3 | [ပထမဆုံး Console Application တည်ဆောက်ခြင်း](./03-Chapter%203.md) | Visual Studio GUI၊ Solution၊ Project၊ Program.cs၊ Main၊ Top-level Statements၊ Build / Run | ဖတ်ရှုနိုင်ပြီ |
| Chapter 4 | Variables၊ Constants နှင့် Data Types | int၊ long၊ decimal၊ double၊ bool၊ char၊ string၊ var၊ const | စီစဉ်ထားဆဲ |
| Chapter 5 | Operators နှင့် Expressions | Arithmetic၊ Comparison၊ Logical၊ Assignment၊ precedence၊ short-circuit | စီစဉ်ထားဆဲ |
| Chapter 6 | Strings နှင့် Text Processing | Interpolation၊ formatting၊ Trim၊ Split၊ string comparison၊ Unicode | စီစဉ်ထားဆဲ |
| Chapter 7 | Console Input / Output နှင့် Type Conversion | ReadLine၊ Parse၊ TryParse၊ casting၊ invalid input | စီစဉ်ထားဆဲ |

## အပိုင်း ၂ — Programming Logic နှင့် Data Collections

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 8 | Conditional Statements နှင့် Pattern Matching အခြေခံ | if / else၊ switch statement / expression၊ relational patterns | စီစဉ်ထားဆဲ |
| Chapter 9 | Loops နှင့် Iteration | for၊ while၊ do-while၊ foreach၊ break၊ continue | စီစဉ်ထားဆဲ |
| Chapter 10 | Methods နှင့် Parameters | return၊ void၊ scope၊ overloads၊ optional / named parameters၊ ref / out | စီစဉ်ထားဆဲ |
| Chapter 11 | Arrays နှင့် Indexing | Array၊ index၊ length၊ range၊ bounds | စီစဉ်ထားဆဲ |
| Chapter 12 | Collections — List၊ Dictionary နှင့် HashSet | CRUD၊ key lookup၊ duplicate prevention၊ collection ရွေးချယ်ပုံ | စီစဉ်ထားဆဲ |
| Chapter 13 | Debugging နှင့် Programming Errors | Compile-time / runtime / logic errors၊ breakpoint၊ step into / over၊ watch၊ call stack | စီစဉ်ထားဆဲ |

## အပိုင်း ၃ — Object-Oriented Programming (OOP)

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 14 | Classes နှင့် Objects | class၊ instance၊ fields၊ methods၊ new | စီစဉ်ထားဆဲ |
| Chapter 15 | Properties၊ Access Modifiers နှင့် Encapsulation | get / set / init၊ public / private / internal / protected၊ invariant | စီစဉ်ထားဆဲ |
| Chapter 16 | Constructors နှင့် Primary Constructors | Traditional / primary constructor၊ this၊ initialization | စီစဉ်ထားဆဲ |
| Chapter 17 | Value Types နှင့် Reference Types | struct၊ class၊ copying၊ equality၊ stack/heap အကြောင်း အခြေခံ၊ GC | စီစဉ်ထားဆဲ |
| Chapter 18 | Null နှင့် Nullable Types | Nullable value / reference types၊ ?၊ ??၊ ?.၊ null checks၊ ! | စီစဉ်ထားဆဲ |
| Chapter 19 | Static၊ const နှင့် readonly | Static members၊ static class၊ instance members၊ immutable fields | စီစဉ်ထားဆဲ |
| Chapter 20 | Enums နှင့် Application States | Role၊ Status၊ switch၊ enum validation | စီစဉ်ထားဆဲ |
| Chapter 21 | Records၊ Anonymous Types နှင့် Tuples | record class၊ value equality၊ with၊ deconstruction၊ DTO မိတ်ဆက် | စီစဉ်ထားဆဲ |
| Chapter 22 | Inheritance နှင့် Polymorphism | base၊ virtual၊ override၊ abstract၊ sealed၊ composition | စီစဉ်ထားဆဲ |
| Chapter 23 | Interfaces နှင့် Abstraction | Contract၊ implementation၊ interface vs abstract class၊ loose coupling | စီစဉ်ထားဆဲ |

## အပိုင်း ၄ — Modern C# နှင့် Data Processing

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 24 | Generics နှင့် Collection Interfaces | T၊ generic methods / classes၊ constraints၊ IEnumerable<T>၊ IReadOnlyList<T> | စီစဉ်ထားဆဲ |
| Chapter 25 | Delegates၊ Lambda Expressions နှင့် Events | Action၊ Func၊ Predicate၊ callbacks၊ events အခြေခံ | စီစဉ်ထားဆဲ |
| Chapter 26 | Extension Methods နှင့် LINQ | Where၊ Select၊ Any၊ All၊ OrderBy၊ FirstOrDefault၊ SingleOrDefault၊ ToList၊ deferred execution | စီစဉ်ထားဆဲ |
| Chapter 27 | Exception Handling | try / catch / finally၊ throw၊ custom exceptions၊ expected failures vs exceptions | စီစဉ်ထားဆဲ |
| Chapter 28 | Resource Management နှင့် Disposal | IDisposable၊ using statement / declaration၊ IAsyncDisposable၊ await using | စီစဉ်ထားဆဲ |
| Chapter 29 | Date၊ Time နှင့် Unique Identifiers | DateTimeOffset၊ UTC၊ DateOnly၊ TimeSpan၊ Guid၊ TimeProvider အခြေခံ | စီစဉ်ထားဆဲ |
| Chapter 30 | File I/O နှင့် JSON Serialization | File / Directory၊ Path၊ System.Text.Json၊ serialization / deserialization | စီစဉ်ထားဆဲ |

## အပိုင်း ၅ — Asynchronous Programming နှင့် .NET Project Structure

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 31 | Task နှင့် async / await | Sync vs async၊ Task<T>၊ I/O-bound vs CPU-bound၊ Task.WhenAll၊ .Result / .Wait() ရှောင်ခြင်း | စီစဉ်ထားဆဲ |
| Chapter 32 | CancellationToken နှင့် Async Error Handling | CancellationTokenSource၊ cooperative cancellation၊ timeout၊ token propagation | စီစဉ်ထားဆဲ |
| Chapter 33 | Namespaces၊ Class Libraries နှင့် NuGet | file-scoped namespace၊ using directives၊ .csproj၊ project references၊ NuGet packages | စီစဉ်ထားဆဲ |
| Chapter 34 | Attributes နှင့် Metadata | Attributes၊ built-in attributes၊ custom attribute မိတ်ဆက်၊ reflection အခြေခံ | စီစဉ်ထားဆဲ |

## အပိုင်း ၆ — Application Design နှင့် Practical Project

| အခန်း | သင်ခန်းစာ | အဓိကလေ့လာမည့်အကြောင်းအရာ | အခြေအနေ |
| --- | --- | --- | --- |
| Chapter 35 | Dependency Injection (DI) | Constructor injection၊ manual DI၊ Microsoft.Extensions.DependencyInjection၊ lifetimes နှင့် scopes | စီစဉ်ထားဆဲ |
| Chapter 36 | Models၊ DTOs၊ Validation နှင့် Result Types | Request / Response records၊ mapping၊ input rules၊ business rules၊ typed results (application-level) | စီစဉ်ထားဆဲ |
| Chapter 37 | Service နှင့် Repository Pattern | Separation of concerns၊ interface-based in-memory repository၊ dependency direction၊ composition root | စီစဉ်ထားဆဲ |
| Chapter 38 | Unit Testing အခြေခံ | xUnit၊ Arrange / Act / Assert၊ fake repository၊ edge cases၊ Visual Studio Test Explorer (CLI optional) | စီစဉ်ထားဆဲ |
| Chapter 39 | Final Project — User Management Console Application | Add / List / Search / Update / Deactivate users၊ enum states၊ validation၊ JSON data persistence၊ async၊ DI၊ unit tests | စီစဉ်ထားဆဲ |
| Chapter 40 | AuthCourse သို့ ကူးပြောင်းလေ့လာခြင်း | Console → Controller → Service → Repository၊ AuthCourse prerequisites၊ API code reading၊ readiness checklist | စီစဉ်ထားဆဲ |

## Final Project — User Management Console Application

User Management Application တစ်ခုကို Console UI ဖြင့် တည်ဆောက်၍ C# Fundamentals မှ လေ့လာထားသော Concepts များကို ပေါင်းစပ်အသုံးချမည်။ စတင်ရာတွင် In-memory Repository သုံးပြီး နောက်ပိုင်း JSON File Persistence သို့ တိုးချဲ့မည်။ Password၊ JWT နှင့် တကယ့် Authentication ကို ဤ Project တွင် မတည်ဆောက်ပါ။ စမ်းသပ်ရန် နမူနာ User Data များသာ အသုံးပြုမည်။

## AuthCourse နှင့် ချိတ်ဆက်လေ့လာခြင်း

| C# Fundamentals | AuthCourse တွင် အသုံးချမည့်နေရာ |
| --- | --- |
| Chapter 14–23၊ 34 — OOP၊ Records၊ Interfaces၊ Attributes | Chapter 6–7 — Controllers၊ DTOs၊ DI |
| Chapter 24–26 — Generics၊ Lambda၊ LINQ | Chapter 20–23 — Dapper Query Methods၊ Mapping |
| Chapter 27–28၊ 31–32 — Exceptions၊ Disposal၊ Async၊ Cancellation | Chapter 8၊ 18–27၊ 31 — Async၊ Data Access၊ Unit of Work၊ Exception Handling |
| Chapter 29–30 — UTC၊ GUID၊ JSON | Chapter 12၊ 28၊ 49–75 — Models၊ Tokens၊ Sessions၊ Expiry |
| Chapter 33၊ 35–38 — Projects၊ DI၊ Validation၊ Layers၊ Tests | Chapter 4–7၊ 24–34၊ 86–89 — API Structure၊ Services၊ Validation၊ Testing |
| Chapter 39–40 — Final Project နှင့် Readiness | AuthCourse Chapter 1 မှ အစဉ်လိုက် စတင်ရန် |

## TikTok Photo Slide — သင်ကြားမှုပုံစံ

ဤ Course ကို Video Tutorial မလိုအပ်ဘဲ TikTok Photo Slide များကို အစဉ်လိုက် Swipe လုပ်ရင်း ကိုယ်တိုင် Code ရေးနိုင်သော Step-by-Step Course အဖြစ်လည်း ပြင်ဆင်မည်။ GitHub Chapter သည် မူရင်းအပြည့်အစုံဖြစ်ပြီး Photo Slide သည် လက်တွေ့လိုက်လုပ်နိုင်သော သင်ခန်းစာဖြစ်မည်။ အတိုချုပ်ကြော်ညာသက်သက် မဟုတ်ပါ။

### Chapter တစ်ခုစီအတွက် ထုတ်ပေးမည့်အရာ

- GitHub Chapter — Theory၊ Runnable Examples၊ Code Explanation၊ Exercises၊ Expected Output၊ Common Mistakes၊ Official References။
- TikTok Photo Slide Script — Slide နံပါတ်၊ Slide ပေါ်တင်မည့် စာသား၊ Code / Command၊ Screenshot သို့မဟုတ် Visual လမ်းညွှန်၊ Expected Output။
- TikTok Caption — Chapter / Part နံပါတ်၊ သင်ယူရမည့်အကြောင်းအရာ၊ လေ့ကျင့်ခန်း၊ GitHub Chapter Link နှင့် သက်ဆိုင်ရာ Hashtags။
- Photo Slide Script နှင့် Caption ကို Chapter Markdown ဖိုင်၏ နောက်ဆုံးပိုင်းတွင် သီးခြား Heading ဖြင့် ထည့်မည်။ Folder အသစ်မဖန်တီးဘဲ AuthCourse ပုံစံကို ထိန်းထားမည်။

### Photo Slide တစ်စုံ၏ အခြေခံအစီအစဉ်

| Slide | သင်ကြားမည့်အကြောင်းအရာ |
| --- | --- |
| 01 | Cover / Lesson Title — Chapter၊ Part၊ သင်ယူရမည့်ရလဒ် |
| 02 | Concept — နားလည်လွယ်သော ရှင်းလင်းချက် |
| 03 | Setup — ဖွင့်ရမည့် Project၊ File၊ Menu နှင့် Button |
| 04–06 | Code Along — အဆင့်လိုက် Code ရေးခြင်း၊ Add / Replace / Create ဟု အတိအကျဖော်ပြခြင်း |
| 07 | Run & Verify — Run နည်း၊ မျှော်မှန်းရလဒ် |
| 08 | Common Mistake — ဖြစ်လေ့ရှိသော အမှားနှင့် ဖြေရှင်းနည်း |
| 09 | Try It Yourself — ကိုယ်တိုင် ပြောင်းရေးရမည့် Exercise |
| 10 | Recap / Next Lesson — အဖြေစစ်ရန် GitHub နှင့် နောက်သင်ခန်းစာ |

ဒီအစီအစဉ်သည် Template ဖြစ်ပြီး Slide အရေအတွက်ကို Chapter အလိုက် ပြောင်းလဲနိုင်သည်။ Theory-only Chapter တွင် Code ကို အတင်းမထည့်ဘဲ လက်တွေ့စဉ်းစားရမည့် ဥပမာနှင့် Exercise ထည့်မည်။ Practical Chapter တစ်ခုကို Post တစ်ခုထဲ အတင်းထည့်မည့်အစား Part A / B / C အဖြစ် ခွဲမည်။ Post တစ်ခုလျှင် ၆–၁၀ Slides ခန့်ကို Design Target အဖြစ်ထားမည် (Platform Limit ဟု မဆိုလိုပါ)။

### Slide Design နှင့် Code Readability

- 1080 × 1920 px (9:16) ကို Design Canvas အဖြစ်သတ်မှတ်ပြီး Mobile Screen တွင် စမ်းဖတ်မည်။ App UI ဖုံးနိုင်သော ထောင့်များနှင့် အောက်ခြေတွင် အရေးကြီးစာသား မထားပါ။
- AetherCode Logo၊ Deep Navy / Cyan၊ Chapter / Part / Slide Number ကို တစ်သမတ်တည်း သုံးမည်။
- Slide တစ်ခုတွင် အဓိက Concept တစ်ခုသာ ထားမည်။ Myanmar Unicode နှင့် Monospace Code Font သုံးမည်။
- Code ကို ဖြစ်နိုင်သမျှ ၄–၁၀ လိုင်းခန့် ခွဲပြမည်။ Code ကို အရွယ်သေးအောင် ချုံ့မည့်အစား Slide တိုးမည်။
- File Path၊ Code ထည့်ရမည့်နေရာ၊ ယခင် Part မှ Code လိုအပ်ချက်၊ GUI Menu / Button နှင့် (optional CLI အတွက်) Command Run လုပ်ရမည့် Folder ကို ရှင်းလင်းမည်။ Code အစိတ်အပိုင်းသာ ဖြစ်လျှင် သီးခြားဖော်ပြပြီး ပြည့်စုံသော Runnable Code ကို GitHub တွင် ထည့်မည်။
- Code ရေးပြီးနောက် Build / Run / Test နည်းနှင့် Expected Output ပါမည်။ လက်တွေ့မစမ်းရသေးပါက မစမ်းရသေးကြောင်း ဖော်ပြမည်။
- GUI လုပ်ဆောင်ချက်တိုင်းအတွက် တကယ့် Visual Studio / Installer Screenshot ကို crop လုပ်၍ နှိပ်ရမည့် Menu နှင့် Button ကို highlight လုပ်မည်။ Terminal Screenshot သည် Console Output သို့မဟုတ် optional CLI အတွက်သာ သုံးမည်။ AI ဖန်တီးထားသော Code Image တွင် စာလုံး၊ Operator၊ Bracket နှင့် Indentation မှားနိုင်သဖြင့် Code ကို editable text ဖြင့် ထည့်ပြီး မတင်မီ စစ်ဆေးမည်။

### Chapter အလိုက် Photo Post ခွဲမည့်အစီအစဉ်

| Chapter | Photo Slide Post / လက်တွေ့လိုက်လုပ်ရမည့်အကြောင်းအရာ |
| --- | --- |
| 1 | Programming → Algorithm → C# → .NET; ရိုးရှင်းသော Algorithm လေ့ကျင့်ခန်း |
| 2 | A: Visual Studio Installer နှင့် .NET 10 SDK; B: Visual Studio Start Window၊ File Explorer Workspace၊ global.json |
| 3 | A: Visual Studio GUI ဖြင့် Solution / Console Project; B: Program.cs၊ Hello World၊ GUI Build / Run |
| 4 | A: Variables နှင့် Basic Types; B: Numeric Types၊ var၊ const |
| 5 | A: Arithmetic / Assignment; B: Comparison / Logical Operators |
| 6 | A: String Interpolation / Formatting; B: Trim၊ Split၊ String Comparison |
| 7 | A: Console Input / Output; B: TryParse နှင့် Invalid Input |
| 8 | A: if / else; B: switch နှင့် Pattern Matching |
| 9 | A: for / while; B: foreach၊ do-while၊ break / continue |
| 10 | A: Methods / Return Values; B: Parameters / Overloads / ref / out |
| 11 | Array ဖန်တီးခြင်း၊ Index၊ Loop၊ Bounds |
| 12 | A: List; B: Dictionary; C: HashSet နှင့် Collection ရွေးချယ်ခြင်း |
| 13 | A: Error အမျိုးအစားများ; B: Breakpoint၊ Step၊ Watch လက်တွေ့ |
| 14 | A: User Class; B: Object ဖန်တီးခြင်းနှင့် Methods |
| 15 | A: Properties / Access Modifiers; B: Encapsulation / init |
| 16 | A: Constructor; B: Primary Constructor |
| 17 | A: Value / Reference Copying; B: Equality နှင့် Memory အခြေခံ |
| 18 | A: Nullable Types; B: Null Checks / Null Operators |
| 19 | Static Members၊ const နှင့် readonly နှိုင်းယှဉ်ခြင်း |
| 20 | UserRole / UserStatus Enum နှင့် switch |
| 21 | A: Records / with; B: Anonymous Types / Tuples |
| 22 | A: Inheritance / override; B: Abstract / sealed / Composition |
| 23 | A: Interface / Implementation; B: Repository Contract အခြေခံ |
| 24 | A: Generic Methods / Classes; B: Constraints / Collection Interfaces |
| 25 | A: Delegates / Lambda; B: Func / Action / Predicate / Events |
| 26 | A: Where / Select / OrderBy; B: Any / FirstOrDefault / SingleOrDefault; C: Deferred Execution |
| 27 | A: try / catch / finally; B: throw၊ Custom Exceptions နှင့် Expected Failures |
| 28 | A: IDisposable / using; B: IAsyncDisposable / await using |
| 29 | A: UTC / DateTimeOffset / TimeSpan; B: DateOnly / Guid / TimeProvider |
| 30 | A: File / Path; B: JSON Serialize / Deserialize |
| 31 | A: Task / async / await; B: Task.WhenAll၊ I/O နှင့် Common Mistakes |
| 32 | A: CancellationToken; B: Timeout / Propagation / Async Errors |
| 33 | A: Namespace / Class Library; B: Project Reference / NuGet |
| 34 | A: Attributes; B: Custom Attribute / Reflection အခြေခံ |
| 35 | A: Manual DI / Constructor Injection; B: DI Container; C: Lifetime / Scope |
| 36 | A: Request / Response DTO; B: Validation; C: Result Types / Mapping |
| 37 | A: Repository Interface / Implementation; B: Service Layer; C: Console UI နှင့် Composition Root |
| 38 | A: xUnit / Arrange-Act-Assert; B: Fake Repository / Edge Cases |
| 39 | A: Project Setup / Models; B: Repository / Add / List; C: Search / Update / Deactivate; D: Service / Validation / DI; E: JSON / Async Persistence; F: Unit Tests / Final Run |
| 40 | A: Console မှ Web API သို့; B: AuthCourse Readiness Exercise |

အထက်ပါ ခွဲခြားမှုသည် စီစဉ်ထားသော Publishing Roadmap ဖြစ်ပြီး အမှန်တကယ် Chapter ရေးသားချိန်တွင် Code ဖတ်ရလွယ်ကူမှုနှင့် လက်တွေ့လုပ်ဆောင်နိုင်မှုအပေါ် မူတည်၍ Part များ ထပ်ခွဲနိုင်သည်။ Chapter နံပါတ် 1–40 ကို မပြောင်းလဲပါ။

## Chapter Source Code ပြန်လည်ရယူခြင်း

[README — Chapter Source Code Versions](../README.md#chapter-source-code-versions) မှ သက်ဆိုင်ရာ Chapter ၏ Commit Snapshot / ZIP ကို ရယူနိုင်သည်။ Git Clone မဖြစ်မနေ မလိုပါ။ သင်ခန်းစာကို အစမှ ကိုယ်တိုင်လိုက်ရေးလိုသူများသည် သီးခြား practice folder ကို သုံးပြီး reference snapshot နှင့် တိုက်စစ်ပါ။

## Repository File Structure

AuthCourse နှင့် တူညီသော File Naming နှင့် Folder Structure ကို အသုံးပြုမည်။ အောက်ပါ Structure သည် စီစဉ်ထားသော ပုံစံဖြစ်ပြီး Chapter နှင့် Source Code များကို သက်ဆိုင်ရာအဆင့်ရောက်မှ ထည့်သွင်းမည်။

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
│   ├── ...
│   └── 40-Chapter 40.md
└── src/
    ├── CSharpFundamental.Console/
    └── CSharpFundamental.Tests/
```

လိုအပ်သောအခါ AuthCourse ပုံစံအတိုင်း `NN-01-Note 1.md` စသည့် ဖြည့်စွက်မှတ်စုများကို docs/ ထဲတွင် ထည့်နိုင်သည်။ Chapter များ၏ Source Code ကို အဆင့်လိုက် ပြင်ဆင်မည်ဖြစ်ပြီး Code နမူနာများကို သက်ဆိုင်ရာ Chapter တွင်လည်း ဖော်ပြမည်။

## Official References

- [C# Documentation](https://learn.microsoft.com/dotnet/csharp/)
- [C# Language Versioning](https://learn.microsoft.com/dotnet/csharp/language-reference/language-versioning)
- [.NET Fundamentals](https://learn.microsoft.com/dotnet/fundamentals/)
- [Dependency Injection in .NET](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection)
- [Testing in .NET](https://learn.microsoft.com/dotnet/core/testing/)

---

**ရည်ရွယ်ချက်** — C# Syntax ကို မှတ်မိရုံသာမက ကိုယ်တိုင် Programming Logic ရေးသားခြင်း၊ Debugging ပြုလုပ်ခြင်းနှင့် AuthCourse ၏ Source Code ကို နားလည်၍ ပြင်ဆင်တိုးချဲ့နိုင်ရန် ဖြစ်သည်။

[Repository ပင်မစာမျက်နှာသို့ ပြန်ရန်](../README.md) | [AuthCourse သင်ရိုးစာရင်း](https://github.com/TunLinAung123/AetherCode.AuthCourse/blob/main/docs/00-Tableof_Contents.md)

**AetherCode Academy — Learn. Build. Engineer.**
