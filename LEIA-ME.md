# Vocal 1.1 · projeto Android

Afinador e coach vocal. Analisa a voz cantada e mostra erros, dados da voz, potencial,
classificação vocal e exercícios personalizados. Funciona offline. Os dados ficam no celular.

## Gerar o APK no Android Studio

1. Extraia o zip e abra o Android Studio.
2. **File → Open** e selecione a pasta `Vocal` (a que contém `settings.gradle`).
3. Aguarde a sincronização do Gradle. Na primeira vez ele baixa o Gradle 8.9 e o plugin Android,
   então precisa de internet e leva alguns minutos.
   - Se aparecer "SDK not found", aceite instalar o **Android SDK 34**
     (Tools → SDK Manager → Android 14.0 / API 34).
   - Se pedir versão do Java, use a JDK embutida do Studio:
     Settings → Build Tools → Gradle → Gradle JDK → *jbr-17* (ou superior).
4. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
5. Clique em **locate** no aviso que aparece. O arquivo é `app/build/outputs/apk/debug/app-debug.apk`.
6. Passe o APK para o celular e instale. O Android vai pedir para permitir "fontes desconhecidas".
   Também dá para ligar o celular no PC (com depuração USB) e clicar em ▶ Run.

Na primeira abertura, o app mostra a tela **Permitir microfone**: toque no botão e escolha "Permitir" na janela do Android. Se tiver negado antes, o botão vira **Abrir configurações** e leva direto à tela de permissões do app.

## Alternativa: GitHub (sem instalar nada)

Envie o conteúdo da pasta (incluindo `.github`) para um repositório. A aba **Actions** gera o
`Vocal.apk` em *Artifacts*, como no Forge RPG.

## Testar no computador

Abra `app/src/main/assets/index.html` pelo Chrome através de um servidor local
(por exemplo: `python -m http.server` dentro da pasta assets, e acesse http://localhost:8000).
O microfone só é liberado em https ou localhost.

## Como usar

- **Afinador**: ative o microfone e segure uma nota. O ponteiro fica verde quando você está afinado (±10 cents).
- **Análise**: grave de 20 a 60 s cantando sem playback. Recebe nota geral, notas por área, gráfico de afinação,
  dados da voz, erros, pontos fortes, exercícios, potencial e o ajuste de tom das músicas.
- **Treino**: faça primeiro o **Teste de extensão**. Depois Nota alvo, Escala e Sustentação usam a sua faixa.
- **Perfil**: classificação vocal, evolução das notas e ajustes (tema, Dó-Ré-Mi, A4, sensibilidade).

Use fones de ouvido se o som de referência atrapalhar a detecção. Em ambiente com ruído, diminua a sensibilidade.
