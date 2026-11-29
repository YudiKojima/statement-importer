# 0009 — Exceções do gate do Trivy com prazo

**Data:** 2026-11-29
**Status:** Aceito
**Fase:** pós-04

## Contexto

O gate do Trivy ([ADR 0007](0007-provas-executaveis-contra-o-stack-real.md)) falha com qualquer CVE `CRITICAL` que tenha correção disponível. Em novembro de 2026, quatro CVEs do nginx 1.30.6 (mail proxy, HTTP/2 e HTTP/3) passaram a derrubar o gate. A correção existe no nginx 1.30.7, mas a `nginxinc/nginx-unprivileged` ainda não publicou imagem com ela, e o `apk upgrade` do Dockerfile não alcança o nginx: o pacote vem do nginx.org e fica fixado no `/etc/apk/world` da imagem. Sem exceção, nenhum PR passa e o `master` não publica imagens até o upstream reagir.

## Decisão

CVEs que não se aplicam à configuração do projeto podem ser ignoradas no gate por um `.trivyignore` na raiz. Cada entrada tem a justificativa num comentário e um prazo (`exp:`) de no máximo duas semanas; vencido o prazo, a CVE volta a derrubar o gate.

## Alternativas consideradas

- **Trocar o nginx do nginx.org pelo do Alpine** (1.30.8): corrige de fato, mas muda paths, usuário e configuração que a imagem unprivileged ajusta, e exige reverificar o proxy inteiro por causa de CVEs que não o afetam.
- **Esperar a imagem nova**: deixa o CI vermelho e o `publish` parado por tempo indefinido.
- **Ignorar sem prazo**: a exceção ficaria esquecida depois que a imagem corrigida saísse.

## Consequências

- A exceção só vale para o gate. O relatório chiseled × padrão do job summary continua contando todas as CVEs.
- Quando a imagem corrigida sair, a base é atualizada e as entradas saem do `.trivyignore`. Se o prazo vencer antes, o gate falha e obriga a reavaliar.
- Adicionar uma exceção exige mostrar, no comentário, por que a configuração do projeto não é afetada.
