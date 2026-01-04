Este documento descreve as **padronizações oficiais** adotadas no frontend do projeto **MeuFenil**, especialmente nas páginas analisadas (Dashboard, Perfil, Layout, Consentimento LGPD e afins). O objetivo é garantir **consistência**, **segurança**, **manutenibilidade** e **previsibilidade** no código.

## 1. Autenticação e Usuário Logado

### 1.1 Fonte única de verdade

-   O usuário autenticado **sempre** deve vir do `AuthContext`
    (`useAuth`).
-   Nunca misturar:
    -   `supabase.auth.getUser()`
    -   `supabase.auth.getSession()`
    -   hooks paralelos de autenticação\
-   **Regra:** páginas usam `useAuth`; chamadas pontuais podem usar
    `getSession()` apenas quando estritamente necessário (ex: edge
    functions).

``` ts
const { authUser, loadingAuth } = useAuth();
```

### 1.2 Null safety (TypeScript)

-   `authUser` é sempre tratado como `User | null`.
-   Nunca usar `authUser!` diretamente.
-   Sempre proteger com `if (!authUser) return;` ou early return.

❌ Errado:

``` ts
authUser.id
```

✅ Correto:

``` ts
if (!authUser) return;
const userId = authUser.id;
```

## 2. Redirecionamento por Autenticação

-   Redirecionamento ocorre **somente após** `loadingAuth === false`.
-   Nunca redirecionar durante o loading.

``` ts
useEffect(() => {
  if (!loadingAuth && !authUser) {
    window.location.href = "/";
  }
}, [loadingAuth, authUser]);
```

## 3. Acesso ao Supabase

### 3.1 Queries padronizadas

-   Sempre usar `try/finally` para controle de loading.
-   Tratar `error` explicitamente.
-   Usar `.single()` quando o retorno esperado for único.

``` ts
const { data, error } = await supabase
  .from("usuarios")
  .select("*")
  .eq("id", userId)
  .single();
```

### 3.2 Nunca confiar implicitamente em dados

-   Validar existência de `data`.
-   Nunca assumir que a query sempre retorna algo.

## 4. Separação de Responsabilidades

### 4.1 Componentes de página

-   Responsáveis por:
    -   Autenticação
    -   Fetch de dados
    -   Orquestração de estados
-   Exemplo: `DashboardPage`, `PerfilPage`

### 4.2 Componentes visuais

-   Não acessam Supabase
-   Não conhecem `authUser`
-   Recebem callbacks e dados via props

Exemplo:

``` ts
<ConsentimentoLGPD onAccept={handleConsentimento} />
```

## 5. LGPD e Consentimento

-   O consentimento:
    -   É controlado pelo backend (`usuarios.consentimento_lgpd_em`)
    -   O modal apenas exibe e dispara aceite
-   Persistência do consentimento **não** fica no componente visual.

## 6. Datas, Timezone e Cálculos

### 6.1 Timezone do usuário

-   Sempre respeitar `usuario.timezone`.
-   Nunca confiar em `new Date()` puro para lógica de negócio.

``` ts
formatInTimeZone(new Date(), usuario.timezone, "yyyy-MM-dd")
```

### 6.2 Datas do banco

-   Datas (`YYYY-MM-DD`) são tratadas como **datas lógicas**, não
    timestamps.
-   Converter manualmente para exibição.

## 7. Estados de Loading

-   Cada página controla seu próprio loading.
-   Renderização bloqueada enquanto:
    -   `loadingAuth === true`
    -   dados principais não carregaram

``` tsx
if (loading || loadingAuth) {
  return <LoadingSpinner />;
}
```

## 8. Atualizações de Perfil

-   Atualizações usam:
    -   `.update()` com `eq("id", userId)`
-   `updated_at` sempre enviado manualmente.

``` ts
updated_at: new Date().toISOString()
```

## 9. Logout

-   Logout é sempre:
    -   `await supabase.auth.signOut().catch(() => {})`
    -   seguido de redirect explícito

## 10. O que **não** fazer

❌ Misturar fontes de autenticação\
❌ Usar `!` para ignorar null safety\
❌ Componentes visuais acessarem banco\
❌ Lógica de negócio em componentes de UI\
❌ Assumir que queries sempre retornam dados

## 11. Resultado dessas padronizações

-   Código previsível
-   Menos bugs de autenticação
-   TypeScript realmente protegendo
-   Facilidade de manutenção
-   Base sólida para crescer o projeto

**Este documento deve ser usado como referência oficial para novos arquivos e refatorações futuras.**
