# Crédito Fácil — como publicar na Vercel

Tudo fica num projeto só na Vercel (`credito-facil`), publicado a partir da pasta `site/`:

| Endereço | Arquivo | O que é |
|---|---|---|
| `/` | `site/index.html` | Quiz dos anúncios |
| `/app` | `site/app/index.html` | Criação de conta e painel do cliente (recebe os dados do quiz) |
| `/app?demo` | o mesmo | Modo demonstração, com menu lateral e cliente de exemplo, para apresentar |
| `/aviso-de-privacidad` | `site/aviso-de-privacidad.html` | Aviso de Privacidade |

> ⚠️ Enquanto a XPag não estiver conectada, o app mostra CLABE e referência **de exemplo**, com um aviso para não transferir. Não mande tráfego de anúncio para o app antes disso.
>
> A pasta `prototipo/` ficou só com a configuração do projeto antigo `credito-facil-app` na Vercel, que pode ser apagado.

---

## Antes de publicar o `site/` — checklist

Abra `site/index.html` e procure o bloco `CONFIG` (no começo do `<script>`):

- [ ] `WHATSAPP_NUMBER` — número que recebe os leads, só dígitos, com código do país. Ex.: `5215512345678`
- [ ] `LIMITE_INICIAL` — limite padrão aprovado (hoje `5000`)
- [ ] Trocar `CAT Promedio: XX.X%` pelo CAT real (aparece na tela de aprovação)
- [ ] Colar o código do **Meta Pixel** no lugar marcado no `<head>`
- [ ] Preencher tudo que está entre `[colchetes]` em `site/aviso-de-privacidad.html` e revisar com advogado

## Publicar o quiz (`site/`)

No PowerShell, dentro da pasta do projeto:

```powershell
cd site
npx vercel
```

Na primeira vez a Vercel pede login e faz algumas perguntas:
- *Set up and deploy?* → **Y**
- *Which scope?* → sua conta
- *Link to existing project?* → **N**
- *Project name?* → `credito-facil`
- *In which directory is your code located?* → `./` (Enter)
- Configurações de build → **N** (não precisa: é HTML puro)

Isso gera um link de **teste**. Quando estiver tudo certo, publique em produção:

```powershell
npx vercel --prod
```

Endereços:
- `/` → quiz
- `/aviso-de-privacidad` → Aviso de Privacidade

### Domínio próprio
No painel da Vercel: **Project → Settings → Domains → Add** (ex.: `creditofacil.mx`) e siga as instruções de DNS.

## Publicar o protótipo (`prototipo/`)

```powershell
cd prototipo
npx vercel
```

Use outro nome de projeto (ex.: `credito-facil-app`). O protótipo já tem `noindex` (não aparece no Google).
Para fechar com senha: **Project → Settings → Deployment Protection**.
Depois de publicar o quiz, troque `https://TU-DOMINIO.vercel.app` em `prototipo/index.html` pelo endereço real do quiz.

## Links dos anúncios (UTMs)

Use UTMs no link do anúncio para saber de qual campanha veio cada lead — elas aparecem na mensagem do WhatsApp como *Origen*:

```
https://SEU-DOMINIO/?utm_source=meta&utm_campaign={{campaign.name}}&utm_content={{ad.name}}
```

(`{{campaign.name}}` e `{{ad.name}}` são preenchidos automaticamente pela Meta.)

## Atualizar depois

Editou algum arquivo? Rode de novo dentro da pasta:

```powershell
npx vercel --prod
```
