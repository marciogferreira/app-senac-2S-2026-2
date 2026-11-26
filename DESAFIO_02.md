# 🚀 DESAFIO PRÁTICO — REACT NATIVE, EXPO E PUBLICAÇÃO MOBILE

**Disciplina:** Desenvolvimento de Aplicativos Móveis  
**Tecnologias:** React Native, Expo e JavaScript  
**Nível:** Intermediário  
**Modalidade:** Individual

## 🎯 1. Objetivo

Desenvolver um aplicativo mobile simples utilizando React Native e Expo, contendo três telas: Index, Login e Dashboard.

Além do desenvolvimento das interfaces, o aluno deverá aprender a utilizar a plataforma **Expo.dev** para vincular seu projeto, configurar o EAS, gerar um APK e publicar atualizações do aplicativo.

O principal objetivo é conhecer o processo que transforma um projeto React Native em um aplicativo que pode ser instalado e atualizado em um dispositivo Android.

## 📱 2. Requisitos do aplicativo

Todos os alunos deverão desenvolver o mesmo fluxo de navegação.

### Tela 1 — Index

Desenvolva uma tela inicial contendo:

- Nome do aplicativo: MyApp Mobile.
- Logotipo ou ícone.
- Texto de apresentação.
- Botão "Começar agora".
- Layout organizado e moderno.

Ao clicar no botão, o usuário deverá ser direcionado para a tela de Login.

### Tela 2 — Login

Desenvolva uma tela de autenticação contendo:

- Campo de e-mail.
- Campo de senha.
- Botão Entrar.
- Botão Voltar.

Para este desafio, não será necessário desenvolver uma API ou banco de dados.

Utilize as seguintes credenciais fixas:

| Campo | Valor |
|---|---|
| E-mail | aluno@teste.com |
| Senha | 123456 |

Regras:

- Validar se os campos foram preenchidos.
- Verificar se as credenciais estão corretas.
- Exibir mensagem de erro quando os dados forem inválidos.
- Direcionar para o Dashboard quando o login for realizado com sucesso.

### Tela 3 — Dashboard

Desenvolva uma tela principal contendo:

- Título: Meu Dashboard.
- Saudação: Olá, seja bem-vindo!
- Três cards informativos.
- Botão Sair.

Utilize os seguintes indicadores:

| Indicador | Valor |
|---|---:|
| Projetos | 12 |
| Atividades | 25 |
| Concluídas | 18 |

O botão Sair deverá retornar o usuário para a tela Index.

## 🛠️ 3. Etapa 1 — Preparando o ambiente

Instale os seguintes programas:

- Node.js: https://nodejs.org/
- Visual Studio Code: https://code.visualstudio.com/
- Expo Go: disponível na Play Store.

Verifique as instalações:

```bash
node -v
npm -v
```

## 💻 4. Etapa 2 — Criando o projeto

No terminal, execute:

```bash
npx create-expo-app@latest MyAppMobile
```

Entre na pasta:

```bash
cd MyAppMobile
```

Execute o projeto:

```bash
npx expo start
```

Abra o Expo Go no celular e escaneie o QR Code.

## 📂 5. Etapa 3 — Organizando o projeto

Organize o código utilizando a seguinte estrutura:

```text
MyAppMobile/
│
├── assets/
│   ├── images/
│   │   └── logo.png
│   └── icon.png
│
├── src/
│   ├── screens/
│   │   ├── Index.js
│   │   ├── Login.js
│   │   └── Dashboard.js
│   │
│   └── components/
│
├── App.js
├── app.json
├── eas.json
└── package.json
```

As três telas deverão ser desenvolvidas separadamente.

A navegação poderá ser implementada utilizando React Navigation ou estado com `useState`.

## 🎨 6. Etapa 4 — Personalizando o ícone

Crie um ícone para o aplicativo.

Requisitos:

- Dimensão de 1024 x 1024 pixels.
- Formato PNG.
- Identidade visual relacionada ao nome MyApp Mobile.

Salve o arquivo em:

```text
assets/icon.png
```

No arquivo `app.json`, configure:

```json
{
  "expo": {
    "name": "MyApp Mobile",
    "slug": "myapp-mobile",
    "icon": "./assets/icon.png",
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/icon.png",
        "backgroundColor": "#FFFFFF"
      }
    }
  }
}
```

Preserve as demais configurações do projeto.

Atenção: depois de trocar o ícone, será necessário gerar um novo build para visualizar a alteração no aplicativo instalado.

# ☁️ 7. Etapa 5 — Criando uma conta na Expo.dev

Agora começa uma das etapas mais importantes do desafio.

Acesse:

https://expo.dev/

Siga os passos:

1. Clique em Sign Up.
2. Crie uma conta utilizando seu e-mail.
3. Confirme o cadastro, se solicitado.
4. Acesse o painel da Expo.dev.
5. Mantenha sua conta aberta.

## Fazendo login pelo terminal

Dentro da pasta do projeto, execute:

```bash
npx eas-cli@latest login
```

Informe o usuário e a senha cadastrados na Expo.dev.

Verifique se o login foi realizado:

```bash
npx eas-cli@latest whoami
```

O terminal deverá apresentar seu usuário da Expo.

# 🔗 8. Etapa 6 — Publicando o projeto na Expo.dev

Agora vamos vincular nosso aplicativo à plataforma.

Execute:

```bash
npx eas-cli@latest init
```

Esse comando irá criar ou vincular o projeto à sua conta Expo.dev.

