# Mobile_Apps، تطبيقات الموبايل

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| Flutter | كود واحد لأندرويد و iOS، تصميم وأداء قريب من الأصلي | BSD-3-Clause | https://github.com/flutter/flutter |
| React Native | كود واحد بجافاسكريبت، مكونات أصلية | MIT | https://github.com/facebook/react-native |
| Expo | طبقة فوق React Native تسهّل التشغيل والنشر | MIT | https://github.com/expo/expo |

## إمتى تستخدم إيه

- **Flutter**: التصميم والحركة مهمين، أو محتاج أداء ثابت على أجهزة ضعيفة.
- **Expo**: أسرع طريق لتطبيق شغال على الجهاز في نفس اليوم، ومناسب لفريق جافاسكريبت.
- **React Native بدون Expo**: لما تحتاج تحكم كامل في الوحدات الأصلية.

## البدء

```
npx create-expo-app@latest my-app
cd my-app && npx expo start
```

## قاعدة

مفيش تطبيق بيتنشر من غير تجربة على جهاز حقيقي. المحاكي مش كفاية.
