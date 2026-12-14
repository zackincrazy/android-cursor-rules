
---

### ANDROID

## 3-A｜GitHub README（`android-cursor-rules/README.md`）

```markdown
# Cursor Rules for Android

> `.cursor/rules` that make Cursor write modern Android — Kotlin 2.0, Jetpack Compose, Hilt, Coroutines/Flow, and clean architecture that survives code review.

<![License>](LICENSE) <!<Android>> <!<Cursor>>

---

##  Free vs  Pro

| Rule Set | Free (this repo) | Pro ($59) |
|----------|------------------|-----------|
| Core Kotlin style rules |  |  |
| Jetpack Compose conventions |  |  |
| MVVM + UDF structure |  |  |
| Coroutines & Flow rules |  |  |
| Null safety enforcement |  |  |
| Error handling (Result/sealed) |  |  |
| Unit + Compose test generation |  |  |
| Hilt / Koin DI rules |  |  |
| Room + Paging 3 rules |  |  |
| Play Billing (IAP/subscription) |  |  |
| AdMob / revenue rules |  |  |
| Health Connect / Wear OS rules |  |  |
| R8 / ProGuard + CI rules |  |  |
| Lifetime updates |  |  |

> **Android Cursor Rules Pro** — $59
> 35+ rule files covering Kotlin 2.0, Compose, Hilt, and Play Billing.
> **<Get it on Gumroad →>**
>
> Also available in the **[All-Platforms Bundle — $99](link)** (Flutter + iOS + Android, save $78)

---

##  What This Fixes

Without rules, Cursor generates:
- XML layouts when you asked for Compose
- `AsyncTask` / `Thread` instead of Coroutines
- `LiveData` observers that leak
- ViewModels doing network calls directly
- Missing `viewModelScope` cleanup
- Java-style null handling in Kotlin

With these rules, Cursor generates:
- Kotlin 2.0 + Compose Material 3
- `StateFlow` / `SharedFlow` unidirectional data flow
- Hilt DI with proper module scoping
- Coroutines with structured concurrency
- Clean architecture (data / domain / presentation)
- Room + Paging 3 patterns

---

##  Installation (Free)

```bash
git clone https://github.com/yourname/android-cursor-rules.git .cursor/rules
