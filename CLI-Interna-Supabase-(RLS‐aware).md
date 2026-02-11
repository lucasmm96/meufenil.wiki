Este documento descreve a CLI interna adicionada ao projeto para operações administrativas e de teste no banco Supabase/PostgreSQL.

## Overview
A CLI foi criada para executar comandos simples e auditáveis via Node.js, com parsing mínimo de argumentos e separação clara entre:
- parsing de argumentos
- regras de negócio
- acesso ao banco

Ela funciona localmente ou em servidor, utiliza variáveis de ambiente e possui travas explícitas para operações sensíveis (ex.: uso de `service_role`).

## Objetivo
- Interagir com o banco de dados de forma controlada e segura
- Executar comandos administrativos e de teste
- Facilitar automações futuras (cronjobs) sem dependência de estado interativo
- Manter o código claro, direto e fácil de auditar

## Estrutura de pastas e arquivos
```
scripts/cli/
  index.js                 # Entry point da CLI
  env.js                   # Carregamento de .env (opcional)
  parseArgs.js             # Parsing simples de argumentos
  db.js                    # Criação do client Supabase
  utils.js                 # Helpers (validação, confirmação, output)
  commands/
    list.js                # Lista registros de uma tabela
    seed-referencia.js     # Insere dado de teste em referencias
    diag.js                # Diagnóstico simples (count)
    login-oauth.js         # Login OAuth (gera access_token)
    run-sql.js             # Executa arquivo SQL via conexão direta
```

Script no `package.json`:
```
"scripts": {
  "cli": "node scripts/cli/index.js"
}
```

## Premissas de segurança implementadas
- **Credenciais via variáveis de ambiente**, nunca hardcoded
- **`service_role` exige confirmação explícita**: `--service-role` só funciona com `--i-understand-rls`
- **Comandos destrutivos requerem confirmação** (neste escopo: `seed-referencia` exige `--confirm`)
- **Validação simples de nome de tabela** para evitar inputs inesperados
- **Sem SQL dinâmico**: usamos `supabase.from()` e query builder

## Variáveis de ambiente usadas
Prioridade por padrão (sem `service_role`):
- `SUPABASE_URL` (ou `VITE_SUPABASE_URL`)
- `SUPABASE_ANON_KEY` (ou `VITE_SUPABASE_ANON_KEY`)

Para uso de `service_role`:
- `SUPABASE_SERVICE_ROLE_KEY` (obrigatória com `--service-role`)

## Modo de usar
Ajuda:
```bash
node scripts/cli/index.js help
```

Listar registros de uma tabela:
```bash
node scripts/cli/index.js list --table referencias --limit 10
```

Listar com seleção de colunas e ordenação:
```bash
node scripts/cli/index.js list --table referencias --select "id,nome" --order nome
```

Diagnóstico simples (contagem):
```bash
node scripts/cli/index.js diag --table referencias
```

Login OAuth (ex.: Google):
```bash
node scripts/cli/index.js login-oauth --provider google
```

Obs: o redirect precisa estar autorizado no Supabase:
```
http://localhost:54321/callback
```

Por padrao o token e salvo em `.cli-token` na raiz do repo.

Inserir dado de teste em `referencias`:
```bash
node scripts/cli/index.js seed-referencia --nome "Alimento X" --fenil 12.3 --criado-por UUID --confirm
```

Executar arquivo SQL (genérico):
```bash
node scripts/cli/index.js run-sql --file .cli-sql --confirm --service-role --i-understand-rls
```

## Uso com RLS (token de usuario)
Para executar com politicas RLS, a CLI le o JWT do arquivo definido por `TOKEN_FILE` (default `.cli-token`).
Gere o token com `login-oauth`, que salva automaticamente no arquivo.

## Script utilitario: URL-encode
Para senhas com caracteres especiais em `DATABASE_URL`, use `encodeURIComponent`.
Script simples:
```bash
node scripts/url-encode.js 'SUA_SENHA'
```

## Uso com service_role (bypass RLS)
**Somente quando necessário** e com confirmação explícita:
```bash
node scripts/cli/index.js diag --service-role --i-understand-rls
```

