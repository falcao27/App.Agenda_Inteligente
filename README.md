# Impulso — Agenda Inteligente

PWA mobile-first para organização de atividades, com autenticação segura, sincronização em tempo real e instalação no celular.

## Recursos

- Cadastro, login, verificação de e-mail e recuperação de senha
- Acesso de demonstração sem cadastro
- Criação, edição, conclusão e exclusão de tarefas
- Categorias, prioridades, datas, horários e notas
- Agenda semanal, busca e filtros
- Dashboard de produtividade com dados reais
- Lembrete no Calendário do celular 15 minutos antes
- Sincronização em tempo real e isolamento por usuário
- Instalação como PWA no iPhone e Android

## Ferramentas utilizadas

- HTML5, CSS3 e JavaScript
- Firebase Authentication
- Cloud Firestore e Security Rules
- Firebase App Check com reCAPTCHA v3
- Web App Manifest e Service Worker
- Vercel, Git e GitHub

## Diferenciais

- Interface mobile-first com experiência semelhante a app nativo
- Segurança com ID Tokens, e-mail verificado e regras por `uid`
- Nenhuma senha armazenada no código ou banco de dados
- Atualização dos dados em tempo real entre dispositivos
- Proteção contra abuso com Firebase App Check
- Cabeçalhos HTTP de segurança e cache controlado
- Demonstração pública com dados isolados por visitante

## Demonstração

[Acessar o Impulso](https://app-agenda-inteligente-jade.vercel.app/)

Na tela de login, clique em **Acessar demonstração**. Cada visitante recebe uma sessão isolada e começa com a agenda vazia.
