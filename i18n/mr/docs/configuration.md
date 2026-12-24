# तुमचे स्वतःचे ॲप टेस्ट करा

[English](../../../docs/configuration.md) · [简体中文](../../zh-CN/docs/configuration.md) · [日本語](../../ja/docs/configuration.md) · [Español](../../es/docs/configuration.md) · [Português](../../pt-BR/docs/configuration.md) · [Tiếng Việt](../../vi/docs/configuration.md) · [Türkçe](../../tr/docs/configuration.md) · [Deutsch](../../de/docs/configuration.md) · [हिन्दी](../../hi/docs/configuration.md) · [한국어](../../ko/docs/configuration.md) · [العربية](../../ar/docs/configuration.md) · [Русский](../../ru/docs/configuration.md) · [Bahasa Indonesia](../../id/docs/configuration.md) · [Italiano](../../it/docs/configuration.md) · [Svenska](../../sv/docs/configuration.md) · [Polski](../../pl/docs/configuration.md) · [Shqip](../../sq/docs/configuration.md) · [繁體中文](../../zh-TW/docs/configuration.md) · मराठी

```bash
gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app \
  -f android_personas=anna,malik -f ios_personas=clara,jonas
```

| इनपुट | |
|---|---|
| `source_repo`, `ref` | ॲपचा रिपो आणि branch (रिकामे = हाच रिपो). खाजगी रिपो: फक्त-वाचण्याचा `SOURCE_REPO_TOKEN` secret जोडा |
| `app_dir`, `app_id` | ॲपचे फोल्डर, Android package / iOS bundle id (दुसरा platform वेगळा id वापरत असेल तर तो त्याच्या बनवलेल्या ॲपमधून वाचला जातो) |
| `android_personas`, `ios_personas` | [personas.json](../../../personas.json) मधील ids, प्रत्येकी एक फोन, `all`, किंवा एखादा platform वगळायचा असेल तर `none`. 20 तयार आहेत: 14 भाषा, उजवीकडून डावीकडे, टॅबलेट, लहान ते सर्वात मोठ्या accessibility साइझपर्यंत टेक्स्ट, वाढवलेला contrast, कमी केलेली motion, रंगांधळेपणाचा filter आणि बेभरवशाचे नेटवर्क |
| `brief` | एजंटसाठी सूचना: फिरून पाहण्यासाठी [AGENT_BRIEF.md](../../../AGENT_BRIEF.md), सुधारणा रिपोर्टसाठी [briefs/improve.md](../../../briefs/improve.md), [डॅशबोर्ड](../../../docs/dashboard.md) च्या नकाशासाठी प्रत्येक स्क्रीन शोधणारा [briefs/map.md](../../../briefs/map.md), किंवा एखाद्या फीचरसाठी तुमचा स्वतःचा |
| `bug_report` | फिरण्याऐवजी पुन्हा करून पाहायचा बग: एक issue (`owner/repo#123` किंवा त्याचा URL) किंवा पायऱ्या टेक्स्ट म्हणून. प्रत्येक एजंट तो स्वतःच्या डिव्हाइसवर करून पाहतो ([briefs/reproduce.md](../../../briefs/reproduce.md)) |
| `web_personas`, `web_url` | web personas चे ids (`tom`, `amelie`, `lena`, `arjun`), `all`, किंवा `none` (डिफॉल्ट), आणि टेस्ट करायच्या साइटचा पत्ता. बाकीचे platforms त्यांच्या डिफॉल्टवर राहतात, म्हणून फक्त web च्या रनसाठी `android_personas=none` आणि `ios_personas=none` ठेवा. |
| `model`, `llm_base_url` | डिफॉल्ट `sonnet`, कमी खर्चासाठी `haiku`, किंवा कोणताही Anthropic-compatible API ज्याची key `LLM_API_KEY` secret मध्ये आहे, किंवा प्रत्येक platform वर Codex CLI साठी `OPENAI_API_KEY` secret सह `codex:<model>`, किंवा प्रत्येक platform वर Gemini CLI साठी `GEMINI_API_KEY` secret सह `gemini:<model>`, किंवा प्रत्येक platform वर OpenCode साठी `LLM_API_KEY` secret सह `opencode:<provider>/<model>` ([docs/cheaper-models.md](../../../docs/cheaper-models.md)) |
| `framework` | `auto` (डिफॉल्ट) किंवा खालीलपैकी एक framework सक्तीने |
| `android_build` + `apk_path`, `ios_build` + `ios_app_path` | तुमची स्वतःची build कमांड, किंवा आधीच बनवलेल्या ॲपचे download (मार्ग `app_dir` पासून मोजले जातात) |
| `build_args` | दोन्ही platforms च्या आपोआप होणाऱ्या build साठी अधिकचे arguments, जसे Flutter साठी `--dart-define=API_URL=https://staging.example.com` (बाकीच्यांसाठी Gradle आणि xcodebuild arguments). Keys एका `BUILD_ARGS` secret मध्ये ठेवा: सार्वजनिक रिपोवर run inputs सर्वांना दिसतात. ॲपचा स्वतःचा build कोडही तो secret वाचू शकतो, म्हणून कमी काळ टिकणारी किंवा staging key वापरा, कधीही दीर्घकाळ टिकणारी नाही |
| `block_hosts` | टेस्टदरम्यान बंद केलेले analytics hosts |
| `record_video` | प्रत्येक फोनचे स्क्रीन रेकॉर्डिंग, रिपोर्टसोबत encrypted |
| `replay_path` | प्रायोगिक, Android: प्रत्येक एजंटनंतर त्याचा मार्ग त्याच फोनवर मॉडेलशिवाय पुन्हा चालवला जातो ([docs/replay.md](../../../docs/replay.md)) |
| `replay_traces`, `replay_times` | प्रायोगिक, Android: एजंट नाही. रिपोच्या एका फोल्डरमध्ये जपलेले traces प्रत्येकी `replay_times` वेळा (डिफॉल्ट 20) प्रत्येक persona च्या फोनवर, मॉडेलशिवाय पुन्हा चालवले जातात ([docs/replay.md](../../../docs/replay.md#replay-kept-traces-many-times)) |
| `map` | प्रायोगिक, Android: आधी प्रत्येक स्क्रीनचा नकाशा. `robot`: मॉडेलशिवायचा रोबोट, मोफत. `robot+agent`: रोबोट, मग फक्त तो पार करू न शकलेल्या फॉर्मसाठी एजंट. `robot+haiku`: तसेच, आधी Haiku आणि Haiku ला काहीच नवीन उघडता आले नाही तरच तुमचे मॉडेल. `changes`: मॉडेल नाही, जपलेल्या नकाशापासून काय बदलले ते, आणि जपलेले traces एकदा पुन्हा चालवलेले. एक persona वापरा ([docs/dashboard.md](../../../docs/dashboard.md)) |

**काहीही न करता चालते** (आपोआप ओळखले जाते):

| Framework | Android | iOS Simulator |
|---|---|---|
| Flutter | `flutter build apk --debug` | `flutter build ios --simulator` |
| React Native / Expo | Gradle release | Xcode, arm64 |
| नेटिव्ह Kotlin / Java, Swift / Objective-C | Gradle debug | Xcode, arm64 |
| Kotlin Multiplatform | Gradle debug | iOS ॲपचा Xcode project |
| Capacitor / Ionic | `cap sync` नंतर Gradle debug | `cap sync` नंतर Xcode |
| NativeScript (beta) | `ns build android` (debug) | `ns build ios` (simulator) |
| .NET MAUI (beta) | `dotnet publish` | `iossimulator-arm64` साठी `dotnet build` |
| इतर काहीही | `android_build` + `apk_path` | `ios_build` + `ios_app_path` |

एजंट स्क्रीनशॉट आणि accessibility tree वरून स्क्रीन वाचतात, त्यामुळे कोणतेही UI
toolkit चालते. नाव दिलेले widgets (Flutter `Semantics`, `contentDescription`,
`accessibilityLabel`) त्यांना टॅप करण्यासाठी अधिक अचूक जागा देतात.
