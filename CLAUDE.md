# Site Cecília Fonseca Advogados

Landing page profissional para o escritório de advocacia da Dra. Cecília Fonseca, baseado em Goiânia/GO com atuação nacional.

---

## Como rodar

```bash
python3 /home/jpfm2912/projetos/claude/cecilia-fonseca-advogados/server.py
```

Acesse: **http://localhost:8000**

> Usar sempre o `server.py` customizado (não `python3 -m http.server`). Ele envia `Cache-Control: no-store` em todas as respostas, evitando problemas de cache do browser.

Para verificar se está rodando:
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/index.html
```

---

## Stack

- **HTML** puro — `index.html`
- **CSS** puro — `styles.css` (com `?v=N` para cache-bust)
- **JavaScript** puro — `script.js`
- Sem frameworks, sem build step, sem dependências npm

---

## Estrutura de arquivos

```
cecilia-fonseca-advogados/
├── index.html
├── styles.css
├── script.js
├── server.py          ← servidor local com no-cache headers
├── CLAUDE.md          ← este arquivo
└── assets/
    └── fotos/
        ├── IMG_1495.webp → practice section (foto lateral no <img>)
        ├── IMG_1499.webp → membership section bg (::before)
        ├── IMG_1500.webp → faq section bg (::before)
        ├── IMG_1502.webp → hero background (Torre Eiffel P&B com Cecília)
        ├── Logo CF - Branca.webp → logo fundo claro (nav + footer)
        └── (PNGs originais e demais IMG_*.webp ficam como fonte, sem uso ativo)

    assets/favicon.png    → favicon (gerado da Logo CF Branca, 256px)
    assets/og-image.jpg   → imagem Open Graph (hero redimensionado, ~210KB)
```

---

## GitHub

- **Repositório:** `https://github.com/Fonseca-06/cecilia-fonseca-advogados`
- **GitHub Pages:** `https://fonseca-06.github.io/cecilia-fonseca-advogados/`
- Branch: `main`

Git no projeto:
```bash
git -C /home/jpfm2912/projetos/claude/cecilia-fonseca-advogados add -A
git -C /home/jpfm2912/projetos/claude/cecilia-fonseca-advogados commit -m "mensagem"
git -C /home/jpfm2912/projetos/claude/cecilia-fonseca-advogados push
```

---

## Arquitetura de design atual

### Layout geral
- **Scroll-snap full-screen** — cada seção ocupa 100vh, o scroll trava entre seções
- `body { scroll-snap-type: y mandatory; height: 100vh; overflow-y: scroll; }`
- Cada seção: `scroll-snap-align: start; scroll-snap-stop: always;`

### Fotos laterais
- Fotos posicionadas como `background: url(...) right top/auto 100% no-repeat` no `::before`
- `auto 100%` mostra corpo inteiro sem corte vertical
- `right top` = foto no lado direito, alinhada ao topo
- Para seções Sobre e Contato: `left top` = foto no lado esquerdo

### Gradiente lateral
- Gradiente cobre apenas o lado do texto, fade para transparente onde a foto está
- Exemplo: `linear-gradient(to right, rgba(cor,0.99) 0%, rgba(cor,0.96) 42%, rgba(cor,0.35) 65%, rgba(cor,0) 85%)`
- Seções com foto à esquerda usam `linear-gradient(to left, ...)`

### Animação de transição
- `::before` inicia com `transform: scale(1.08); opacity: 0.82`
- Ao entrar na seção (`is-active`): `transform: scale(1.0); opacity: 1`
- Transição de 1100ms com `cubic-bezier(0.16, 1, 0.3, 1)`
- `initSectionTransitions()` no JS usa IntersectionObserver com `threshold: 0.45`

### Posicionamento do conteúdo
- Seções com foto à direita: `margin-left: clamp(28px, 5vw, 80px); max-width: min(700px, 52vw)`
- Seções com foto à esquerda: `margin-left: auto; margin-right: clamp(28px, 5vw, 80px)`

---

## Paleta de cores (guia visual da Cecília)

```css
--black: #141414;       /* carvão — seções escuras */
--ink: #141414;         /* texto principal claro */
--paper: #f4efe8;       /* creme quente — seções claras */
--red: #a01228;         /* vermelho escuro — hover, bordas */
--red-bright: #c41530;  /* vermelho primário — botões, CTAs */
--gold: #b8963c;        /* dourado — section kickers, logo */
--muted: #6e6e74;       /* cinza médio — texto secundário */
```

---

## Seções do site

| Seção | Classe | Foto de fundo | Cor base | Posição foto |
|---|---|---|---|---|
| Hero | `.hero-section` | IMG_1502 (Torre Eiffel) | Escuro | Full bg (`<img>`) |
| Como atendemos | `.proof-section` | — (marca d'água "CF" no `::before`) | Creme | — |
| Áreas de atuação | `.practice-section` | IMG_1495 (`<img>` lateral) | Creme claro | Direita |
| Como funciona | `.process-section` | — (gradientes radiais) | Escuro | — |
| O atendimento inclui | `.membership-section` | IMG_1499 (`::before`) | Creme escuro | Direita |
| Sobre | `.about-section` | — (marca d'água "CF" no `::before`) | Escuro | — |
| FAQ | `.faq-section` | IMG_1500 (`::before`) | Creme claro | Direita |
| Contato | `.contact-section` | — | Creme | — |

---

## Contatos da Cecília no site

- **WhatsApp:** 62 9 8300-2101
- **Email:** ceciliafonsecaadvogada@gmail.com

---

## Pendente / próximos passos

- [ ] Ajustar cores de fundo das seções (mencionado pelo usuário como próximo passo)
- [ ] Adicionar depoimentos de clientes
- [x] Adicionar número OAB (OAB/GO 20.963 · OAB/TO 4.208 — seção Sobre e footer)
- [x] Meta tags Open Graph (`og-image.jpg` gerado do hero)
- [x] Favicon com a logo CF (`assets/favicon.png`)
- [ ] Otimizar tamanho das imagens PNG (são muito pesadas — 2MB+ cada; as .webp já são as usadas no site)
- [ ] Validar com a Cecília o destaque "+1.000 casos resolvidos" frente ao Provimento 205/2021 da OAB (publicidade)
