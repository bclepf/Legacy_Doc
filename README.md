# Legacy Doc

Extensão oficial do **Legacy Doc** para Visual Studio Code. Gera e mantém documentação técnica automática multi-linguagem diretamente a partir do seu workspace Git, integrada à API do Legacy Doc e sincronizada com o Painel Web.

## Recursos

- **Autenticação integrada:** Login exclusivo com e-mail e senha, criação de conta e fluxo contínuo de recuperação de senha com código de validação.
- **Monitoramento de créditos em tempo real:** Painel lateral (**Consumo de Créditos**) e indicador na barra de status com saldo em créditos, percentual consumido, cota mensal de jobs e data de renovação — atualizados automaticamente a cada geração.
- **Geração e atualização inteligente (`.md` e `.pdf`):** Analisa os arquivos de código do repositório e salva os artefatos na pasta `docs_legacydoc/`. Ao executar novamente no mesmo projeto, atualiza o registro existente sem criar projetos duplicados e remove versões anteriores substituídas.
- **Contexto do projeto (`.md`):** Permite anexar arquivos Markdown (como arquitetura, regras de domínio, convenções, glossário ou dependências) para enriquecer a análise da IA, bem como remover contextos ativos quando necessário.
- **Histórico sincronizado:** Lista todas as documentações geradas na conta para visualização direta no editor, exportação em `.md`/`.pdf` ou exclusão permanente (individual ou em lote), refletida tanto na extensão quanto no Painel Web.

## Pré-requisitos

- Uma conta ativa no **Legacy Doc** (pode ser criada diretamente pela barra lateral da extensão).
- Uma pasta aberta no VS Code com repositório Git inicializado (`.git`).

## Como usar

1. Clique no ícone do **Legacy Doc** na barra lateral (Activity Bar) do VS Code.
2. Faça login em **Entrar com E-mail e Senha** ou clique em **Criar Nova Conta**.
3. *(Opcional)* Clique em **Adicionar Contexto (.md)** para vincular arquivos Markdown de referência ao projeto.
4. Escolha **Gerar Documentação (.md)** ou **Gerar Documentação (.pdf)**.
5. Acompanhe o progresso pelas notificações do VS Code. Os arquivos gerados serão salvos e atualizados automaticamente na pasta `docs_legacydoc/` na raiz do projeto.

## Linguagens suportadas

A lista de extensões suportadas é sincronizada automaticamente com a API do Legacy Doc, incluindo nativamente:

- **C / C++:** `.c`, `.cpp`, `.cc`, `.h`, `.hpp`
- **JavaScript / TypeScript:** `.js`, `.jsx`, `.ts`, `.tsx`
- **Python:** `.py`
- **Backend e Sistemas:** `.java`, `.cs`, `.go`, `.rs`, `.php`, `.rb`, `.swift`, `.kt`

## Comandos disponíveis

| Comando | Descrição |
| --- | --- |
| `Legacy Doc: Entrar com E-mail e Senha` | Autentica sua conta na extensão |
| `Legacy Doc: Criar Nova Conta` | Registra uma nova conta e inicia a sessão |
| `Legacy Doc: Esqueci Minha Senha` | Envia código por e-mail e redefine a senha |
| `Legacy Doc: Gerar Documentação (.md)` | Gera ou atualiza a documentação em Markdown |
| `Legacy Doc: Gerar Documentação (.pdf)` | Gera ou atualiza a documentação em PDF |
| `Legacy Doc: Adicionar Arquivo de Contexto (.md)` | Anexa um arquivo `.md` de contexto ao projeto |
| `Legacy Doc: Remover Contexto do Projeto` | Remove arquivos de contexto ativos do projeto |
| `Legacy Doc: Minhas Documentações Geradas` | Lista, visualiza, exporta ou exclui documentações da conta |
| `Legacy Doc: Atualizar Saldo de Créditos` | Atualiza manualmente a barra de consumo de créditos |
| `Legacy Doc: Sair (Logout)` | Encerra a sessão local e limpa o token armazenado |

## Desenvolvimento e empacotamento

Instale as dependências e compile o TypeScript:

```bash
npm install
npm run compile