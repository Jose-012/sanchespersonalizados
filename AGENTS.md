# AGENTS.md — site_do_amigo_gabriel (Sanches Personalizados)

Este arquivo é o guia de operação para agentes (Jcode e outros) que trabalham neste repositório. Ele descreve o projeto, as convenções, os fluxos de trabalho e como usar **swarms de agentes** de forma segura e eficaz.

---

## 1. Visão geral do projeto

- **Nome:** Sanches Personalizados
- **Tipo:** site estático (frontend apenas), sem build, sem backend, sem banco de dados.
- **Stack:** HTML5 + CSS3 + JavaScript vanilla (ES modules não usados; tudo em `<script>` inline).
- **Idioma do projeto:** português do Brasil (pt-BR).
- **Arquitetura:** página única (`inicio.html`) com seções por âncora (`#produtos`, `#como-funciona`, `#faq`, `#contato`), carrinho de compras em memória (`localStorage` não é usado), galeria modal de produtos, envio de pedido via WhatsApp (`wa.me`), efeito de neve natalina e animação separada em `teste.html`.
- **Arquivos principais:**
  - `inicio.html` — site principal (HTML + CSS importado + JS inline).
  - `style.css` — estilos (variáveis em `:root`, grid responsivo, cart drawer, gallery modal).
  - `teste.html` — animação autônoma do Papai Noel (CSS keyframes), não faz parte do site principal.
  - `fotos/` — apenas imagens de referência enviadas pelo WhatsApp (não usadas diretamente pelo site; as fotos dos produtos vêm do Postimg via URLs em `inicio.html`).

**Não há:**
- Gerenciador de pacotes (`package.json`, `npm`, `yarn`, `pnpm`).
- Framework (React, Vue, etc.).
- Servidor de desenvolvimento ou build passo.
- Testes automatizados.
- CI/CD.
- Versionamento Git (o repositório não é um git repo no momento).

---

## 2. Convenções de código

### 2.1 HTML (`inicio.html`)
- Idioma: `<html lang="pt-BR">`, charset `UTF-8`, viewport responsivo.
- Estrutura semântica: `<header>`, `<section>`, `<footer>`, `<nav>`.
- Tudo o que é interativo (carrinho, galeria, categorias, FAQ) é renderizado por JS inline no final do `<body>`.
- Imagens de produto vêm de URLs externas (Postimg). Não salvar arquivos de produto na pasta `fotos/` a menos que o usuário peça explicitamente.
- Não adicionar dependências externas (CDN de JS/CSS) sem consultar o usuário. O Google Fonts já está importado no CSS.

### 2.2 CSS (`style.css`)
- Variáveis de design tokens em `:root` (`--paper`, `--ink`, `--gold`, etc.). Usar sempre variáveis, nunca cores hard-coded.
- Fontes: `Playfair Display` (títulos), `Dancing Script` e `Work Sans` (corpo), via Google Fonts.
- Responsividade: breakpoints em `@media(max-width:820px)` e `@media(max-width:480px)`. Mobile-first não é estrito; ajustar ambos.
- Nomes de classes em kebab-case, descritivos (`.card`, `.drawer-item`, `.gallery-overlay`).
- Não usar `!important`. Preferir classes utilitárias existentes.

### 2.3 JavaScript (inline em `inicio.html`)
- Variáveis globais no escopo do `<script>`: `products`, `cart`, `categories`, `faqs`, `canecaModels`, `canecaPhotoPool`, `icons`.
- Funções nomeadas em camelCase (`renderProducts`, `addToCart`, `sendToWhatsapp`, `openGallery`).
- Estado do carrinho em objeto `cart = { id: qtd }`, renderizado reativamente por `renderCart()`.
- Envio de pedido: `sendToWhatsapp()` monta a mensagem e abre `https://wa.me/5595991353265?text=...`.
- Não usar `eval`, `innerHTML` com dados não confiáveis sem escapar, nem `localStorage` (o carrinho é apenas de sessão).

### 2.4 Nomeação e comentários
- Comentários em português do Brasil.
- Manter comentários existentes que explicam decisões de negócio (ex: distribuição provisória de fotos, categorias "em breve").

---

## 3. Como trabalhar neste repositório

### 3.1 Antes de qualquer mudança
1. Leia `inicio.html`, `style.css` e este AGENTS.md.
2. Entenda qual seção está sendo tocada (produtos, carrinho, galeria, FAQ, rodape, animação).
3. Não remova funcionalidades existentes sem consenso do usuário.
4. Se for alterar preços, descrições ou fotos de produtos, edite os arrays `canecaModels` e `canecaPhotoPool` no script de `inicio.html`.

### 3.2 Fluxo de edição
1. Faça a menor alteração possível que resolva o problema.
2. Teste abrindo `inicio.html` diretamente no navegador (arquivo estático, sem servidor). O caminho confiável é `xdg-open inicio.html` (ou duplo clique); a automação de navegador (bridge do Firefox) pode não estar disponível nesta sessão.
3. Verifique responsividade em desktop e mobile (redimensione a janela).
4. Confirme que o carrinho, a galeria e o WhatsApp continuam funcionando.
5. Não faça commit (não há git configurado). Se o usuário inicializar git, use mensagens em português, no formato `tipo: descrição curta`.

