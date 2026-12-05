# ज्ञानमित्र Android App — V6.4

ही Android Studio मध्ये APK तयार करण्यासाठीची WebView project source आहे. V6.4 ची संपूर्ण HTML फाइल `app/src/main/assets/index.html` मध्ये समाविष्ट आहे. प्रश्नसंच आणि वापर offline राहतात; अॅपला इंटरनेट permission दिलेली नाही.

## APK तयार करण्याची पद्धत (Windows/Mac/Linux)
1. Android Studio (Hedgehog किंवा नंतरची आवृत्ती) इन्स्टॉल करा.
2. हा ZIP extract करा.
3. Android Studio → **Open** → extract केलेला `GyanMitraAndroid` फोल्डर निवडा.
4. Gradle sync पूर्ण होऊ द्या. पहिल्यांदा Android Gradle Plugin/SDK डाउनलोड करण्यासाठी इंटरनेट लागू शकते.
5. **Build → Build Bundle(s) / APK(s) → Build APK(s)** निवडा.
6. तयार APK येथे मिळेल: `app/build/outputs/apk/debug/app-debug.apk`
7. APK मोबाईलमध्ये पाठवून install करा. Android विचारल्यास त्या स्रोतासाठी “Install unknown apps” परवानगी द्या.

## महत्त्वाचे
- या वातावरणात Android SDK/Gradle उपलब्ध नसल्यामुळे येथे थेट APK compile व device-test करता आलेले नाही. त्यामुळे हा APK नाही; APK तयार करण्यासाठीचा Android Studio project आहे.
- `index.html` बदलल्यास तीच फाइल `app/src/main/assets/` मध्ये replace करून पुन्हा Build APK करा.
- App id: `in.gyanmitra.app`; version: `6.4`.
