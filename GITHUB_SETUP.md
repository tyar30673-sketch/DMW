# GitHub တွင် App ထုတ်ဝေခြင်း

## အဆင့်များ

### 1. GitHub Account ဖန်တီးခြင်း (မရှိပါက)
- https://github.com သို့ သွားခြင်း
- "Sign up" ကိုနှိပ်ခြင်း
- အကောင်းဆုံး အီမေးလ်နှင့် အမည်ကို ထည့်သွင်းခြင်း

### 2. GitHub Repository သစ်ဖန်တီးခြင်း
- GitHub သို့ လော့ဂ်အင်ခြင်း
- "+" အိုင်ကွန်ကို နှိပ်ပြီး "New repository" ကိုရွေးချယ်ခြင်း
- Repository နာမည်: `lottery_app` သို့မဟုတ် အခြား နာမည်
- Description: "Advanced lottery app with 9 prize types"
- "Create repository" ကိုနှိပ်ခြင်း

### 3. Local Repository ကို GitHub သို့ Push လုပ်ခြင်း

```bash
# Repository directory သို့ သွားခြင်း
cd /home/ubuntu/lottery_app

# GitHub repository URL ကို add လုပ်ခြင်း
# (yourusername ကို သင့်ရဲ့ GitHub username ဖြင့် အစားထိုးခြင်း)
git remote add origin https://github.com/yourusername/lottery_app.git

# Main branch သို့ push လုပ်ခြင်း
git push -u origin main
```

### 4. GitHub တွင် Verify လုပ်ခြင်း
- GitHub repository page သို့ သွားခြင်း
- ဖိုင်များ ကြည့်ရှုခြင်း
- README.md ကြည့်ရှုခြင်း

## အသုံးပြုခြင်း

GitHub မှ clone လုပ်ခြင်း:
```bash
git clone https://github.com/yourusername/lottery_app.git
cd lottery_app
npm install --legacy-peer-deps
npm start
```

## အချက်အလက်များ

- **Repository Type**: Public သို့မဟုတ် Private
- **Branch**: main
- **Commits**: 2 (Initial commit + Advanced features)
- **Files**: 7 (App.js, index.js, app.json, package.json, package-lock.json, README.md, .gitignore)

## အကူအညီ

GitHub အကူအညီ: https://docs.github.com/en/repositories