### 3.3 O que NÃO fazer
- Não criar `package.json`, `webpack`, `vite`, `tailwind` etc. sem autorização.
- Não inventar preços, produtos ou fotos de categorias que estão "em breve".
- Não excluir a pasta `fotos/` nem suas imagens (são referência do usuário).
- Não alterar o número de WhatsApp (`5595991353265`) nem o link do Instagram sem pedir ao usuário.

---

## 4. Swarms de agentes — quando e como usar

Este projeto é pequeno (3 arquivos principais + pasta de fotos). **Não use swarms por padrão.** Use swarms apenas quando o trabalho se dividir naturalmente em tarefas independentes e paralelizáveis.

### 4.1 Quando usar swarm (critérios)

Use swarm se atender **pelo menos um** dos seguintes:

| Critério | Exemplo neste projeto |
|----------|----------------------|
| Várias seções independentes a editar ao mesmo tempo | Atualizar CSS do cart + FAQ + galeria em paralelo |
| Revisar múltiplos arquivos isoladamente | Checar `inicio.html`, `style.css`, `teste.html` separadamente |
| Gerar conteúdo para várias categorias de produtos | Escrever descrições para canecas, garrafas, topos de bolo |
| Testar em múltiplos tamanhos de tela/breakpoints | Verificar 820px, 480px e desktop simultaneamente |

### 4.2 Quando NÃO usar swarm

- Alteração única e localizada (ex: trocar um preço).
- Trabalho com dependência estrita (A precisa terminar antes de B).
- O usuário pediu algo simples e direto.
- Qualquer ação destrutiva ou não reversível (excluir arquivos, mudar dados de contato).

### 4.3 Como coordenar um swarm

Use a ferramenta `swarm` com `action=spawn`:

1. **Defina o `label`** — nome curto da todo lane (ex: `revisao-css`, `conteudo-produtos`).
2. **Defina `tasks`** — lista ordenada de tarefas, cada uma com descrição completa. Dê a cada worker uma lane com múltiplos itens, não uma única tarefa miúda.
3. **Defina `prompt`** — contexto extra (não tarefas): arquivos envolvidos, convenções deste AGENTS.md, restrições.
4. **Aguarde membros** (`await_members`) antes de integrar os resultados.
5. **Pare workers ociosos** quando terminar (`stop`).

Exemplo de chamada (modelo, não copiar cegamente):

```bash
swarm action=spawn label="revisao-responsivo" \
  tasks="['Revisar breakpoint 820px em style.css', 'Revisar breakpoint 480px em style.css', 'Verificar overflow do hero em mobile']" \
  prompt="Projeto site_do_amigo_gabriel. Arquivos: style.css. Convenções: variáveis :root, kebab-case, não usar !important. Não alterar comportamento desktop." \
  timeout_minutes=10
```

### 4.4 Padrões para workers de swarm

Cada worker deve:

- Ler este AGENTS.md antes de começar.
- Trabalhar em seu próprio escopo (arquivo ou seção definida na tarefa).
- Não editar o mesmo arquivo que outro worker (evitar conflitos).
- Reportar o que fez e quaisquer decisões de negócio tomadas.
- Não executar ações destrutivas sem confirmação.

### 4.5 Integração dos resultados

Após `await_members`:

1. Leia os relatórios de cada worker.
2. Aplique as mudanças se estiverem corretas.
3. Teste o site completo (`inicio.html` no navegador).
4. Atualize este AGENTS.md se surgirem novas convenções.

---

## 5. Checklist de qualidade (antes de entregar qualquer mudança)

- [ ] O site abre diretamente no navegador (duplo clique em `inicio.html`).
- [ ] Navegação por âncora funciona (`#produtos`, `#como-funciona`, `#faq`, `#contato`).
- [ ] Carrinho: adicionar, alterar quantidade, remover, ver total.
- [ ] Botão "Enviar pedido pelo WhatsApp" monta mensagem correta.
- [ ] Galeria de produtos abre e navega entre imagens.
- [ ] Categorias filtram produtos corretamente.
- [ ] Efeito de neve natalina não quebra o layout.
- [ ] Responsividade: menu hamburguer abre/fecha em mobile.
- [ ] Sem cores hard-coded fora das variáveis `:root`.
- [ ] Comentários em português do Brasil mantidos ou adicionados.

---

## 6. Exemplo de tarefa para um agente (modelo)

```
Tentativa: Adicionar novo produto de caneca
Arquivo: inicio.html (array canecaModels e canecaPhotoPool)
Regras:
- Não inventar preço. Usar preço real informado pelo usuário.
- Adicionar ao array canecaModels com os campos: name, price, priceTo(opcional), moq(opcional), desc.
- Adicionar fotos ao canecaPhotoPool se houver URLs.
- Não tocar em categorias que estão "em breve".
- Após editar, abrir inicio.html no navegador e confirmar que o novo card aparece na grade.
```

---

## 7. Contato e decisões de negócio

- WhatsApp da loja: `55 99135-3265` (link `https://wa.me/5595991353265`).
- Instagram: `https://instagram.com/sanchespersonalizados`.
- Endereço: Rua Ouro Verde, 1023, Jardim Primavera, Boa Vista - RR, 69314-246.
- Horário: Seg a sáb, 08:00 às 21:00.
- Entrada de 50% para iniciar produção. Nota fiscal em todos os pedidos.

Qualquer alteração nesses dados deve ser aprovada pelo usuário antes de ser feita.

---

*Este AGENTS.md é um documento vivo. Atualize-o sempre que uma nova convenção, arquivo ou fluxo de trabalho for estabelecido no projeto.*
