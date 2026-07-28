# Aquário On-Chain 🐠

App full stack onde o usuário conecta a carteira Phantom e monta um aquário virtual, cada animal aquático adicionado sendo uma transação real de SOL na **devnet da Solana**. Feito para o desafio da Superteam Brasil no TDC Floripa 2026.

## O que o app faz

1. Conecta a wallet Phantom do usuário.
2. Mostra uma loja com 6 animais aquáticos, cada um com preço em SOL (devnet).
3. Ao clicar em "Adicionar ao aquário", monta e envia uma transação real transferindo SOL da wallet do usuário para a carteira da loja.
4. Após confirmação on-chain, o bichinho fica marcado como "no aquário" e mostra o link da transação no Solscan.

## Como rodar

Não precisa instalar nada — é um único arquivo HTML.

1. Baixe o `index.html`.
2. Suba direto pro GitHub (sem precisar de terminal — botão "Add file → Upload files" na página do repositório).
3. Instale a extensão [Phantom Wallet](https://phantom.app/).
4. No Phantom, troque a rede para **Devnet**: Configurações → Developer Settings → Change Network → Devnet.
5. Pegue SOL de teste: https://faucet.solana.com
6. **Importante:** teste sempre pelo link do deploy (Vercel), não abrindo o arquivo local direto — o app usa um módulo JavaScript (`type="module"`) que só funciona servido via `https://` ou `http://localhost`, não via `file://`.

## Configuração opcional

A constante `SHOP_WALLET` no código define o endereço que recebe os pagamentos de teste. Está usando o endereço público conhecido do "incinerador" da Solana. Se quiser receber o SOL de devnet numa carteira sua, troque pelo seu próprio endereço de devnet.

## Como colocar no GitHub (sem terminal)

1. Acesse https://github.com/new e crie um repositório público (ex: `aquario-on-chain`).
2. Na página do repositório, clique em "uploading an existing file".
3. Arraste o `index.html` (e o `README.md`).
4. Clique em **Commit changes**.

## Deploy (Vercel)

1. https://vercel.com → login com GitHub.
2. "Add New" → "Project" → selecione o repositório.
3. Não precisa configurar build (é estático) → **Deploy**.
4. Link público pronto em segundos.

## Stack

- HTML + CSS + JavaScript puro (sem build, sem dependências pra instalar)
- [`@solana/web3.js`](https://github.com/solana-labs/solana-web3.js) via `esm.sh`
- Phantom Wallet (browser extension)
- Solana Devnet