Após a execução, verifique o arquivo `app.json`.

Deverá existir uma configuração semelhante a:

```json
{
  "expo": {
    "extra": {
      "eas": {
        "projectId": "SEU-PROJECT-ID"
      }
    }
  }
}
```

O identificador será gerado automaticamente.

## Verificando a publicação

Acesse novamente:

https://expo.dev/

Entre na sua conta e localize o projeto criado.

Você deverá conseguir visualizar as informações do aplicativo no painel.

**Entrega parcial:** apresente uma captura de tela mostrando o projeto cadastrado na Expo.dev.

# 🏗️ 9. Etapa 7 — Configurando o EAS Build

O EAS Build é o serviço responsável por compilar seu aplicativo na nuvem.

Execute:

```bash
npx eas-cli@latest build:configure
```

Esse comando irá configurar o projeto e gerar o arquivo `eas.json`, caso ainda não exista.

Configure o arquivo da seguinte maneira:

```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {}
  }
}
```

## Entendendo a configuração

- `preview`: perfil utilizado para gerar versões de teste.
- `distribution: internal`: distribuição interna do aplicativo.
- `buildType: apk`: solicita a geração de um arquivo APK.
- `production`: perfil destinado à geração de uma versão de produção.

# 📦 10. Etapa 8 — Gerando o APK

Chegou a hora de compilar o aplicativo!

Execute:

```bash
npx eas-cli@latest build --platform android --profile preview
```

O que acontecerá?

1. O projeto será enviado para a nuvem.
2. A Expo preparará o ambiente de compilação.
3. O aplicativo será compilado.
4. Será gerado o arquivo APK.
5. Um endereço para acompanhar o processo será apresentado.

Após a conclusão, acesse o link disponibilizado e faça o download do APK.

**Atividade obrigatória:** instale o APK no seu celular Android e verifique se as três telas estão funcionando corretamente.

# 🔄 11. Etapa 9 — Publicando atualizações com EAS Update

Agora vamos aprender a atualizar um aplicativo sem precisar gerar um novo APK para cada alteração de JavaScript.

Primeiro, configure o sistema de atualização:

```bash
npx eas-cli@latest update:configure
```

Essa configuração poderá modificar o `app.json` e o `eas.json`, adicionando as propriedades necessárias para o EAS Update.

Gere novamente o APK para garantir que ele contenha a configuração de atualizações.

```bash
npx eas-cli@latest build --platform android --profile preview
```

Instale essa nova versão no celular.

## Realizando a primeira atualização

Abra o Dashboard e modifique a mensagem:

De:

```javascript
Olá, seja bem-vindo!
```

Para:

```javascript
Olá! Este aplicativo recebeu uma atualização.
```

Agora publique a alteração:

```bash
npx eas-cli@latest update --branch preview --message "Atualização do Dashboard"
```

A Expo enviará a atualização para a nuvem.

O aplicativo instalado poderá receber essa atualização quando estiver configurado para utilizar a branch correspondente e consultar a atualização, respeitando as políticas de atualização do Expo.

**Importante:** alterações em componentes nativos, permissões ou configurações que afetem o binário exigem uma nova compilação. O EAS Update é destinado às alterações compatíveis com atualizações OTA.

# 🧪 12. Etapa 10 — Checklist de validação

Antes de entregar o desafio, verifique:

### Desenvolvimento

- [ ] Criei o projeto utilizando Expo.
- [ ] Desenvolvi a tela Index.
- [ ] Desenvolvi a tela Login.
- [ ] Desenvolvi a tela Dashboard.
- [ ] Implementei a navegação entre as telas.
- [ ] Implementei a validação do Login.
- [ ] Personalizei o ícone do aplicativo.

### Expo.dev

- [ ] Criei minha conta na Expo.dev.
- [ ] Realizei o login pelo terminal.
- [ ] Executei o comando `eas init`.
- [ ] Localizei meu projeto no painel Expo.dev.
- [ ] Configurei o EAS Build.
- [ ] Gereei meu APK.
- [ ] Instalei o APK no celular.
- [ ] Configurei o EAS Update.
- [ ] Publiquei uma atualização na nuvem.

# 📤 13. Entrega do desafio

Cada aluno deverá entregar:

1. Código-fonte do projeto no GitHub.
2. Usuário da conta Expo.dev.
3. Link do projeto na Expo.dev.
4. Arquivo APK gerado.
5. Captura de tela da Index.
6. Captura de tela do Login.
7. Captura de tela do Dashboard.
8. Captura de tela do build concluído.
9. Captura de tela da atualização publicada pelo EAS Update.

Não compartilhe senhas, tokens ou chaves privadas.


# 🎓 14. Resultado esperado

Ao concluir o desafio, você deverá compreender o fluxo básico de desenvolvimento e distribuição de um aplicativo mobile.

Você terá aprendido a:

- Desenvolver aplicativos com React Native.
- Trabalhar com Expo.
- Criar interfaces e navegação.
- Criar uma conta na Expo.dev.
- Vincular projetos à sua conta.
- Configurar o EAS.
- Gerar APKs na nuvem.
- Instalar aplicativos Android.
- Publicar atualizações utilizando EAS Update.

---

## 🚀 DESAFIO CONCLUÍDO!

Você conseguiu desenvolver um aplicativo, gerar seu APK e publicar atualizações na nuvem utilizando a infraestrutura Expo.

**Agora você conhece um pouco mais sobre o ciclo de vida de uma aplicação mobile!**
