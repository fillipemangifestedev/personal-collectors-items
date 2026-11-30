# Coleção de Leite

Site estático de uma coleção de tampas de leite antigas: um item por dia, com foto, descrição e estado de conservação. Feito com HTML, CSS e JavaScript puro, sem dependências nem etapa de build.

## Páginas

| Página | Arquivo | Descrição |
| --- | --- | --- |
| Início | `index.html` | Grade com os 12 itens da coleção |
| Sobre | `about.html` | Texto sobre o colecionador e imagens decorativas laterais |
| Produto | `product-page/product-1.html` … `product-12.html` | Detalhe do item, botão **ADQUIRIR** e 3 sugestões |

O botão **CONTATOS** do cabeçalho (em todas as páginas) abre um formulário em modal.

```mermaid
flowchart LR
    index[index.html] --> p[product-page/product-N.html]
    index --> about[about.html]
    about --> index
    p --> index
    p --> about
    p -- "Você também pode gostar" --> p
```

## Estrutura de pastas

```
.
├── index.html
├── about.html
├── product-page/        # product-1.html … product-12.html
└── assets/
    ├── css/
    │   ├── style.css        # estilos base (desktop) + tokens
    │   └── responsive.css   # ajustes por breakpoint (desktop-first)
    ├── js/script.js         # modal de contato, máscara de telefone e envio
    ├── fonts/               # Archivo Black e Roboto Mono
    └── img/                 # icon/ e products/
```

## Como rodar

Não precisa instalar nada. Abra `index.html` no navegador ou, de preferência, sirva a pasta com um servidor local (por exemplo a extensão **Live Server** do VS Code ou `python -m http.server`).

## CSS

- **`style.css`**: reset, variáveis (`:root`), tipografia fluida com `clamp()` e o estilo de cada seção.
- **`responsive.css`**: abordagem **desktop-first**, com `max-width` em 1280, 1024, 768 e 480 px, mais `hover: none` (sem efeitos de hover no toque) e `prefers-reduced-motion`.
- **Tokens principais**: cores `--background-color-blue` / `--background-color-white`, fontes `--primary-font` (Archivo Black) e `--secondary-font` (Roboto Mono), tamanhos `--h-1-font-size` … `--a-font-size`.

### Breakpoints

| Largura | O que muda |
| --- | --- |
| ≤ 1280 px | Imagens do `about` saem das laterais e viram uma fileira abaixo do texto |
| ≤ 1024 px | Espaçamentos menores nos cards e no produto |
| ≤ 768 px | Grades de 1 coluna, espaçamentos do cabeçalho/rodapé reduzidos |
| ≤ 480 px | Cabeçalho quebra linha, título principal menor, áreas de toque maiores |
| altura ≤ 520 px | Formulário ocupa a altura toda (celular deitado) |

## Formulário de contato

- O envio é feito por `fetch` (POST, `FormData`) para o endpoint definido no atributo `action` do `<form class="form-help">` ([Formcarry](https://formcarry.com)).
- O telefone usa máscara `(00) 0 0000-0000` e validação por `pattern`.
- Fecha com clique no fundo escuro ou `Esc`.
- O mesmo bloco de formulário está repetido em todas as páginas. Ao mudar um campo, altere em todas.

## Pendências conhecidas

- Textos `lorem ipsum` em `about.html` e nas páginas de produto.
- O botão **ADQUIRIR** ainda não tem ação.
- As imagens não têm `width`/`height` no HTML (pode haver pequeno deslocamento de layout durante o carregamento).

## Autor

Feito por [Fillipe Mangifeste](https://github.com/fillipemangifestedev). © 2025
