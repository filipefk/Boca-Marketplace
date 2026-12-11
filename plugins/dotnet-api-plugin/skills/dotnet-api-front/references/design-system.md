# Sistema de design (white label)

O painel é **white label**: o mesmo código serve a qualquer marca. Todo o visual sai de dois arquivos:

| Arquivo | Contém |
|---|---|
| `src/estilos/tema.css` | Tokens: cores (claro e escuro), raio, fontes, sombras. São as variáveis CSS que o shadcn/ui e o Tailwind leem |
| `src/config/marca.ts` | Nome exibido, logotipo (claro/escuro), favicon, texto de rodapé, chave de armazenamento |

Telas e componentes usam só classes semânticas (`bg-primary`, `text-muted-foreground`...). Trocar de cliente = trocar esses dois arquivos (e os de `public/`).

## A pergunta

No `/dotnet-api-front novo` e no `/dotnet-api-front design`, pergunte com `AskUserQuestion`:

> Qual sistema de design o painel deve seguir?

| Opção | O que fazer |
|---|---|
| **Design básico (Recomendado se não houver um)** | Gere o [design básico](#design-básico) |
| **Tenho tokens/cores da marca** | Peça as cores (primária e, se houver, secundária, de destaque e de fundo), as fontes, o raio e o logotipo, e [converta em tokens](#converter-a-marca-em-tokens) |
| **Seguir um site ou projeto existente** | Peça a URL ou a pasta. Leia o CSS, a configuração do Tailwind, as fontes e os componentes de lá e [extraia os tokens](#extrair-de-um-site-ou-projeto). Pergunte se os **efeitos** também devem vir |
| **Tema shadcn pronto** | Peça o CSS exportado (tweakcn, ui.shadcn.com/themes ou um registry) e cole as variáveis em `tema.css` |

O usuário também pode responder em "Other" com um Figma (peça os tokens exportados ou as cores, porque o Figma não é lido direto), um pacote npm de design system da empresa ou um PDF de manual de marca (leia e extraia cores, fontes e logotipo).

**Sem resposta, "tanto faz" ou "não sei" → design básico.** Não trave a geração por causa do design: ele é trocável depois com `/dotnet-api-front design`.

Registre a escolha e a origem dos tokens no `CLAUDE.md` do painel ("Decisões deste painel").

### Bibliotecas de componentes de terceiros

Se a resposta for uma biblioteca de componentes (MUI, Ant Design, Chakra, Mantine, PrimeReact...), explique que a stack desta skill é shadcn/ui e ofereça:
1. **Reproduzir o visual dela com tokens no shadcn** (recomendado): cores, raio, tipografia e densidade ficam iguais, e o código continua no padrão da skill.
2. Usar a biblioteca de verdade: aí não é mais esta stack. Registre como desvio no `CLAUDE.md` e avise que as telas de referência desta skill precisarão ser adaptadas.

## Design básico

Neutro, limpo e legível. Serve para qualquer marca até que a real seja aplicada. É o tema `neutral` do shadcn com um primário de destaque discreto:

```css
/* src/estilos/tema.css — design básico */
@custom-variant dark (&:is(.dark *));

:root {
  --radius: 0.5rem;

  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.205 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);

  --sidebar: oklch(0.985 0 0);
  --sidebar-foreground: oklch(0.145 0 0);
  --sidebar-primary: oklch(0.205 0 0);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.97 0 0);
  --sidebar-accent-foreground: oklch(0.205 0 0);
  --sidebar-border: oklch(0.922 0 0);
  --sidebar-ring: oklch(0.708 0 0);

  /* Tokens próprios do painel */
  --sucesso: oklch(0.6 0.15 150);
  --sucesso-foreground: oklch(0.985 0 0);
  --aviso: oklch(0.8 0.15 85);
  --aviso-foreground: oklch(0.2 0 0);
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --card: oklch(0.205 0 0);
  --card-foreground: oklch(0.985 0 0);
  --popover: oklch(0.205 0 0);
  --popover-foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
  --secondary: oklch(0.269 0 0);
  --secondary-foreground: oklch(0.985 0 0);
  --muted: oklch(0.269 0 0);
  --muted-foreground: oklch(0.708 0 0);
  --accent: oklch(0.269 0 0);
  --accent-foreground: oklch(0.985 0 0);
  --destructive: oklch(0.704 0.191 22.216);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.556 0 0);

  --sidebar: oklch(0.205 0 0);
  --sidebar-foreground: oklch(0.985 0 0);
  --sidebar-primary: oklch(0.488 0.243 264.376);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.269 0 0);
  --sidebar-accent-foreground: oklch(0.985 0 0);
  --sidebar-border: oklch(1 0 0 / 10%);
  --sidebar-ring: oklch(0.556 0 0);

  --sucesso: oklch(0.7 0.15 150);
  --aviso: oklch(0.82 0.15 85);
}

@theme inline {
  --font-sans: ui-sans-serif, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-mono: ui-monospace, "Cascadia Code", "SF Mono", Consolas, monospace;

  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);
  --color-sucesso: var(--sucesso);
  --color-sucesso-foreground: var(--sucesso-foreground);
  --color-aviso: var(--aviso);
  --color-aviso-foreground: var(--aviso-foreground);

  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
}
```

O `shadcn init` escreve um bloco parecido no CSS global. Mova esse bloco para `tema.css` e deixe no `global.css` só `@import "tailwindcss";`, `@import "tw-animate-css";` (se o init instalou), `@import "./tema.css";` e a camada `base`. Confira os nomes das variáveis contra o que o `init` da versão instalada gerou: se o shadcn acrescentar um token, mantenha-o.

- Fonte do sistema: nenhuma dependência e nenhum flash de fonte. Com fonte da marca, veja [abaixo](#fontes).
- Logotipo básico: o nome do sistema em texto (`font-semibold`) com um ícone do `lucide-react` (ex.: `LayoutGrid`).
- Densidade confortável: `h-9` em controles, tabelas com `py-2`.

`src/config/marca.ts` do design básico:

```ts
export const marca = {
  nomeSistema: "{NomeSistema}",
  descricao: "Painel administrativo",
  logotipo: { claro: null, escuro: null } as { claro: string | null; escuro: string | null }, // null = nome em texto
  rodape: `© ${new Date().getFullYear()} {NomeSistema}`,
  chaveArmazenamento: "{nomeapi}-painel", // prefixo do localStorage: dois painéis no mesmo domínio não se misturam
} as const;
```

## Converter a marca em tokens

1. **Cores em OKLCH** (o que o shadcn usa): converta HEX/RGB com uma conta ou ferramenta (ex.: oklch.com), sem chutar.
2. **Primária** → `--primary` e `--sidebar-primary`, e `--ring` com a primária mais clara. `--primary-foreground` é branco ou quase preto, o que der contraste **≥ 4,5:1** com a primária.
3. **Neutros**: derive `background`, `muted`, `border`, `secondary` de um cinza levemente puxado para o matiz da primária (croma 0,005–0,02). Fica coeso sem ficar colorido.
4. **Escuro**: se a marca não tiver tema escuro, gere um (fundo L≈0,15, cartões L≈0,2, primária com L entre 0,65 e 0,75 para continuar legível). Mostre ao usuário e deixe o alternador de tema; se ele não quiser escuro, remova o alternador e o bloco `.dark`.
5. **Destrutivo, sucesso, aviso**: mantenha os do básico, a não ser que a marca defina. Vermelho de marca como primária não pode ser igual ao `--destructive`: escureça ou desloque o destrutivo.
6. **Raio**: `--radius` da marca (0 para visual reto, 0.75rem+ para arredondado).
7. Confira contraste AA de `foreground` × `background`, `muted-foreground` × `background` e `primary-foreground` × `primary` nos dois temas antes de entregar, e informe os valores.

## Extrair de um site ou projeto

Para uma pasta local (ex.: outro projeto React/Next com Tailwind):
1. Procure as variáveis CSS (`:root`, `@theme`, `.dark`), o `tailwind.config.*` (Tailwind 3) ou o bloco `@theme` (Tailwind 4), as fontes (`next/font`, `@fontsource`, `@import url(...)`) e os componentes de marca (logotipo, divisores, fundos).
2. Mapeie para os tokens do shadcn. Cores que não têm equivalente viram tokens próprios em `tema.css` (`--marca-destaque`) e ganham `--color-marca-destaque` no `@theme inline`.
3. **Copie o logotipo e os componentes de marca** para `src/componentes/marca/` só se o usuário confirmar que pode reutilizá-los. Componentes de framework precisam de troca: `next/image` → `<img loading="lazy">`, `next/font` → `@fontsource`, `next/link` → `Link` do TanStack Router.
4. Para um site publicado, leia o HTML e o CSS servidos e extraia cores, fontes e raio. Não copie imagens nem textos de marca sem o usuário confirmar que é a marca dele.

### Fontes

Fonte de marca com `@fontsource-variable/<fonte>` (ou `@fontsource/<fonte>`), importada no `main.tsx`, e `--font-sans: "<Fonte> Variable", ui-sans-serif, system-ui, sans-serif;` no `@theme inline`. Nada de `<link>` para o Google Fonts: é dependência externa em tempo de execução e envia o IP do usuário a terceiros.

## Efeitos

Só quando o sistema de design pedir (ex.: "como o site X, com os efeitos"). Pergunte antes, porque efeito tem custo num painel usado o dia todo.

- Biblioteca: `motion` (`import { motion, AnimatePresence, useReducedMotion } from "motion/react"`). Canvas com `requestAnimationFrame` para fundos animados.
- **Onde pode:** tela de login e ativação (fundo animado, entrada do cartão), transição entre páginas (fade/slide curto, ≤ 200 ms), cartões do início, estados vazios, abertura de diálogos.
- **Onde não pode:** dentro de tabelas, formulários e filtros, que são as áreas de trabalho e precisam responder na hora.
- Canvas e animações contínuas pausam com `document.hidden` e não rodam atrás de telas com tabela grande.
- `useReducedMotion()` → sem animação de movimento (troca por opacidade simples ou nada).
- Componentes de efeito ficam em `src/componentes/marca/` e recebem cores por token (`var(--primary)`), nunca por valor fixo, para continuarem white label.

## Regras de uso dos tokens

- Em telas e componentes, só classes semânticas: `bg-background`, `bg-card`, `text-foreground`, `text-muted-foreground`, `bg-primary text-primary-foreground`, `border-border`, `ring-ring`, `bg-destructive`, `text-sucesso`, `rounded-lg`...
- **Proibido** em `src/telas` e `src/componentes` (fora de `ui/`): cores da paleta do Tailwind (`bg-blue-600`, `text-gray-500`), valores arbitrários de cor (`bg-[#1e40af]`), `style={{ color: ... }}` com cor, fonte fixa. No `/dotnet-api-front revisar`, procure com:
  ```
  grep -rnE "(bg|text|border|ring|from|to|via|fill|stroke)-(slate|gray|zinc|neutral|stone|red|orange|amber|yellow|lime|green|emerald|teal|cyan|sky|blue|indigo|violet|purple|fuchsia|pink|rose)-[0-9]|#[0-9a-fA-F]{3,8}\b" src/telas src/componentes --include=*.tsx | grep -v "componentes/ui/"
  ```
- Ícones do `lucide-react` herdam `currentColor`. Não passe `color` fixa.
- Gráficos (se houver) leem as cores de `--chart-1`…`--chart-5` em `tema.css`.

## Checklist do design

- [ ] Sistema de design perguntado; sem resposta → básico; escolha registrada no `CLAUDE.md`.
- [ ] Todo o visual em `tema.css` + `marca.ts` + `public/`; nenhuma cor fixa fora de `componentes/ui`.
- [ ] Temas claro e escuro com contraste AA conferido.
- [ ] Fontes por `@fontsource`, sem CDN.
- [ ] Efeitos só onde permitido, com `prefers-reduced-motion` e pausa em aba oculta.
