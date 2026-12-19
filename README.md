# Aprovação de artes · Dra. Mayara Mello

Site simples para a cliente aprovar as artes de dezembro: uma arte por vez, botão verde "GOSTEI, PODE POSTAR" e botão rosa "QUERO MUDAR". No final, um botão envia o resumo pelo WhatsApp.

- Trocar uma arte: substitua o arquivo em `artes/` com o mesmo nome (1080 × 1350 px).
- Adicionar: coloque o arquivo em `artes/` e inclua uma linha em `ARTES` no `index.html` (carrossel = `id-1.jpg`, `id-2.jpg`… e `fotos: N`).
- Nova rodada: mude `storageKey` no `CONFIG` para a cliente começar do zero.
- `CONFIG.whatsapp` fica vazio de propósito: o WhatsApp abre com o texto pronto e a cliente escolhe o grupo da agência.
