# Security Writeups — blog

Blog de writeups (Jekyll). Primeiro post já incluído: a stack ISO 14443-4 no RC522.

## Rodar / hospedar

**Opção A — GitHub Pages (grátis, zero build):**
1. Crie um repo `seu-usuario.github.io` (ou qualquer repo) e suba estes arquivos.
2. Settings → Pages → Source: branch `main`. Pronto, ele renderiza o Jekyll sozinho.

**Opção B — na sua própria infra (você já self-hosta):**
```bash
gem install bundler jekyll
jekyll build          # gera site estático em _site/
# sirva _site/ no seu nginx/caddy, ou:
jekyll serve          # preview local em http://localhost:4000
```
`_site/` é estático puro — joga atrás do seu reverse proxy como qualquer SPA.

**Opção C — não quer Jekyll?** Os posts são Markdown com front matter padrão;
plugam direto em Astro, Hugo ou 11ty trocando só o layout.

## Antes de publicar
- Edite `_config.yml` (`author`, `url`).
- No post, troque `[link do repo]` pela URL do repositório com o código (sanitizado:
  publique a **stack T=CL** e os sketches, **sem** UIDs/dados de cartões reais).

## Roadmap de posts (portfólio hardware + software)
- [x] **hardware/RFID** — ISO 14443-4 na unha no RC522 *(este post)*
- [ ] **web** — primeiro lab do PortSwigger (ver abaixo)
- [ ] **cloud/infra** — flaws.cloud ou CloudGoat
- [ ] **crypto** — verificação de cryptograma SCP02 com vetor de teste
- [ ] **hardware** — side-channel com ChipWhisperer/SCALE

## Dica de alcance
Uma versão em **inglês** de cada post multiplica a visibilidade (recrutadores, CTFtime).
Dá pra manter PT + EN lado a lado (`/pt/`, `/en/`).
