# UniSpend

- The app is a phone app (Expo) under `expo/`; there is no web app or backend. Why: the user asked for an iPhone and Android app with data kept on the phone.
- All app data lives in one on-device store, `expo/lib/store.tsx` (AsyncStorage). Why: the user chose on-phone data over online accounts; moving to accounts means replacing this one module.
- Money rules (balance, budget use, alerts, CSV) are pure functions in `expo/lib/finance.ts`, tested with `bun test` from `expo/`. Why: screens stay thin and rules stay testable.
- The bottom bar is a custom `tabBar` on `expo-router/js-tabs` (`expo/components/app/TabBar.tsx`), not `NativeTabs`. Why: the user's design fixes the bar's look.
