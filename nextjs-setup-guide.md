# NextJS Setup

## ဘာကြောင့် "Next.js First" က Professional Standard ဖြစ်ရတာလဲ။

1. **Vercel Ownership:** `create-next-app` ကို Next.js ကို ဖန်တီးတဲ့ Vercel အဖွဲ့ကိုယ်တိုင် တိုက်ရိုက် Maintain လုပ်တာ ဖြစ်ပါတယ်။ ဒါကြောင့် Framework ရဲ့ နောက်ဆုံးထွက် ပြောင်းလဲမှုတွေ၊ Security Patches တွေနဲ့ Configuration တွေဟာ အမြဲတမ်း ရာနှုန်းပြည့် အမှန်ကန်ဆုံး အခြေအနေမှာ ရှိနေမှာပါ။
2. **Granular Control:** Project တစ်ခုလုံးရဲ့ သွေးကြောဖြစ်တဲ့ TypeScript configuration (`tsconfig.json`)၊ ESLint rules တွေနဲ့ Directory structure တွေကို Framework အဆင့်မှာကတည်းက စိတ်ကြိုက် သတ်မှတ်နိုင်ခွင့် ရှိပါတယ်။
3. **Debugging & Scalability:** နောက်ပိုင်းမှာ Project ကြီးလာလို့ Monorepo ပြောင်းတာမျိုး၊ ဒါမှမဟုတ် CI/CD Pipeline ချိတ်တဲ့အခါမျိုးမှာ တရားဝင် Standard အတိုင်း ဆောက်ထားတဲ့ Framework structure ကသာ အမှားအယွင်းမရှိ အဆင်ပြေဆုံး ဖြစ်ပါတယ်။

---

## Production-Ready Step-by-Step Guide

လုပ်ငန်းခွင်မှာ အမှန်တကယ် အသုံးပြုတဲ့ အဆင့်ဆင့် Setup လုပ်နည်းကို Bun သုံးပြီး ဖော်ပြပေးထားပါတယ်။

### Step 1: Next.js ကို Official CLI ဖြင့် တည်ဆောက်ခြင်း

Terminal မှာ အောက်ပါအတိုင်း ရိုက်ထည့်ပါ။ `--yes` မသုံးဘဲ Configuration တွေကို ကိုယ်တိုင် ရွေးချယ်တာက ပိုပြီး Professional ဆန်ပါတယ်။

```bash
bun create next-app@latest my-app

```

**လုပ်ငန်းခွင်သုံး Standard Prompts Choice များ:**

* Would you like to use **TypeScript**? › **Yes** (Professional project တိုင်းအတွက် မဖြစ်မနေ)
* Would you like to use **ESLint**? › **Yes**
* Would you like to use **Tailwind CSS**? › **Yes**
* Would you like to use **`src/` directory**? › **Yes** (Codebase တွေကို configuration ဖိုင်တွေနဲ့ သီးသန့်ခွဲထားနိုင်ဖို့ `src/` ကို အသုံးများပါတယ်)
* Would you like to use **App Router**? (recommended) › **Yes**
* Would you like to customize the default **import alias (@/*)**? › **Yes** (Default `@/*` ကိုပဲ ထားပါ)

### Step 2: Project Folder ထဲသို့ ဝင်ခြင်း

```bash
cd my-app

```

### Step 3: Shadcn UI ကို စနစ်တကျ Initialize လုပ်ခြင်း

Framework အဆင်သင့်ဖြစ်ပြီဆိုမှ UI Library အတွက် configuration သွင်းပါမယ်။

```bash
bunx --bun shadcn@latest init

```

ဒီနေရာမှာ Shadcn က Next.js Setup ရှိနေတာကို Auto-detect သိရှိသွားပြီး လိုအပ်တဲ့ `components.json` နဲ့ Theme Variables တွေကို သန့်သန့်ရှင်းရှင်း ထည့်သွင်းပေးသွားမှာ ဖြစ်ပါတယ်။

### Step 4: လိုအပ်သော UI Components များ စတင်ထည့်သွင်းခြင်း

အခြေခံ အသုံးများတဲ့ Base components တွေကို တစ်ခါတည်း သွင်းထားလေ့ရှိပါတယ်။

```bash
bunx --bun shadcn@latest add button dialog input toast

```

---

## Developer Workflow တိုက်တွန်းချက်

လုပ်ငန်းခွင်မှာ အလုပ်လုပ်တဲ့အခါ အထက်ပါအတိုင်း Setup ပြီးသွားတာနဲ့ တစ်ခါတည်း `bun dev` မလုပ်သေးဘဲ ချက်ချင်း Git Repository တစ်ခု တည်ဆောက်ပြီး **"feat: initial project setup with nextjs and shadcn"** ဆိုပြီး Initial Commit အရင် အသေအချာ ဖြတ်ထားတတ်ကြပါတယ်။
