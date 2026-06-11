# EstoqueFarma

App de inventário e controle de validade com leitor de código de barras
(GS1 / DataMatrix ANVISA). É um app web instalável (PWA): funciona offline
depois de aberto e não depende de loja de aplicativos.

Estes arquivos já estão prontos para publicar no **GitHub Pages** (gratuito,
com HTTPS e sem tela de senha no caminho).

---

## Publicar no GitHub Pages — passo a passo (sem linha de comando)

Tudo pode ser feito pelo navegador. É mais fácil no computador, mas dá para
fazer pelo próprio celular.

**1. Conta no GitHub**
Se ainda não tem, crie uma conta gratuita em https://github.com

**2. Criar o repositório**
- Clique em **New** (ou no `+` no canto superior direito → *New repository*).
- **Repository name:** `estoquefarma` (ou outro nome simples, sem espaços).
- Deixe como **Public**.
- Clique em **Create repository**.

**3. Enviar os arquivos**
- Na página do repositório, clique em **Add file → Upload files**.
- Abra a pasta que você descompactou e **selecione TODOS os arquivos de
  dentro dela** (o `index.html`, o `manifest.webmanifest`, o `sw.js`, os
  `icon-*.png`, etc.) e arraste para a área de upload.
  • Importante: arraste os **arquivos**, não a pasta inteira — eles precisam
    ficar na raiz do repositório.
  • O arquivo `.nojekyll` é oculto. No Mac, mostre arquivos ocultos com
    `Cmd + Shift + .` antes de selecionar. (Se ele acabar ficando de fora,
    o app funciona mesmo assim — é só um cinto de segurança.)
- Clique em **Commit changes**.

**4. Ligar o GitHub Pages**
- No repositório, vá em **Settings** (engrenagem) → no menu lateral, **Pages**.
- Em **Build and deployment → Source**, escolha **Deploy from a branch**.
- Em **Branch**, selecione **main** e a pasta **/ (root)** → **Save**.

**5. Pegar o endereço**
- Aguarde cerca de 1 minuto e atualize a página.
- No topo da seção **Pages** aparece o endereço, no formato:

      https://SEU-USUARIO.github.io/estoquefarma/

**6. Instalar no iPhone**
- Abra esse endereço no **Safari**.
- Toque em **Compartilhar** (quadrado com seta para cima).
- **Adicionar à Tela de Início** → **Adicionar**.
- O ícone aparece na tela inicial. Abre em tela cheia e funciona offline.

(No Android é parecido: abra no Chrome → menu ⋮ → *Adicionar à tela inicial*.)

---

## Atualizar o app depois
Para trocar por uma versão nova: no repositório, **Add file → Upload files**,
suba o `index.html` novo (substituindo o antigo) e dê *Commit*. Em ~1 minuto
o GitHub Pages atualiza. No celular, abra o app e ele pega a nova versão
(pode ser preciso fechar e reabrir uma vez, por causa do cache offline).

## Leitor de código de barras
Use um leitor em modo teclado (HID), USB ou Bluetooth — ele "digita" o código
no campo de leitura e o app processa sozinho. Para o **DataMatrix da ANVISA**
trazer **lote e validade** além do GTIN, o leitor precisa estar configurado
para **enviar o separador GS / FNC1** (opção no manual do aparelho, ou um
código de configuração que se escaneia). Sem isso, vem apenas o GTIN.

## Backup dos dados
Os dados ficam salvos no próprio dispositivo/navegador. Use **Exportar CSV**
na aba Estoque para guardar uma cópia (abre no Excel).

---

### Arquivos
| Arquivo | Função |
|---|---|
| `index.html` | o app |
| `manifest.webmanifest` | nome, ícone e cores do app instalado |
| `sw.js` | cache para funcionar offline |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | ícones |
| `apple-touch-icon.png` | ícone do iPhone |
| `favicon-64.png` | ícone da aba do navegador |
| `.nojekyll` | desliga o processamento Jekyll do GitHub (recomendado) |
