# Portfólio, Yhago Felipe

[![CI](https://github.com/yyhago/portfolioyyhago-vscode/actions/workflows/ci.yml/badge.svg)](https://github.com/yyhago/portfolioyyhago-vscode/actions/workflows/ci.yml)

Meu portfólio interativo: um Windows XP no navegador, com um VS Code funcionando dentro. Cada arquivo do editor conta uma parte do meu trabalho, com experiência, projetos, habilidades, formação, serviços e currículo, em português e em inglês.

**No ar:** [portfoliodev-yhagofelipe.vercel.app](https://portfoliodev-yhagofelipe.vercel.app/)

## O que tem dentro

- Área de trabalho do Windows XP com ícones arrastáveis, menu iniciar e troca de idioma.
- VS Code no navegador com explorador de arquivos, abas, busca (Ctrl + P), paleta de comandos (Ctrl + Shift + P) e aba de extensões com as tecnologias que eu uso.
- Terminal interativo: digite `help` para ver os comandos.
- Repositórios e contribuições lidos ao vivo do GitHub.
- Currículo em PDF, em português e em inglês, para abrir no editor ou baixar.
- Formulário de orçamento que chega direto no meu e-mail, com limite de envios por IP.
- Versão completa em inglês e guia para quem entra pela primeira vez.

## Stack

Next.js 16, React 19, TypeScript e Tailwind CSS 4, com deploy na Vercel.

## Rodando localmente

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000). Para o formulário e os dados do GitHub funcionarem por completo, crie um `.env.local` com as variáveis abaixo, todas opcionais:

| Variável | Para que serve |
|:--|:--|
| `RESEND_API_KEY` | envio do formulário de orçamento por e-mail |
| `CONTACT_TO` / `CONTACT_FROM` | destinatário e remetente do e-mail |
| `GITHUB_TOKEN` | aumenta o limite de chamadas à API do GitHub |
| `NEXT_PUBLIC_SITE_URL` | endereço público do site, usado no SEO |
| `NEXT_PUBLIC_WHATSAPP` | número para o botão de WhatsApp do formulário |

## Estrutura

- `components/vscode/data.ts` e `data-en.ts`: os textos do portfólio, em português e em inglês
- `components/vscode/live.ts`: monta os arquivos com os dados do GitHub, os currículos e as imagens
- `components/vscode/`: editor, terminal, barra lateral e guia
- `lib/github.ts`: leitura dos repositórios e das contribuições
- `app/actions.ts`: envio do formulário de orçamento
- `public/cv/` e `public/projetos/`: currículos em PDF e prints dos projetos
- `scripts/`: checagens que rodam com `node scripts/check-live.ts`, `check-grid.ts` e `check-highlight.ts`
- `.github/workflows/ci.yml`: a cada push na `main`, roda lint, checagens e build