## Códigos de saída e logs
- Saída em JSON (stdout)
- Erros em stderr com `process.exitCode = 1`

## Funções/comandos atuais
### `list`
Lista registros de uma tabela com filtros básicos.
- Flags:
  - `--table` (obrigatório)
  - `--select` (opcional, default `"*"`)
  - `--limit` (opcional, default `20`)
  - `--order` (opcional)
  - `--desc` (opcional, ordenação descendente)

### `seed-referencia`
Insere um registro na tabela `referencias` para teste.
- Flags:
  - `--nome` (obrigatório)
  - `--fenil` (obrigatório)
  - `--criado-por` (obrigatório)
  - `--confirm` (obrigatório)

### `diag`
Executa um diagnóstico simples: contagem de registros em uma tabela.
- Flags:
  - `--table` (opcional, default `referencias`)

### `login-oauth`
Abre um fluxo OAuth em browser e retorna o `access_token`.
- Flags:
  - `--provider` (opcional, default `google`)
  - `--port` (opcional, default `54321`)
  - `--path` (opcional, default `/callback`)
  - `--token-file` (opcional, default `.cli-token`)

### `run-sql`
Executa um arquivo SQL genérico (qualquer comando) usando conexão direta ao banco.
- Flags:
  - `--file` (opcional, default `.cli-sql`)
  - `--confirm` (obrigatório)
  - `--service-role` (obrigatório)
  - `--i-understand-rls` (obrigatório)
  - `--transaction` (opcional, envolve em BEGIN/COMMIT)

Requisitos:
- `DATABASE_URL` (ou `SUPABASE_DB_URL` / `SUPABASE_DATABASE_URL`)
- Dependência `pg` instalada: `npm install -D pg`

Observações:
- `run-sql` é poderoso e pode executar DDL/DML. Use com cautela.
- O bypass de RLS é explícito via flags.
- A saída mostra apenas o resultado do último comando no arquivo.

### Senhas com caracteres especiais
Se a senha do banco tiver caracteres especiais (`?`, `/`, `!`, `@`, etc.), ela precisa estar URL-encoded.
Exemplo:
```
postgresql://postgres:K9q2%3FzC9Jp65%2F%21G@db.<project-ref>.supabase.co:5432/postgres
```

## Como implementar novos scripts/comandos
### 1) Criar um novo comando
Crie um arquivo em `scripts/cli/commands/`:
```
scripts/cli/commands/nome-do-comando.js
```

Exemplo de esqueleto:
```js
import { validateTableName, requireConfirm } from "../utils.js";

export async function meuComando({ db, args }) {
  // validação de flags
  // validateTableName("minha_tabela");

  // lógica principal
  const { data, error } = await db.from("minha_tabela").select("*").limit(5);
  if (error) throw error;

  return { data };
}
```

### 2) Registrar o comando no entrypoint
Edite `scripts/cli/index.js` e registre o comando:
```js
import { meuComando } from "./commands/nome-do-comando.js";

const commands = {
  ...,
  "nome-do-comando": meuComando,
};
```

### 3) Definir flags e validação
Use `parseArgs` (já implementado) e valide manualmente as flags necessárias:
- Flags ausentes devem gerar `throw new Error("Uso: ...")`
- Para operações sensíveis, exija `--confirm`

### 4) Conectar ao banco de forma segura
Use o client já instanciado:
```js
const result = await command({ db, args });
```

### 5) Respeitar RLS por padrão
Não use `service_role` a menos que:
- seja realmente necessário
- esteja explicitamente documentado
- exija `--i-understand-rls`

## Boas práticas recomendadas
- Mantenha comandos pequenos e focados
- Evite SQL bruto e dinâmico
- Sempre valide inputs de flags
- Documente flags no `printHelp()`
- Use saída JSON para facilitar automações

## Localização do código
- Entry point: `scripts/cli/index.js`
- Banco: `scripts/cli/db.js`
- Comandos: `scripts/cli/commands/*.js`
- Utils: `scripts/cli/utils.js`
