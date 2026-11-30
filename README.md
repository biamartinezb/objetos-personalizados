# Tela "Objetos personalizados" — versão protegida por senha

Página estática com a recriação da tela de Objetos personalizados (Tangram),
**criptografada com senha** usando [StatiCrypt](https://github.com/robinmoisson/staticrypt).

## Como funciona

- O `index.html` deste repositório contém **apenas o conteúdo cifrado**
  (AES-256) e uma tela de senha. Não há texto ou imagem legível no arquivo.
- Quem abre o link vê o campo de senha; ao digitar a senha correta, o
  navegador descriptografa a página localmente — nada é enviado a servidor.
- A senha pode ser compartilhada por fora (WhatsApp, Slack etc.). O
  repositório pode ser público sem problema: sem a senha, o conteúdo não é
  acessível.

Limitações a ter em mente: é uma senha compartilhada (não há usuários
individuais), e quem tiver o arquivo cifrado pode tentar adivinhar a senha
offline — por isso use uma senha longa. Se precisar de controle de acesso por
pessoa/e-mail, a alternativa é Cloudflare Access (gratuito até 50 usuários).

## Alterar a senha

O sal da criptografia está em `../.staticrypt.json` (ele não é sensível e pode
ficar fora do repositório). Para re-criptografar com outra senha, a partir da
pasta `Objetos Personalizados`:

```bash
npx staticrypt@3 publicacao-tela/index.html -p "NOVA-SENHA" \
  -d publicacao-tela-protegida --remember 30 \
  --template-title "Objetos personalizados" \
  --template-instructions "Digite a senha para acessar a tela." \
  --template-button "Acessar" --template-error "Senha incorreta." \
  --template-placeholder "Senha" \
  --template-remember "Lembrar neste navegador" \
  --template-color-primary "#1B4F72" \
  --template-color-secondary "#154360"
```

## Publicação

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
O `index.html` desta pasta deve ficar na raiz do repositório publicado.
