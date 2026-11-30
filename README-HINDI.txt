BALAJI ENTERPRISES SHOP MANAGER – APK BUILD PROJECT

Is project me protected v10 HTML aur GitHub Actions ke through APK banane ka automatic workflow diya gaya hai.

APK build (Android SDK apne PC par install kiye bina GitHub Actions se):
1. ZIP extract karein.
2. GitHub par login karein aur naya repository banayein.
3. Extract kiye project ke sab files (hidden .github folder samet) repository me upload karein.
4. Repository ke Actions tab me "Build Balaji Shop Manager APK" workflow kholein.
5. Run workflow par click karein (ya main branch par files push hone par workflow automatic chalega).
6. Build successful hone par workflow run kholein, Artifacts me "Balaji-Shop-Manager-debug-apk" download karein.

Is project ke workflow ko GitHub ke hosted runner par Node, Java aur Android build setup milta hai; isliye local Android SDK ki zaroorat nahi.

NOTES:
- APK build abhi run/verify nahi hua.
- Debug APK signing key alag hogi; existing v2.5 APK ko update karne ke liye purani signing key chahiye. Key na hone par app uninstall/reinstall karna pad sakta hai (data backup pehle lein).
- HTML app ka full Android runtime test abhi nahi hua.
