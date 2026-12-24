<div align="center">

<img src="../../assets/logo.svg" alt="" width="96" height="96">

# mobile-agent-testers

**GitHub च्या मोफत runners वर 20 वेगवेगळ्या फोनवर 20 AI टेस्टर, एकाच वेळी.**

[![Tests](https://github.com/pierridotite/mobile-agent-testers/actions/workflows/tests.yml/badge.svg)](https://github.com/pierridotite/mobile-agent-testers/actions/workflows/tests.yml)
[![Stars](https://img.shields.io/github/stars/pierridotite/mobile-agent-testers?style=flat)](https://github.com/pierridotite/mobile-agent-testers/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](../../LICENSE)
![iOS + Android](https://img.shields.io/badge/platforms-iOS%20%2B%20Android-blue)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange)
[![Paper](https://img.shields.io/badge/paper-Explore--Compile--Replay-18181B)](https://doi.org/10.5281/zenodo.24565285)

**[उदाहरणे](../../docs/examples.md)** · **[डॅशबोर्ड डेमो](https://pierridotite.github.io/mobile-agent-testers/)** · **[तुलना](../../docs/compare.md)** · **[नेहमीचे प्रश्न](../../docs/faq.md)** · **[personas](../../personas.json)** · **[योगदान](../../CONTRIBUTING.md)**

<sub>[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](../ja/README.md) · [Español](../es/README.md) · [Português](../pt-BR/README.md) · [Tiếng Việt](../vi/README.md) · [Türkçe](../tr/README.md) · [Deutsch](../de/README.md) · [हिन्दी](../hi/README.md) · [한국어](../ko/README.md) · [العربية](../ar/README.md) · [Русский](../ru/README.md) · [Bahasa Indonesia](../id/README.md) · [Italiano](../it/README.md) · [Svenska](../sv/README.md) · [Polski](../pl/README.md) · [Shqip](../sq/README.md) · [繁體中文](../zh-TW/README.md) · मराठी</sub>

<sub>ECR वर आधारित एजंट टेस्टर्सचा भाग: **mobile-agent-testers** · [web-agent-testers](https://github.com/pierridotite/web-agent-testers) · [Explore-Compile-Replay](https://github.com/pierridotite/explore-compile-replay) · [होम पेज](https://pierridotite.github.io/explore-compile-replay/)</sub>

<a href="https://www.linkedin.com/in/pierre-raffalli/"><picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/linkedin-follow-dark.svg"><img src="../../assets/linkedin-follow-light.svg" alt="LinkedIn वर Pierre Raffalli ला फॉलो करा" width="250" height="40"></picture></a>
<a href="https://doi.org/10.5281/zenodo.24565285"><picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/paper-button-dark.svg"><img src="../../assets/paper-button-light.svg" alt="Read the ECR paper on Zenodo" width="250" height="40"></picture></a><br>
<a href="https://trendshift.io/repositories/371956?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-371956" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/371956/daily?language=Python" alt="pierridotite%2Fmobile-agent-testers | Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/371956?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-371956" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/371956/daily" alt="pierridotite%2Fmobile-agent-testers | Trendshift" width="250" height="55"/></a>

<sub>हे पान इंग्रजी आवृत्तीचे भाषांतर आहे आणि थोडे मागे असू शकते; [README.md](../../README.md) प्रमाण माना.</sub>

</div>

<p align="center"><a href="../../assets/launch-video.mp4"><img src="../../assets/launch-video.gif" alt="लाँच व्हिडिओ, 26 सेकंद. आधी 20 AI टेस्टर एकाच वेळी LocalSend वापरत असतानाचे खरे स्क्रीन रेकॉर्डिंग: 14 भाषांमध्ये 10 Android एमुलेटर आणि 10 iOS सिम्युलेटर, प्रत्येक फोनवर त्याने नोंदवलेल्या समस्यांची संख्या, एकूण 103. मग डेमो ॲपचा डॅशबोर्डवरील नकाशा: प्रत्येक स्क्रीन, प्रत्येक टेस्टरची एक रंगीत लेन, टेस्ट बनलेला एक बग, आणि मॉडेलशिवाय पुन्हा चालवलेला एक मार्ग. आवाजासह व्हिडिओ उघडतो." width="100%"></a><br>

**थोडक्यात.** प्रत्येक टेस्टर हा GitHub Actions वर स्वतःचा Android एमुलेटर किंवा iOS सिम्युलेटर असलेला एक Claude Code एजंट आहे. तो एक persona साकारतो (सर्वात मोठ्या टेक्स्ट साइझवर स्वीडिश भाषेतील iPhone SE, 200% वर Pixel 7, जर्मन iPad, उजवीकडून डावीकडे अरबी...), तुमचे ॲप एखाद्या नवीन वापरकर्त्यासारखे वापरतो किंवा तुम्ही सांगितलेल्या फीचरमधून जातो, आणि स्क्रीनशॉटसह बग रिपोर्ट लिहितो. कोणी टेस्ट करायचा विचारही केला नाही ते तो शोधतो. Flutter, React Native, Expo, नेटिव्ह Kotlin आणि Swift, Kotlin Multiplatform, Capacitor आणि .NET MAUI.

**हे काय नाही.** पेमेंट, लॉगिन किंवा डेटाच्या अचूकतेच्या E2E टेस्टची ही जागा घेत नाही: एजंटचे रन दरवेळी सारखे नसतात आणि एखादा निष्कर्ष चुकीचा असू शकतो, म्हणून त्यांना पाइपलाइन अडवणारे बनवू नका. हे कव्हरेजची हमी नाही, तुमच्या ॲपच्या परफॉर्मन्स किंवा सुरक्षेची टेस्ट नाही, आणि देखभालीशिवाय चालत नाही: briefs आणि जपलेले traces तुमच्या ॲपसोबत बदलतात. [docs/scope.md](../../docs/scope.md)


> [!TIP]
> **वेबसाइट टेस्ट करायची आहे?** [web-agent-testers](https://github.com/pierridotite/web-agent-testers) Claude Code मधून persona साकारणारे टेस्टर डेस्कटॉप आणि फोन ब्राउझरमध्ये चालवतो, आणि प्रत्येक मार्गाचे Playwright टेस्टमध्ये रूपांतर करतो.

## झटपट सुरुवात

```bash
gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone
cd my-testers && ./setup.sh           # key pair + secrets + Claude token (Windows: .\setup.ps1)
gh workflow run agent-testers.yml     # डेमो: 2 Android + 2 iOS टेस्टर, सुमारे 20 मिनिटे
bash scripts/collect.sh <run id>      # रिपोर्ट decrypt करतो, runs/<id>/SUMMARY.md लिहितो
```

मग तुमच्या स्वतःच्या ॲपवर:

```bash
gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app \
  -f android_personas=anna,malik -f ios_personas=clara,jonas
```

किंवा Claude कडूनच सेटअप करून घ्या: `/plugin marketplace add pierridotite/mobile-agent-testers`, मग `/plugin install mobile-agent-testers@mobile-agent-testers`.

प्रत्येक इनपुट (builds, briefs, बग रिपोर्ट, स्वस्त मॉडेल, build arguments, व्हिडिओ) आणि समर्थित frameworks: [docs/configuration.md](../../docs/configuration.md).

<details>
<summary>डेमो रनला काय सापडते</summary>

डेमो ॲपमध्ये [मुद्दाम ठेवलेले 11 बग](../../demo-app/BUGS.md) आहेत. [एका रनमध्ये](../../docs/runs/) 4 डेमो टेस्टरना त्यातील 9 सापडले (प्रत्येक एजंटला 2 ते 7 मिनिटे, संपूर्ण रनला builds सकट सुमारे 21 मिनिटे), शिवाय कोणी न ठेवलेल्या खऱ्या समस्याही (Android च्या nav bar खाली दडलेले एक बटण, ॲप पुन्हा उघडल्यावर काहीच जतन न राहणे). मॉडेल वापर: 4 साठी $0.87.

</details>

## खर्च, वेळ आणि मर्यादा

दोन सर्वात मोठ्या प्रकाशित रनमधील ([LocalSend](../../docs/runs/localsend-20.md), [AnkiDroid](../../docs/runs/ankidroid-10.md)) सर्व 30 Sonnet एजंटवर मोजलेले, प्रत्येक एजंट धरून:

- **प्रति फोन मॉडेल वापर:** मध्यक $0.27, 90 वा पर्सेंटाइल $0.48, सर्वाधिक $0.56. डिसेंबरमध्ये cache आणि tools कमी केल्यापासून तेच LocalSend एजंट प्रत्येकी $0.14 ला पडतात ([खर्चाचे पान](../../docs/runs/cost-2026-12.md)). Claude सबस्क्रिप्शनवर हे बिलाऐवजी तुमच्या प्लॅनच्या वापरात मोजले जाते.
- **प्रति फोन एजंटचा वेळ:** मध्यक 4 मिनिटे, 90 वा पर्सेंटाइल 8 मिनिटे, शिवाय build आणि प्रत्येक डिव्हाइसचा boot. सार्वजनिक रिपॉझिटरीसाठी GitHub चे runners मोफत आहेत; खाजगी रिपॉझिटरीवर macOS चे प्रत्येक मिनिट दहा पट मोजले जाते.
- **थांबण्याचे नियम:** प्रति एजंट जास्तीत जास्त $3 आणि 400 टर्न, सलग 12 स्क्रीनशॉटमध्ये काहीच नवीन नसेल तर आणखी स्क्रीनशॉट नाहीत, प्रति job 120 मिनिटे, `block_hosts` मध्ये दिलेले hosts फोनच्या आत बंद. रन फक्त इशारा देतो, जोपर्यंत तुम्ही ठरवत नाही की तो कशाने लाल व्हावा ([docs/ci.md](../../docs/ci.md)).
- **पुन्हा पुन्हा चालवलेले रन:** तेच 10 persona दोनदा चालवले तेव्हा $2.19 आणि $2.08 लागले; न बदललेल्या build वर पुन्हा चालवलेल्या जपलेल्या मार्गांनी 140 पैकी 137 वेळा जे नोंदवले होते तेच दिले; ॲपमधून नव्हे तर टेस्ट सेटअपमधून आलेले रिपोर्ट: LocalSend वर 103 पैकी 4, AnkiDroid वर 83 पैकी 17. दोन रनना तेच बग सापडतात का, हे अजून मोजलेले नाही. प्रत्येक आकडा त्याच्या रनसह: [reliability ledger](../../docs/reliability.md) (इंग्रजीत).

सर्वात जास्त काय बिघडते, आणि प्रत्येक प्रकार गुपचूप पास होण्याऐवजी रन पेजवर कसा दिसतो: [docs/failure-modes.md](../../docs/failure-modes.md). एजंटच्या मार्गाचे replay प्रायोगिक आहेत: LocalSend वर 10 पैकी 4 पहिल्याच प्रयत्नात चालले, AnkiDroid वर 10 पैकी 0, जिथे फक्त पहिल्यांदा उघडल्यावर दिसणारी एक स्क्रीन त्यांना थांबवते.

## सुरक्षा आणि डेटा

टेस्ट होणाऱ्या ॲपवर विश्वास ठेवला जात नाही. प्रत्येक एजंट फक्त त्याच्या brief मधील tools वापरू शकतो (स्वतःच्या एकदाच वापरायच्या एमुलेटरवर `adb`, एक स्क्रीनशॉट स्क्रिप्ट, एक टायपिंग स्क्रिप्ट) आणि फक्त `results/` मध्ये लिहू शकतो. रिपोर्ट, स्क्रीनशॉट आणि traces runner वरच तुमच्या सार्वजनिक की ने encrypt होतात; सार्वजनिक लॉगमध्ये फक्त संख्या आणि स्थिती दिसते. कोणताही सर्व्हर नाही आणि तुमच्या ॲपमध्ये काहीही जोडले जात नाही. घटक आणि विश्वासाच्या सीमा: [docs/architecture.md](../../docs/architecture.md). सुरक्षेतील त्रुटी कळवण्यासाठी: [SECURITY.md](../../SECURITY.md).

हे टूल स्वतःलाही टेस्ट करते: प्रत्येक push वर Python 3.9 आणि 3.13 वर 587 ऑफलाइन टेस्ट, त्यापैकी सुमारे 90 याच सीमांवर (archives मधील symlinks आणि `..`, XML entities, secrets कमांड लाइनपासून दूर, एजंटचे परवानगी असलेले tools). [docs/self-tests.md](../../docs/self-tests.md)

## ते स्वीकारणे

1. **सावलीत:** release build वर हाताने किंवा schedule वर चालवा, तुमच्या पाइपलाइनच्या बाहेर. रिपोर्ट वाचा आणि ते खर्चाच्या लायकीचे आहेत का ते ठरवा.
2. **छाननी:** खऱ्या समस्या शोधणारे persona ठेवा, तुमच्या मुख्य फीचरसाठी brief लिहा, आणि खात्री झालेल्या निष्कर्षांचे issues बनवा ([scripts/draft_issues.py](../../scripts/draft_issues.py)).
3. **Compile आणि replay** (Android, प्रायोगिक): ठेवण्यासारखा बग एक [Maestro](https://maestro.dev) flow बनतो जो मॉडेलशिवाय पुन्हा चालतो ([docs/replay.md](../../docs/replay.md)).

समर्थित आवृत्त्या (Python, एमुलेटर API levels, iOS, Xcode, Maestro, Playwright, Claude Code) आणि अपडेट कसे करायचे: [docs/support.md](../../docs/support.md). काढून टाकण्यासाठी रिपॉझिटरी आणि त्याचे secrets हटवा; रिपोर्ट, निष्कर्ष आणि compile केलेले flows त्याशिवायही वाचता येतात ([सोडण्याचा खर्च](../../docs/support.md#exit-cost)).

## हे काय करते

प्रत्येक persona तुमचे ॲप एखाद्या नवीन वापरकर्त्यासारखे फिरून पाहतो आणि वाटेत काय अडते ते क्रमांकित स्क्रीनशॉटसह कळवतो. एक रन एखादे फीचर सुरुवातीपासून शेवटपर्यंत चालवू शकतो, बग रिपोर्ट पुन्हा करून पाहू शकतो, सुधारणा रिपोर्ट लिहू शकतो, दोन आवृत्त्यांची तुलना करू शकतो किंवा फोनवर वेबसाइट टेस्ट करू शकतो. प्रत्येक रनमध्ये एकच वापर, वरच्या इनपुटने ठरवलेला.

<details>
<summary>सहा वापर, एकेक करून</summary>

| वापर | तुम्हाला काय मिळते |
|---|---|
| **नवीन वापरकर्त्यांसारखे फिरणे** (डिफॉल्ट) | प्रत्येक persona आपले ध्येय गाठण्याचा प्रयत्न करतो आणि वाटेत काय अडते ते क्रमांकित स्क्रीनशॉटसह कळवतो. |
| **एक फीचर सुरुवातीपासून शेवटपर्यंत** | तुमचा brief प्रत्येक एजंटला संपूर्ण प्रक्रियेतून नेतो: टॅप, स्वाइप, टायपिंग, ॲप पुन्हा उघडणे, deep links. [AnkiDroid च्या brief ला](../../briefs/ankidroid.md) नवीन कार्डचे Back फील्ड कीबोर्डमागे लपलेले सापडले. |
| **बग रिपोर्ट पुन्हा करून पाहणे** | प्रत्येक फोन हो, नाही किंवा अस्पष्ट असे उत्तर देतो, स्क्रीनशॉटसह ([brief](../../briefs/reproduce.md)). |
| **सुधारणा रिपोर्ट मिळवणे** | प्रत्येक persona कुठे अडखळला, त्याला काय अपेक्षित होते, आधी काय बदलायचे ([brief](../../briefs/improve.md)). |
| **दोन आवृत्त्यांची तुलना** | तेच personas दोन branches किंवा builds वर, मग ध्येये, गुण आणि समस्यांचे एक टेबल ([कसे](../../docs/compare-versions.md)). |
| **फोनवर वेबसाइट टेस्ट** | तेच personas फोनच्या ब्राउझरमध्ये, कोणत्याही साइटवर किंवा वेब ॲपवर. हे मोफत Linux runners वर चालते ([configuration](../../docs/configuration.md)). |

</details>

कोणतेही Anthropic-compatible मॉडेल चालते, Claude Haiku पासून OpenRouter, DeepSeek, Kimi, GLM, MiniMax किंवा Qwen पर्यंत; निष्कर्ष तितकेच चांगले असतात जितके मॉडेल स्क्रीनशॉट वाचू शकते ([docs/cheaper-models.md](../../docs/cheaper-models.md)). Maestro किंवा Appium तुम्ही लिहिलेल्या टेस्ट चालवतात; हे एजंट असे काहीतरी शोधतात ज्याची टेस्ट करायचा कोणी विचारच केला नाही ([तुलना](../../docs/compare.md)).

## प्रत्येक स्क्रीन एकाच नकाशावर

<a href="https://pierridotite.github.io/mobile-agent-testers/"><img src="../../assets/dashboard.png" alt="LocalSend चा नकाशा: प्रत्येक स्क्रीन एक कार्ड, लाँचपासून डावीकडून उजवीकडे वाचायचे, प्रत्येक टेस्टरसाठी एक रंगीत रेषा, फक्त रोबोट गेला तिथे तुटक रेषा, उजवीकडे एक overview" width="100%"></a>

टेस्टर ज्या ज्या स्क्रीनवर पोहोचले त्या सगळ्या, प्रत्येकाचा मार्ग त्याच्या स्वतःच्या रंगात आणि त्यांनी कुठे टॅप केले त्याचा heat map. Device मेनूमधून एखादे डिव्हाइस निवडा म्हणजे स्क्रीन त्याच आकारात (फोन किंवा टॅबलेट) आणि त्याच्याच heat map सह दिसतात. एखाद्या स्क्रीनवर टिप्पणी करा, किंवा तिच्यावरील चुकीच्या गोष्टीला एक check बनवा.

<p align="center"><a href="https://pierridotite.github.io/mobile-agent-testers/"><picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/demo-try-dark.svg"><img src="../../assets/demo-try-light.svg" alt="ब्राउझरमध्ये लाइव्ह डेमो वापरून पहा" width="190" height="54"></picture></a></p>

तुमच्या स्वतःच्या रनवर: `python3 scripts/dashboard.py runs/<id>`. हे तुमच्या मशीनवर चालते आणि निकाल तिथून बाहेर जात नाहीत ([docs/dashboard.md](../../docs/dashboard.md)).

## प्रत्येक बग एक टेस्ट बनतो

बग शोधणारा टेस्टर असा मार्ग घेतो जो कोणतीही स्क्रिप्ट लिहिली नसती. प्रत्येक Android टेस्टर तो मार्ग trace म्हणून जपतो, प्रत्येक टॅपला बोटाखाली असलेल्या घटकाचे नाव दिलेले असते. `-f replay_path=true` दिल्यावर तोच मार्ग एजंटनंतर लगेच त्याच फोनवर मॉडेलशिवाय पुन्हा चालतो. नकाशावर जोडलेला check त्या बगला टेस्टचा भाग बनवतो: बग असेपर्यंत replay `bug` म्हणतो आणि तो गेल्यावर `fixed` ([docs/replay.md](../../docs/replay.md)).

traces Explore-Compile-Replay (ECR) चे पालन करतात, माझा खुला फॉरमॅट जो एजंटच्या मार्गाचे [Maestro](https://maestro.dev) flow मध्ये compile करतो. सध्या फक्त Android. ECR ची स्वतःची repository आणि एक paper आहे, जे याच टेस्टरनी LocalSend वर नोंदवलेल्या traces वर मोजले आहे: घातलेली कोणतीही regression हिरव्यावर संपली नाही, आणि बदललेल्या टेक्स्टमुळे तुटलेल्या 26 पैकी 25 traces साठी एका पायरीची दुरुस्ती स्वीकारली गेली.

<p align="center">
<a href="https://doi.org/10.5281/zenodo.24565285"><picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/paper-button-dark.svg"><img src="../../assets/paper-button-light.svg" alt="Read the ECR paper on Zenodo" width="250" height="40"></picture></a>
<a href="https://github.com/pierridotite/explore-compile-replay"><picture><source media="(prefers-color-scheme: dark)" srcset="../../assets/ecr-repo-button-dark.svg"><img src="../../assets/ecr-repo-button-light.svg" alt="Open the ECR repository on GitHub" width="250" height="40"></picture></a>
</p>

<details>
<summary>paper चा संदर्भ द्या (BibTeX)</summary>

```bibtex
@misc{raffalli2026ecr,
  title     = {Explore, Compile, Replay: Turning Persona-Driven Agent Explorations into Deterministic Tests},
  author    = {Raffalli, Pierre},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24565285},
  url       = {https://doi.org/10.5281/zenodo.24565285},
  note      = {Preprint}
}
```

</details>

## खरे रन

ओपन-सोर्स ॲप्स, काहीही मुद्दाम ठेवलेले नाही. [LocalSend](https://github.com/localsend/localsend) (Flutter, 100k stars) वर 14 भाषांमधील 20 फोनना 69 मिनिटांत 46 वेगवेगळे बग सापडले, $4.62 च्या मॉडेल वापरात. त्यातील एक blocker आहे: सर्वात मोठ्या टेक्स्ट साइझवर स्वीडिश भाषेतील iPhone SE वर तुम्ही टेक्स्ट मेसेज पाठवूच शकत नाही.

<details>
<summary>तीन रन: LocalSend, AnkiDroid, Flutter चा animations नमुना</summary>

| ॲप | फोन | एजंटना काय सापडले | वेळ, मॉडेल वापर |
|---|---|---|---|
| [LocalSend](https://github.com/localsend/localsend) (Flutter, 100k stars) | 20: 10 Android, 10 iOS, 14 भाषा | 46 वेगवेगळे बग, 1 blocker: सर्वात मोठ्या टेक्स्ट साइझवर स्वीडिश iPhone SE वर टेक्स्ट मेसेज पाठवताच येत नाही | 69 मिनिटे, $4.62 |
| [AnkiDroid](https://github.com/ankidroid/Anki-Android) (Kotlin, 12k stars, release APK) | 10 Android | 43 वेगवेगळ्या समस्या, त्यात 200% फॉन्टवर अर्धी कापलेली answer बटणे आणि तीन भाषांमध्ये इंग्रजीतच राहिलेले "Get started" | 10 मिनिटांपेक्षा कमी, $4.69 |
| [Flutter चा animations नमुना](https://github.com/flutter/packages/tree/main/packages/animations/example) | 1 Android, 1 iOS | तीच टायपो, दोन्ही एजंटनी स्वतंत्रपणे नोंदवलेली, आणि dark mode कडे दुर्लक्ष करणारे ॲप | 19 मिनिटे, $0.47 |

</details>

LocalSend च्या 46 पैकी 34 बगांचा टेक्स्ट साइझ किंवा accessibility शी काहीही संबंध नव्हता: तुटलेले flows, गुपचूप अयशस्वी होणाऱ्या क्रिया, गहाळ भाषांतरे, टॅबलेट layouts. स्क्रीनशॉट, प्रत्येक निष्कर्ष आणि ते पुन्हा चालवण्याच्या कमांड: [docs/examples.md](../../docs/examples.md).

**तुमचे स्वतःचे ॲप टेस्ट केले?** [ते या यादीत जोडा](https://github.com/pierridotite/mobile-agent-testers/issues/new?template=show-your-app.yml): ॲप, फोन, एजंटना काय सापडले, आणि एक सार्वजनिक लिंक (तुमचा रन, किंवा ॲपच्या repository मध्ये तुम्ही उघडलेला issue). ज्या ॲप्सचा बग त्यांच्या डेव्हलपर्सना कळवला गेला आहे ते आधी येतात. यादीत आल्यावर तुमच्या README मध्ये [बॅज](../../docs/share.md#the-badge) लावा.

## योगदान

[Issues घेण्यासाठी तयार आहेत](https://github.com/pierridotite/mobile-agent-testers/issues/9), त्यातील काही [good first issues](https://github.com/pierridotite/mobile-agent-testers/labels/good%20first%20issue): नवीन personas, दुसरे agent CLI, GitLab CI, भाषांतरे. तुम्ही जो घ्याल त्यावर टिप्पणी करा म्हणजे दोन जण एकच गोष्ट बनवणार नाहीत. [CONTRIBUTING.md](../../CONTRIBUTING.md) सांगते की प्रत्येक काम कुठून सुरू होते आणि ते ऑफलाइन कसे टेस्ट करायचे. Pull request merge झाला, किंवा तुमच्या ॲपवर चालवले? [तुमचे काम दाखवा](../../docs/share.md).

## टीमसाठी hosted आवृत्ती (विचाराधीन)

इथला workflow मोफत, ओपन सोर्स आणि पूर्ण राहील. मी खाजगी ॲप्स असलेल्या टीमसाठी एका hosted आवृत्तीचा विचार करत आहे: macOS runners समाविष्ट (खाजगी रिपॉझिटरीवर GitHub प्रत्येक macOS मिनिट दहा पट मोजते) आणि रिपोर्ट संपूर्ण टीमसोबत, product managers सकट, शेअर करण्यासाठी एक वेब डॅशबोर्ड.

हे तुमच्या टीमच्या उपयोगी पडेल का? [तीन प्रश्नांची उत्तरे द्या](https://github.com/pierridotite/mobile-agent-testers/issues/new?template=teams.yml) किंवा [मला LinkedIn वर लिहा](https://www.linkedin.com/in/pierre-raffalli/). तुमच्या ॲपवर आधीच चालवले? [त्याला काय सापडले आणि काय अडले ते सांगा](https://github.com/pierridotite/mobile-agent-testers/issues/new?template=usage-feedback.yml).

## Star history

<a href="https://star-history.com/#pierridotite/mobile-agent-testers&Date"><picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=pierridotite/mobile-agent-testers&type=Date&theme=dark"><img src="https://api.star-history.com/svg?repos=pierridotite/mobile-agent-testers&type=Date" alt="Star History Chart"></picture></a>

## श्रेय

[Claude Code](https://docs.claude.com/en/docs/claude-code) ·
[AXe](https://github.com/cameroncooke/axe) ·
[android-emulator-runner](https://github.com/ReactiveCircus/android-emulator-runner)

## योगदानकर्ते

योगदान दिलेल्या सर्वांचे आभार. मदत करायची आहे? [इथून सुरुवात करा](../../CONTRIBUTING.md).

<a href="https://github.com/pierridotite/mobile-agent-testers/graphs/contributors"><img src="https://contrib.rocks/image?repo=pierridotite/mobile-agent-testers" alt="Contributors" /></a>

Pierre Raffalli ने बनवले · [LinkedIn](https://www.linkedin.com/in/pierre-raffalli/) · [GitHub](https://github.com/pierridotite) · MIT license
