# DGC Runner Agent — releases

Pacotes publicados do **DGC Runner Agent**, o agente que conecta os seus servidores ao **Delivery Center** para
criar e gerenciar runners self-hosted (GitHub Actions) a partir do Delivery Center.

Este repositório contém **apenas os pacotes** (em [Releases](../../releases)). Não instale nada daqui por conta própria:
**siga os passos que o Delivery Center mostra** na tela da sua infraestrutura, que já trazem a versão, os hashes e os
comandos certos para o seu workspace.

## Requisitos

* Linux com systemd (ou WSL2 com systemd habilitado), cgroup v2
* Node.js 22 ou mais recente
* acesso de saída HTTPS ao Delivery Center e ao GitHub

## Verificação

Cada release traz quatro arquivos:

| Arquivo | Para quê |
|---|---|
| `dgc-runner-agent-<versão>.tar.gz` | o pacote |
| `dgc-runner-agent-<versão>.tar.gz.sha256` | hash do pacote |
| `dgc-runner-agent-<versão>.release.json` | descrição da release (versão, hashes, commit de origem) |
| `dgc-runner-agent-<versão>.release.sig.json` | assinatura Ed25519 da descrição |

O instalador **recusa** um pacote cuja assinatura não confere com a chave pública embutida no próprio agente e no
Delivery Center. Por isso a segurança não depende de onde o arquivo foi baixado.

Chave de assinatura ativa: `dgc-runner-release-2026-11`
Impressão digital (SHA-256): `034dad64c6542fce397420cdab685d7c18e1ff05795e298819b003a4c7e8d002`
