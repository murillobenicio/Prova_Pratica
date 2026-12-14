# Prova prática de desenvolvimento mobile

Atividade acadêmica com navegação por abas, telas de conteúdo e calculadora da fórmula de Bhaskara.

## Compatibilidade

**🟡 Requer revisão de uma tela.** Expo SDK 50 (`~50.0.14` no manifesto e `50.0.14` no lockfile), React Native `0.73.6`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=18`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

O ponto de entrada carrega `App.js` e o React Navigation. O plugin `expo-router` também está configurado. Em `screens/sobre.js`, `Perfil` importa `../` e é passado como imagem. Esse caminho aponta para a raiz do pacote e não identifica um arquivo de imagem. Em `router.js`, a rota inicial `Home` não corresponde ao nome registrado `Início`.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Prova_Pratica.git
cd Prova_Pratica
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 50 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Teste primeiro as abas e a tela Sobre. Para recuperar a tela, use um arquivo de imagem real e ajuste o nome da rota inicial. As pastas `android/` e `ios/` estão versionadas; preserve suas personalizações em uma migração.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
