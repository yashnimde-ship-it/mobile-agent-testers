# प्रत्यक्ष उदाहरणे

[English](../../../docs/examples.md) · [简体中文](../../zh-CN/docs/examples.md) · [日本語](../../ja/docs/examples.md) · [Español](../../es/docs/examples.md) · [Português](../../pt-BR/docs/examples.md) · [Tiếng Việt](../../vi/docs/examples.md) · [Türkçe](../../tr/docs/examples.md) · [Deutsch](../../de/docs/examples.md) · [हिन्दी](../../hi/docs/examples.md) · [한국어](../../ko/docs/examples.md) · [العربية](../../ar/docs/examples.md) · [Русский](../../ru/docs/examples.md) · [Bahasa Indonesia](../../id/docs/examples.md) · [Italiano](../../it/docs/examples.md) · [Svenska](../../sv/docs/examples.md) · [Polski](../../pl/docs/examples.md) · [Shqip](../../sq/docs/examples.md) · [繁體中文](../../zh-TW/docs/examples.md) · मराठी

ओपन-सोर्स ॲप्सवरील खरे रन, काहीही मुद्दाम ठेवलेले नाही. प्रत्येक आकडा [रनमधून](../../../docs/runs/) येतो, जिथे प्रत्येक रिपोर्ट डिव्हाइसनुसार दिलेला आहे.

## फक्त accessibility नाही

मोठ्या टेक्स्टचे स्क्रीनशॉट सर्वात लक्षवेधी असतात, पण एजंट जे कळवतात त्याचा तो छोटासा भाग आहे. प्रत्येक persona चे एक ध्येय असते ("इंग्रजीशिवाय एक काम पूर्ण करा", "प्रत्येक टेक्स्ट फील्ड तुर्की अक्षरे, emoji आणि खूप लांब टेक्स्टने भरा", "मध्येच ॲप सोडा, मग परत या") आणि तो ते नवीन वापरकर्त्यासारखे गाठण्याचा प्रयत्न करतो, म्हणून वाटेत जे काही अडते ते एजंट कळवतात:

- **तुटलेले flows आणि गुपचूप अपयश**: कायम लोड होत राहणारी आणि काहीच सापडले नाही असे कधीच न सांगणारी डिव्हाइस यादी (20 पैकी 12 फोन), फक्त "Error" म्हणणारे अयशस्वी पाठवणे, पत्ता उत्तर देत नाही तेव्हा कायम वाट पाहणारा dialog, एका चुकीच्या टॅपनंतर तुम्ही टाइप केलेले फेकून देणारा टेक्स्ट dialog.
- **Onboarding आणि परवानग्या**: AnkiDroid सिस्टम पेजवर सर्व फाइल्सचा access देईपर्यंत, कोणतेही स्पष्टीकरण न देता, setup अडवून ठेवतो (त्याच्या 10 पैकी 8 एजंट).
- **भाषांतरे**: पोर्तुगीज, स्पॅनिश आणि जपानी फोनवर इंग्रजीतच राहिलेले "Get started", पोर्तुगीजमध्ये # टॅबचे नाव "Jogo da velha" (tic-tac-toe), अरबीमध्ये "B 14" असे लिहिलेले साइझ, फोनच्या format ऐवजी ISO तारखा, फक्त इंग्रजीत असलेली privacy policy.
- **मजकूर**: Flutter च्या अधिकृत नमुन्यातील एक टायपो, "Files: 1" म्हणून मोजलेला टेक्स्ट मेसेज, होम स्क्रीनवर कोणतेही स्पष्टीकरण नसलेले "#16 #15".
- **डिव्हाइस**: अरुंद कॉलममध्ये फोनचा layout दाखवणारे टॅबलेट, Cancel आणि Confirm वर आलेला कीबोर्ड, यादीच्या शेवटच्या items वर आलेला Android navigation bar, dark mode कडे दुर्लक्ष करणारे ॲप.
- **डेटा**: ॲप पुन्हा उघडल्यावर काहीच जतन न राहणे (डेमो ॲपमध्ये).

LocalSend वर 46 पैकी 34 बगांचा टेक्स्ट साइझ किंवा accessibility शी काहीही संबंध नव्हता. प्रत्येक रिपोर्टच्या शेवटी persona चे मत आणि 10 पैकी गुण असतात (ते ॲप ठेवतील का?), त्यामुळे एका रनमधून नवीन वापरकर्ते कुठे हरवतात ते दिसते, फक्त काय तुटले आहे ते नाही.

