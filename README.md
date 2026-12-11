# Clube de Resenhas

Site público para resenhas de livros com:
- **Login simples só com e-mail** (Magic Link, sem senha);
- **Cadastro de livros exclusivo do moderador** (bloqueado também no banco de dados);
- **Avaliação de 0 a 11** em cada livro;
- **Sessão de comentários/resenhas com respostas** entre leitores;
- **Perfil público** exibindo todos os livros avaliados e as resenhas feitas por cada pessoa.

---

## Como colocar no ar de graça (GitHub Pages + Supabase)

### 1. Configurar o banco de dados no Supabase (gratuito)
1. Crie uma conta gratuita em [supabase.com](https://supabase.com) e clique em **New Project**.
2. No menu lateral, abra **SQL Editor** → **New query**.
3. Copie o conteúdo de `supabase_schema.sql`, troque `SEU_EMAIL_MODERADOR@EXEMPLO.COM` (aparece 2 vezes) pelo seu e-mail e clique em **Run**.
4. Em **Authentication → Providers → Email**, confirme que o provedor **Email** está ativado (o login por Magic Link já vem habilitado por padrão).
5. Em **Project Settings → API**, copie:
   - **Project URL** (`SUPABASE_URL`)
   - **anon public key** (`SUPABASE_ANON_KEY`)

### 2. Conectar o `index.html` ao seu Supabase
Abra o arquivo `index.html`, localize o bloco `const CONFIG = { ... }` e preencha:

```js
const CONFIG = {
  SUPABASE_URL: "https://SEU-PROJETO.supabase.co",
  SUPABASE_ANON_KEY: "SUA_CHAVE_ANON_PUBLICA",
  MODERATOR_EMAIL: "seu-email@exemplo.com"
};
```

### 3. Publicar no GitHub Pages (gratuito)
1. Crie um repositório público no GitHub (por exemplo, `clube-de-resenhas`).
2. Envie o arquivo `index.html` (e, se quiser, este `README.md`) para a raiz do repositório.
3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)` e clique em **Save**.
5. Em 1 a 2 minutos seu site estará no ar em `https://SEU-USUARIO.github.io/clube-de-resenhas/`.

### 4. Autorizar a URL no Supabase (importante para o login por e-mail)
1. Volte ao painel do Supabase em **Authentication → URL Configuration**.
2. Em **Site URL**, coloque a URL do seu GitHub Pages (`https://SEU-USUARIO.github.io/clube-de-resenhas/`).
3. Salve. Pronto: o login por e-mail já vai redirecionar direto para o seu site!

*(Se um dia você registrar um domínio `.com.br`, basta conectá-lo em **Settings → Pages → Custom domain** no GitHub e atualizar a **Site URL** no Supabase.)*
