# MediaCompressorApp (Android)

Aplicativo Android em Kotlin + Jetpack Compose para detectar vídeos e GIFs em uma pasta selecionada, comprimi-los preservando a qualidade visual, salvar os arquivos comprimidos e excluir os originais após validação.

## Como gerar o APK direto na nuvem (GitHub Actions, sem PC)

1. Crie uma conta gratuita em `github.com` e crie um novo repositório (pode ser público ou privado).
2. Extraia este `.zip` no celular (ou envie a pasta descompactada) e faça upload de **todos os arquivos e pastas** (incluindo a pasta oculta `.github/workflows/build-apk.yml`) para a raiz do repositório.
3. No GitHub, abra a aba **Actions**.
4. Clique no workflow **Compilar APK** (se não iniciar sozinho, toque em **Run workflow**).
5. Quando ficar verde, role até **Artifacts** e baixe `app-debug-apk` — dentro dele estará o seu `app-debug.apk` pronto para instalar no Android.

## Como gerar o APK no Android Studio (opcional, no PC)

1. Extraia este `.zip` e abra a pasta `MediaCompressorApp` no **Android Studio**.
2. Aguarde o Gradle sincronizar.
3. Clique em **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
