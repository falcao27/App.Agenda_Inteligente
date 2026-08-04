# Impulso — Agenda Inteligente

Aplicativo web progressivo (PWA) para organizar tarefas pessoais. Possui dashboard de produtividade, agenda semanal, filtros, categorias, prioridades, notas, perfil, autenticação e instalação no celular.

## Funcionalidades

- Login e cadastro de usuários
- Conta pública de demonstração
- Dados separados por usuário (`tenant_id` interno)
- Criação e exclusão de atividades
- Data, horário, categoria, prioridade e notas
- Exibição das notas nos cartões da Agenda
- Conclusão de tarefas e indicadores diários
- Busca e filtros por situação e categoria
- Gráfico semanal e painel de produtividade
- Persistência local no navegador
- PWA instalável, com ícone e modo standalone
- Cache offline por Service Worker
- Layout responsivo para celular

## Acesso de demonstração

Use estas credenciais para testar sem criar uma conta:

```text
E-mail: demo@impulso.app
Senha: demo123
```

## Executar localmente

O projeto inclui uma `.venv` local, mas ela não é versionada no GitHub. Com Python instalado, crie o ambiente e execute o servidor:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe server.py
```

Abra <http://127.0.0.1:8000> no computador. Na mesma rede Wi-Fi, use `http://IP-DO-COMPUTADOR:8000` no celular.

Também é possível usar qualquer servidor HTTP estático. Abrir o `index.html` diretamente não é recomendado, pois o carregamento de `db.json` e o Service Worker exigem HTTP/HTTPS.

## Instalar no celular

Em uma publicação HTTPS:

- Android/Chrome: abra o Perfil e toque em **Instalar Impulso no celular**, ou use o menu **Adicionar à tela inicial**.
- iPhone/Safari: toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.

## Publicação no GitHub Pages

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde a geração do endereço HTTPS.

O manifesto e o Service Worker usam caminhos relativos e funcionam em sites publicados dentro de um subdiretório do GitHub Pages.

## Estrutura

```text
index.html          Interface, estilos e lógica do aplicativo
db.json             Dados iniciais e conta de demonstração
manifest.json       Configuração de instalação da PWA
service-worker.js   Cache e funcionamento offline
icons/icon.svg      Ícone do aplicativo
server.py           Servidor HTTP local
iniciar.bat         Inicializador para Windows
```

O `db.json` contém as coleções `tenants`, `users`, `categories`, `tasks` e `settings`. Contas cadastradas e tarefas criadas são gravadas no `localStorage` do navegador e isoladas por um identificador interno.

## Limitações e segurança

Esta versão é um protótipo front-end. Usuários, senhas e tarefas ficam no navegador ou no JSON público e não devem ser usados para informações sensíveis. Não há sincronização automática entre aparelhos.

Para produção, substitua a autenticação local por uma API com senhas protegidas por hash, sessões seguras, banco de dados no servidor e autorização por usuário.

## Tecnologias

- HTML5
- CSS3
- JavaScript puro
- Web App Manifest
- Service Worker
- Python 3 (servidor local, sem dependências externas)

## Licença

Defina uma licença antes de distribuir ou reutilizar o projeto publicamente.
