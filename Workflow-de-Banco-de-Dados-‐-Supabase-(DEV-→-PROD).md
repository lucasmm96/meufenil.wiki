# Workflow de Banco de Dados — Supabase (DEV → PROD)

## Objetivo
Estabelecer um fluxo seguro e reproduzível para desenvolver, validar e promover alterações de banco de dados entre os ambientes DEV e PROD utilizando Supabase.

---

## Princípio
O schema do banco de dados deve ser tratado como código versionado.  
A única forma oficial de promover mudanças entre ambientes é via migrations SQL.

---

## Estrutura esperada do projeto

supabase/
- config.toml
- migrations/
  - <timestamp>_descricao.sql

Cada arquivo em migrations representa uma alteração incremental no banco.

---

## Fluxo DEV → PROD

### 1. Desenvolver no ambiente DEV
Realize alterações no banco apenas no projeto Supabase DEV (Dashboard ou SQL Editor):
- Criar tabelas
- Alterar colunas
- Criar índices
- Ajustar constraints

---

### 2. Gerar migration a partir do DEV

No projeto local, já linkado ao projeto DEV:

supabase db diff --linked --file <nome_da_migration>

Esse comando gera um arquivo SQL em supabase/migrations contendo apenas as diferenças.

---

### 3. Versionar no Git

git add supabase/migrations
git commit -m "descricao da alteração"

As migrations passam a ser a fonte oficial da mudança.

---

### 4. Aplicar migrations em PROD

Linkar o projeto local ao Supabase PROD:

supabase link --project-ref <PROD_PROJECT_REF>

Aplicar as migrations:

supabase db push

Somente migrations ainda não aplicadas serão executadas.

---

## Controle de execuções
O Supabase mantém internamente o histórico de migrations aplicadas, garantindo que nenhuma migration rode mais de uma vez.

---

## Boas práticas
- Sempre desenvolver no DEV
- Nunca alterar schema manualmente em PROD
- Nunca copiar dados reais de PROD para DEV
- Revisar migrations antes de aplicar em PROD

---

## Seeds (opcional)
Para dados de referência controlados:
- Criar supabase/seed.sql
- Aplicar com: supabase db seed

Não utilizar seeds para dados de usuários.

---

## Resumo
DEV é ambiente de testes  
Migrations são o contrato  
PROD só recebe mudanças validadas