## LocalSend: 20 एजंट, 20 डिव्हाइस, 14 भाषा

<p align="center"><img src="../../../assets/real-findings-localsend-20.png" alt="Flutter च्या overflow पट्ट्यांसह LocalSend च्या चार स्क्रीन, प्रत्येक लाल चौकटीत: 200% टेक्स्टवर Pixel 7 जिथे सहाही Send बटणे overflow होतात, सर्वात मोठ्या टेक्स्ट साइझवर स्वीडिशमधील iPhone SE जिथे मेसेज dialog 149 पिक्सेलने overflow होऊन टेक्स्ट फील्ड आणि Confirm लपवतो, जर्मनमधील iPad Air जिथे Add बटण त्याच्या कार्डबाहेर 114 पिक्सेलने जाते, आणि डिफॉल्ट टेक्स्ट साइझवर फ्रेंचमधील iPhone SE जिथे एक ओळ 28 पिक्सेलने overflow होते" width="100%"></p>

[LocalSend](https://github.com/localsend/localsend) हे 100k-star Flutter ॲप आहे. एजंटना काय सापडले:

- iOS च्या सर्वात मोठ्या टेक्स्ट साइझवर स्वीडिशमधील iPhone SE: मेसेज dialog 149 px ने overflow होतो, त्यामुळे टेक्स्ट फील्ड आणि Confirm स्क्रीनबाहेर जातात आणि तुम्ही टेक्स्ट पाठवूच शकत नाही.
- Android च्या 200% फॉन्टवर Pixel 7: सहाही Send बटणे overflow होतात आणि त्यांची लेबले अर्धी कापली जातात. पहिल्या accessibility साइझवर इटालियनमधील iPhone 16 Plus वरही तसेच.
- मोठ्या टेक्स्टसह जर्मनमधील iPad Air: "Hinzufügen" त्याच्या कार्डबाहेर 114 px जाते, आणि Settings मधील मूल्ये शब्दाच्या मध्येच तुटतात.
- डिफॉल्ट टेक्स्ट साइझवर फ्रेंचमधील iPhone SE: "Recevoir via un lien" 28 px ने overflow होऊन एक checkbox लपवते.
- स्पॅनिशमधील Pixel Tablet: कीबोर्ड पत्त्याच्या dialog मधील Cancel आणि Confirm झाकतो.
- हाताने पाठवणे अयशस्वी झाल्यास फक्त "Error", "Erreur", "Fehler", "エラー", "Hata" किंवा "Erro" दिसते, कारण नाही. iOS वर उत्तर न देणारा पत्ता dialog ला कोणतीही प्रगती न दाखवता वाट पाहत ठेवतो (तीन एजंट).

एकूण 103 रिपोर्ट (1 blocker, 15 major). हाताने गटात लावल्यावर ते 46 वेगवेगळे बग होतात, आणि त्यातील बहुतेक फक्त एकाच फोनने पाहिले:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/bugs-per-phone-dark.svg">
  <img src="../../../assets/bugs-per-phone-light.svg" alt="LocalSend च्या 46 पैकी 29 बग फक्त एकाच फोनने पाहिले, एकमेव blocker सुद्धा. 6 बग 2 फोनने, 6 बग 3 फोनने, आणि प्रत्येकी एक बग 4, 5, 6, 10 आणि 12 फोनने पाहिला: मोठ्या टेक्स्टवर overflow होणारी Send बटणे, accessibility लेबल नसलेली icon बटणे, फक्त Error म्हणणारे अयशस्वी पाठवणे, शब्दाच्या मध्येच कापलेली settings मूल्ये, आणि कायम लोड होत राहणारी डिव्हाइस यादी. कोणताही बग 20 पैकी 12 पेक्षा जास्त फोनने पाहिला नाही." width="100%">
</picture>

सुरुवातीपासून शेवटच्या रिपोर्टपर्यंत 69 मिनिटे (Free plan एका वेळी 5 macOS jobs चालवतो), 20 साठी $4.62 चा मॉडेल वापर. प्रत्येक रिपोर्ट, डिव्हाइसनुसार: [docs/runs/localsend-20.md](../../../docs/runs/localsend-20.md). स्वतः चालवून पहा:

```bash
gh workflow run agent-testers.yml -f source_repo=localsend/localsend -f app_dir=app \
  -f app_id=org.localsend.localsend_app -f android_personas=all -f ios_personas=all -f record_video=true
```

## AnkiDroid: 10 एजंट, थेट release APK मधून

<p align="center"><img src="../../../assets/real-findings-ankidroid.png" alt="AnkiDroid च्या चार स्क्रीन, प्रत्येक समस्या लाल चौकटीत: 200% टेक्स्टवर Pixel 7 जिथे Again, Hard, Good आणि Easy बटणे अर्धी कापली आहेत (मोठी करून दाखवलेली), त्याच फोनचे Statistics पान जिथे ओळी उजव्या कडेबाहेर जातात, आणि पोर्तुगीज व जपानीमधील welcome स्क्रीन जिथे Get started बटण अजूनही इंग्रजीत आहे" width="100%"></p>

[AnkiDroid](https://github.com/ankidroid/Anki-Android) हे 12k-star Kotlin ॲप आहे. 10 Android एमुलेटरवर 10 एजंट, त्यांच्या GitHub release च्या APK मधून, build शिवाय:

- Android च्या 200% फॉन्टवर Pixel 7: Again / Hard / Good / Easy बटणे अर्धी कापली जातात, आणि Statistics चा टेक्स्ट उजव्या कडेबाहेर जातो. दुसऱ्या एजंटला त्यांच्या 2.26 alpha वरही बटणे कापलेलीच सापडली, "Show large answer buttons" चालू असताना दोन्ही ओळींमध्ये.
- पोर्तुगीज, स्पॅनिश आणि जपानी सेट केलेल्या डिव्हाइसवर welcome स्क्रीन इंग्रजीत "Get started" म्हणते, तर बाकीची स्क्रीन भाषांतरित असते (तीन एजंट, प्रत्येकाने स्वतंत्रपणे).

83 रिपोर्ट, जे 43 वेगवेगळ्या समस्यांमध्ये गटबद्ध होतात (त्यापैकी दोन ॲपमुळे नव्हे तर Android 10 आणि 11 एमुलेटर images मधील जुन्या system WebView मुळे आहेत). सुरुवातीपासून शेवटच्या रिपोर्टपर्यंत 10 मिनिटांपेक्षा कमी, 10 साठी $4.69 चा मॉडेल वापर. प्रत्येक रिपोर्ट: [docs/runs/ankidroid-10.md](../../../docs/runs/ankidroid-10.md). स्वतः चालवून पहा:

```bash
gh workflow run agent-testers.yml -f app_dir=. -f app_id=com.ichi2.anki -f brief=briefs/ankidroid.md \
  -f android_build="curl -fsSL -o anki.apk https://github.com/ankidroid/Anki-Android/releases/download/v2.25.3/AnkiDroid-2.25.3-full-universal.apk" \
  -f apk_path=anki.apk -f android_personas=all -f ios_personas=none -f block_hosts="ankiweb.net www.google-analytics.com"
```

## Flutter चा अधिकृत animations नमुना

<p align="center"><img src="../../../assets/real-finding-flutter.png" alt="Flutter च्या animations उदाहरण ॲपच्या एकाच स्क्रीनवर दोन फोन, एक Pixel 7 आणि फ्रेंचमधील एक iPhone SE, Streamling your courses हे शीर्षक वर्तुळात: दोन्ही एजंटनी ही टायपो स्वतंत्रपणे नोंदवली" width="100%"></p>

[flutter/packages च्या उदाहरण ॲपमध्ये](https://github.com/flutter/packages/tree/main/packages/animations/example) Pixel 7 वरील एका एजंटने आणि फ्रेंचमधील iPhone SE वरील दुसऱ्याने प्रत्येकी तीच टायपो नोंदवली, "Streamling your courses" ([ओळ 110](https://github.com/flutter/packages/blob/main/packages/animations/example/lib/shared_axis_transition.dart#L110)), आणि Android वरील एजंटच्या लक्षात आले की ॲप dark mode कडे दुर्लक्ष करते. 19 मिनिटे, $0.47 चा मॉडेल वापर.

तुमच्या ॲपवर चालवले? [त्याला काय सापडले ते शेअर करा](https://github.com/pierridotite/mobile-agent-testers/issues/new?title=Finding:%20) आणि ते [रनमध्ये](../../../docs/runs/) जाईल. तुम्ही यापैकी एखाद्या ॲपचे maintainer असाल आणि एखादा निष्कर्ष चुकीचा वाटत असेल, तर issue उघडा, तो दुरुस्त करून पुन्हा चालवला जाईल.
