# Impulso — Agenda Inteligente

PWA responsiva para organização de atividades, pronta para Vercel ou Firebase Hosting. A autenticação é gerenciada pelo Firebase Authentication e os dados são sincronizados pelo Cloud Firestore.

## Recursos

- Cadastro e login com e-mail e senha
- Verificação obrigatória do endereço de e-mail
- Recuperação segura de senha
- Sessão persistente e ID Token gerenciados pelo Firebase Auth
- Atividades isoladas pelo `uid` autenticado
- Sincronização em tempo real pelo Firestore
- Regras de autorização e validação de campos
- Firebase App Check com reCAPTCHA v3
- Agenda, busca, filtros, prioridades, categorias e notas
- Dashboard e estatísticas calculados somente com dados reais
- PWA instalável no iPhone e Android
- Lembrete nativo no Calendário do celular 15 minutos antes da tarefa
- Cabeçalhos HTTP de segurança para Vercel e Firebase Hosting

## Arquitetura de segurança

As senhas nunca são gravadas no código, `localStorage`, Firestore ou JWT. Elas são enviadas diretamente ao Firebase Authentication por HTTPS. Depois do login, o SDK mantém a sessão e recebe ID Tokens assinados e temporários.

Os documentos seguem esta estrutura:

```text
users/{uid}
users/{uid}/tasks/{taskId}
```

As regras em `firestore.rules` exigem usuário autenticado, e-mail verificado e correspondência entre `request.auth.uid` e o `{uid}` do caminho. Também validam tamanho, tipo e valores permitidos em cada campo.

## Configurar o Firebase

### 1. Criar e registrar o projeto

1. Acesse <https://console.firebase.google.com>.
2. Crie um projeto.
3. Em **Configurações do projeto → Seus aplicativos**, adicione um aplicativo Web.
4. Copie os valores do objeto `firebaseConfig` para `firebase-config.js`.
5. Mantenha também `appCheckSiteKey`, preenchido na etapa de App Check abaixo.

A configuração Web do Firebase é pública. A segurança é fornecida pelo Authentication, App Check e pelas regras do Firestore. Nunca adicione uma chave de conta de serviço ao repositório.

### 2. Ativar autenticação

1. Abra **Authentication → Sign-in method**.
2. Ative **E-mail/senha**.
3. Em **Settings → Authorized domains**, adicione o domínio de produção da Vercel.
4. Personalize os modelos de verificação de e-mail e recuperação de senha.
5. Ative uma política de senha forte e a proteção contra enumeração de e-mails.

O aplicativo exige ao menos oito caracteres no cliente. Configure no Firebase uma política mais forte conforme a necessidade do projeto.

### 3. Criar o Firestore

1. Abra **Firestore Database → Create database**.
2. Escolha o modo de produção.
3. Selecione a região mais próxima dos usuários.
4. Não crie coleções manualmente; elas surgem após os cadastros e atividades.

### 4. Configurar App Check

1. No console do reCAPTCHA, crie uma chave reCAPTCHA v3 para os domínios do aplicativo.
2. Em **Firebase → App Check**, registre o aplicativo Web usando o provedor reCAPTCHA.
3. Copie a chave pública do site para `appCheckSiteKey` em `firebase-config.js`. A chave secreta deve ser informada somente ao Firebase e nunca adicionada ao repositório.
4. Primeiro acompanhe as métricas; quando requisições legítimas estiverem aparecendo como válidas, habilite a imposição do App Check para Firestore e Authentication.

### 5. Publicar regras e índices

Instale a CLI e autentique:

```powershell
npm install -g firebase-tools
firebase login
firebase use --add
```

Selecione o projeto criado e publique a segurança do banco:

```powershell
firebase deploy --only firestore:rules,firestore:indexes
```

## Publicar a interface

### Vercel

O repositório pode continuar conectado à Vercel. Cada atualização da branch `main` gera um deploy. Depois de preencher `firebase-config.js`, faça commit e push. Confirme que o domínio final consta nos domínios autorizados do Firebase Authentication e na configuração do reCAPTCHA Enterprise.

### Firebase Hosting

Se preferir hospedar tudo no Firebase:

```powershell
firebase deploy --only hosting
```

O arquivo `firebase.json` já contém a configuração da PWA, rewrite para `index.html`, exclusões e cabeçalhos de segurança.

## Executar localmente

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe server.py
```

Acesse <http://127.0.0.1:8000>. Adicione `localhost` aos domínios autorizados do Firebase durante o desenvolvimento.

## Instalar no iPhone

1. Abra o endereço HTTPS de produção no Safari.
2. Toque em **Compartilhar**.
3. Escolha **Adicionar à Tela de Início**.
4. Abra o Impulso pelo ícone instalado.

Para receber um lembrete gratuito mesmo com o app fechado, toque no sino da tarefa e confirme a inclusão do evento no Calendário. O arquivo de calendário inclui um alarme 15 minutos antes do horário cadastrado.

## Arquivos principais

```text
index.html                 Interface e integração Firebase
firebase-config.js         Configuração pública do aplicativo Web
firestore.rules            Autorização e validação do banco
firestore.indexes.json     Índices do Firestore
firebase.json              Deploy do Firebase
vercel.json                Cabeçalhos de segurança da Vercel
manifest.json              Manifesto da PWA
service-worker.js          Cache do aplicativo
icons/                     Ícones da instalação
```

## Checklist de produção

- [ ] Preencher todos os valores de `firebase-config.js`
- [ ] Ativar E-mail/senha no Firebase Authentication
- [ ] Configurar domínio autorizado da Vercel
- [ ] Ativar política de senha e proteção contra enumeração
- [ ] Criar Firestore em modo de produção
- [ ] Publicar `firestore.rules` e índices
- [ ] Configurar e impor App Check após validar métricas
- [ ] Testar cadastro, verificação, login, recuperação e logout
- [ ] Testar criação, atualização e exclusão entre dois usuários diferentes
- [ ] Instalar a PWA no Safari do iPhone

## Observação

O projeto não contém credenciais administrativas nem chaves privadas. Caso seja criado um backend privilegiado no futuro, os ID Tokens deverão ser verificados pelo Firebase Admin SDK antes de qualquer operação.
