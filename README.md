# STOCK - INDEX (Android APK)

HTML app ko WebView me chalane wala Android project. APK GitHub Actions se apne-aap banta hai.

## Steps
1. GitHub par naya repository banao (Public ya Private, dono chalega).
2. Is ZIP ko extract karo aur andar ki SAARI files/folders (.github folder samet) repo me upload karo.
   Dhyan do: `.github` folder hidden hota hai, usse zaroor upload karna.
3. Repo ke **Actions** tab me "Build Android APK" workflow chalega (ya "Run workflow" dabao).
4. 3-6 minute baad green tick aane par run kholo -> neeche **Artifacts** -> `STOCK-INDEX-apk` download karo.
5. ZIP extract karke `app-debug.apk` phone me install karo (Unknown sources allow karna hoga).

## HTML badalni ho to
`app/src/main/assets/www/index.html` ko nayi file se replace karo, commit karo, APK dobara ban jayega.

## App ka naam / icon
- Naam: `app/src/main/res/values/strings.xml`
- Icon: `app/src/main/res/mipmap-*/ic_launcher*.png`
