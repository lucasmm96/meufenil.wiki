# Supabase Edge Functions — Guia Técnico do Projeto *meufenil*

Este documento descreve **como funcionam, como foram implementadas e como manter/criar novas Edge Functions** no projeto **meufenil**.

Ele foi escrito com foco em:
- relembrar decisões técnicas
- evitar erros comuns
- facilitar alterações futuras
- padronizar novas funções

## 📌 O que são Edge Functions no Supabase

Edge Functions são **funções serverless** executadas:
- no runtime **Deno**
- próximas do usuário (edge)
- sem necessidade de servidor próprio

No projeto *meufenil*, elas são usadas para:
- executar lógica sensível (autorização, delegação)
- acessar dados sem expor regras complexas no frontend
- complementar as RLS (Row Level Security)

## 📂 Estrutura no repositório

As Edge Functions ficam em:

- `supabase/`
  - `functions/`
    - `_shared/`
      - `cors.ts` (Arquivo compartilhado com utilidades comuns)
    - `delegar-acesso/`
      - `index.ts` (Implementação da Edge Function `delegar-acesso`)

### Shared
`_shared/` é Código reutilizável entre funções.

### Uma função = uma pasta
Cada Edge Function:
- tem **uma pasta**
- expõe um `index.ts`
- é deployada individualmente

## 🔁 Fluxo geral de execução

1. Frontend faz `fetch()` para a Edge Function
2. Token JWT do usuário é enviado no header `Authorization`
3. Função valida:
   - método HTTP
   - autenticação
   - permissões
4. Função executa lógica
5. Retorna JSON padronizado

## 🌐 CORS (obrigatório)

### Arquivo compartilhado
```ts
// supabase/functions/_shared/cors.ts
export const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers":
    "authorization, x-client-info, apikey, content-type",
};
Uso dentro da função
Sempre responder OPTIONS:

if (req.method === "OPTIONS") {
  return new Response("ok", { headers: corsHeaders });
}
```

⚠️ Sem isso o navegador bloqueia a requisição

🔐 Autenticação (JWT)
Como o usuário é autenticado
O frontend envia automaticamente:
```
Authorization: Bearer <jwt>
```

Criação do client Supabase dentro da função
```ts
import { createClient } from "https://esm.sh/@supabase/supabase-js";

const supabase = createClient(
  Deno.env.get("SUPABASE_URL")!,
  Deno.env.get("SUPABASE_ANON_KEY")!,
  {
    global: {
      headers: {
        Authorization: req.headers.get("Authorization")!,
      },
    },
  }
);
```

Isso garante:
- identidade do usuário
- respeito às RLS
- `auth.uid()` funcionando

🧠 Recuperando o usuário autenticado
```ts
const {
  data: { user },
  error,
} = await supabase.auth.getUser();

if (!user) {
  return new Response(
    JSON.stringify({ error: "Não autenticado" }),
    { status: 401, headers: corsHeaders }
  );
}
```
Sempre validar isso antes de qualquer operação sensível.

🧩 Exemplo: função delegar-acesso
**Responsabilidade**
Permitir que um usuário:
- conceda acesso a outro usuário
- de forma controlada
- respeitando RLS

**Fluxo resumido**
1. Usuário autenticado
2. Payload validado
3. Verificação de permissão
4. Inserção na tabela de delegações
5. Retorno padronizado

📥 Leitura do body
```ts
const body = await req.json();
const { usuarioDestinoId } = body;

if (!usuarioDestinoId) {
  return new Response(
    JSON.stringify({ error: "Dados inválidos" }),
    { status: 400, headers: corsHeaders }
  );
}
```

📤 Retorno padrão (boas práticas)
Sempre retornar JSON:
```ts
return new Response(
  JSON.stringify({ success: true }),
  {
    status: 200,
    headers: {
      ...corsHeaders,
      "Content-Type": "application/json",
    },
  }
);
```

❌ Tratamento de erros
Nunca deixar erro estourar sem controle:
```ts
try {
  // lógica
} catch (err) {
  console.error(err);

  return new Response(
    JSON.stringify({ error: "Erro interno" }),
    { status: 500, headers: corsHeaders }
  );
}
```

🧪 Testes
Atualmente:
- Edge Functions não estão cobertas por testes automatizados
- validações críticas são feitas via:
  - tipagem
  - RLS
  - checagens explícitas

Se futuramente necessário, pode-se:
- mockar chamadas via fetch
- isolar lógica em funções puras

🚀 Deploy de Edge Functions
Deploy manual:
```sh
npx supabase functions deploy delegar-acesso
```

Deploy de todas:
```sh
npx supabase functions deploy
```

⚠️ Sempre conferir se está linkado ao projeto correto:

```sh
npx supabase link
```

🔄 Diferença entre Development e Production
- Cada projeto Supabase possui suas próprias Edge Functions
- Deploy não é automático entre projetos
- É necessário:
  - deploy manual
  - ou pipeline futuro

⚠️ Nunca assumir que a função existe em produção.

🧠 Quando criar uma nova Edge Function?
Crie uma Edge Function quando:
- a lógica não deve ir pro frontend
- envolve múltiplas permissões
- RLS sozinha não resolve
- há risco de exposição de dados

❌ Não criar quando:
- é apenas leitura simples
- RLS já cobre perfeitamente

📛 Convenções adotadas
- nomes em kebab-case
- uma função por pasta
- lógica clara e curta
- validações explícitas
- sem “mágica”

📎 Checklist para novas Edge Functions
Antes de considerar pronta:

- CORS configurado
- JWT validado
- Body validado
- Erros tratados
- RLS respeitada
- Deploy feito no projeto correto

🧭 Notas finais
Este documento deve ser atualizado sempre que:

- uma nova função for criada
- padrões mudarem
- decisões arquiteturais forem revistas

Ele é parte viva do projeto.