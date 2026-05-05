# Mental Health

Este projeto Android usa Kotlin, Jetpack Compose e Version Catalog do Gradle.

## Como rodar (rápido)

Pré‑requisitos:

Passos:
1) Copie `local.sample.properties` para `local.properties` e ajuste o caminho do SDK.
	- Exemplo (Windows): `sdk.dir=C:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk`
2) No Android Studio: File > Settings > Build Tools > Gradle > Gradle JDK = 17.
3) Build/instalação pelo terminal (PowerShell):

```powershell
.\gradlew.bat clean assembleDebug
.\gradlew.bat :app:installDebug
adb shell am start -n com.example.mentalhealth/.MainActivity
```

Se preferir, rode direto pelo Android Studio (Sync e Run).

## Prerequisites


## First-time setup

1. Clone the repo.
2. Do NOT commit `local.properties`. Each developer needs their own Android SDK path. Use `local.sample.properties` as a template.
3. Open the project in Android Studio and let it sync. If Gradle asks for JDK, select JDK 17.
4. If sync fails due to missing SDK, install it via SDK Manager.

## Build and run


```powershell
# from the project root (PowerShell)
.\gradlew.bat clean assembleDebug
```


```powershell
.\gradlew.bat :app:installDebug
adb shell am start -n com.example.mentalhealth/.MainActivity
```

## Notes


### Troubleshooting

