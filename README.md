# LM → SAP B1 — Canal de Atualização

Canal oficial de distribuição de atualizações da extensão **LM → SAP B1**,
desenvolvida por **Sergio Mazer** para uso interno na Fertron (automatiza o
preenchimento de Estrutura de Produtos no SAP Business One a partir de
listas de materiais).

Este repositório **não contém código-fonte**. Ele serve apenas dois
arquivos, lidos automaticamente pelas extensões já instaladas:

| Arquivo          | Conteúdo                                             |
|------------------|-------------------------------------------------------|
| `versao.json`    | Número da versão mais recente disponível               |
| `payload.json`   | Pacote da extensão, **criptografado e assinado digitalmente** |

## Como funciona

A cada instalação, a extensão verifica periodicamente este endereço. Ao
encontrar uma versão mais nova:

1. Baixa `payload.json`.
2. Confere a **assinatura digital** (ECDSA P-256) do pacote — um pacote sem
   assinatura válida é recusado automaticamente, mesmo que alguém o
   substitua aqui.
3. Decifra o conteúdo (AES-256-GCM) usando a licença ativa no navegador de
   quem instalou.

Nenhuma chave privada, segredo de licença ou dado de usuário passa por
este repositório — apenas o pacote cifrado e o número da versão.

## Publicação

Os arquivos aqui são gerados e publicados automaticamente pelo processo
interno de build (`publicar.mjs`). Não edite manualmente.

---

🔒 Repositório público apenas para servir este canal de atualização.
Uso restrito à ferramenta interna da Fertron.
