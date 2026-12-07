# O Natal da Grande Família

Amigo secreto da família com um link só para o grupo do WhatsApp.

## Como funciona

1. **Organizador:** abre o site sem nada depois do endereço, cadastra os nomes (e o grupo, para casais não se tirarem), o valor e a data, e toca em **Sortear e gerar link**.
2. O sorteio é feito nessa hora e vai codificado no próprio link (`#s-...`). Nada fica salvo em servidor.
3. **Família:** abre o link, toca no próprio nome e vê o resultado com animação.

Site estático: só HTML, CSS e JS, sem build e sem dependências.

## Deploy na Vercel

**Pelo GitHub**
1. Suba esta pasta para um repositório.
2. Na Vercel: *Add New → Project*, importe o repositório.
3. Framework Preset: **Other**. Sem build command, output directory na raiz.
4. Deploy.

**Pela CLI**
```bash
npm i -g vercel
cd natal-grande-familia
vercel        # preview
vercel --prod # produção
```

## Arquivos

- `index.html`: o app inteiro (organizador + tela do sorteio)
- `favicon.svg`: ícone
- `vercel.json`: URLs limpas e headers básicos

## Observações

- O link usa o domínio onde o site está. Gere o link do sorteio **depois** do deploy, já no domínio final.
- Se você refizer o sorteio, o link antigo continua com os pares antigos: mande só o novo.
- É na base da confiança: quem tocar no nome de outra pessoa vê o resultado dela.
