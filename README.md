# Tabcraft

## Modo leve e offline
- **Modo leve ⚡**: liga sozinho em celular fraco (memória ≤ 2 GB ou ≤ 4 núcleos), pelo botão ⚡ no topo ou com `?lite=1` no endereço (`?lite=0` desliga naquela visita). Desliga animações/transições/`backdrop-filter`/sombras (inclui a vibração da corda e o desfoque dos modais), tira a rolagem suave e simplifica o som (sem harmônicos extras nem ruído de palheta).
- **Offline**: não há áudios externos para baixar — o som da guitarra é sintetizado no aparelho. As bibliotecas de CDN (Tailwind, Lucide, fonte e jsPDF) são guardadas pelo service worker no primeiro uso; a primeira visita precisa de internet.
