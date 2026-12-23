# RADAR
### Registro Administrativo de Despachos, Andamentos e Responsáveis.

Aplicação web interna (100% na rede local da Polícia Civil do Ceará — PCCE/GABDG, executada 100% via **Docker** em qualquer sistema operacional) para catalogar PDFs de processos administrativos vindos do **Suite**, detectar processos semelhantes e atualizações de NUP, apoiar a distribuição entre analistas e administradores e dar controle completo de prazos, despachos externos e urgências.

Consulte o planejamento completo em [docs/PLANEJAMENTO.md](docs/PLANEJAMENTO.md), o guia técnico de instalação e manutenção em [GUIA_INSTALACAO_MANUTENCAO.pdf](GUIA_INSTALACAO_MANUTENCAO.pdf), o manual de backups e restauração em [BACKUPS.pdf](BACKUPS.pdf) e o tutorial prático para a equipe em [TUTORIAL.pdf](TUTORIAL.pdf).

## Funcionalidades da Plataforma

### Entrada, Leitura de PDF e Catalogação
- **Extração automática do Suite e detecção de Habeas Corpus (`HC`):** leitura geométrica de capa em 2 colunas (`NUP`, `Assunto`, `Interessado`, `Órgão/Unidade`, `Nível de acesso`, `Prioridade`, `Prazo`), folhas de despacho e detecção automática de **Habeas Corpus (HC)** para passar na frente de qualquer fila como `Urgente`.
- **OCR automático para PDFs escaneados:** acionamento automático do **Tesseract OCR** (`por`) com prévia e selo `OCR` quando o PDF for imagem.
- **Entrada Unitária e em Lote:** upload individual (com prévia do PDF lado a lado e leitura imediata) ou em lote (drag-and-drop para fila de catalogação), com opção de descartar PDF enviado por engano.
- **Classificação completa com pré-preenchimento automático:** sugestão automática na triagem para **Demanda Interna/Externa**, **Origem (Setor)**, **Etiquetas**, **Prazo** e trecho inicial de **Resumo** (sempre editáveis pelo operador), além de etiquetas configuráveis (com exclusão e opção `Outros`), datas no padrão brasileiro (`dd/mm/aaaa`) e atalhos rápidos de prazo (`+3d`, `+5d`, `+10d`).

### Semelhantes, Vínculos e Atualizações de NUP
- **Detecção de processos semelhantes:** busca automática em tempo real (via FTS5) durante o preview, digitação do resumo ou revisão de lote, com atalhos para **Usar mesmo responsável** e **Vincular como relacionado**.
- **Processos Relacionados:** vínculo bidirecional exibido na ficha dos processos conectados, com vinculação manual por NUP ou remoção a qualquer momento.
- **Detecção de NUP já catalogado (sem duplicar, PDF mais novo):** ao subir um PDF existente, solicita confirmação (`Sim | Cancelar`) para substituir o PDF anterior mantendo apenas a versão mais nova em disco, mantendo com o analista atual (se em aberto) ou reabrindo como **Retorno** (se concluído).

### Distribuição e Acompanhamento Diário
- **Quadro ao vivo da equipe e sugestão sem chefia:** lista carga atual (abertos, urgentes, atrasados), disponibilidade (`Ativo`, `Férias`, `Afastado`) de Analistas e ADMs e sugestão ponderada de menor carga entre analistas, com atalho `Ctrl+Enter` para distribuir e avançar na fila.
- **Painel Gabinete com resumo mensal e total:** KPIs em tempo real (aguardando distribuição, em andamento, urgentes, vencidos, vencendo em 48h, entradas/concluídos hoje, despachos externos) e contadores mensais/totais no rodapé (cadastrados no mês com quebra Interna/Externa, concluídos no mês, total no sistema e HCs abertos).
- **Minha Fila e Ficha com trilha *Passou por*:** ordenação automática priorizando `HC` → `Urgente` → `Alta` → prazo, histórico cronológico de todos os servidores por quem o processo passou, botão **Copiar NUP** em 1 clique e registro de andamentos/reatribuições.

### Despachos Externos e Aba `Despachos`
- **Despachar para Outro Setor:** botão destacado na ficha do processo que abre popup exigindo **Setor de destino** (da lista oficial cadastrada pelos ADMs), **Anotação** obrigatória e **Prazo de volta** opcional, ajustando automaticamente o status para `Aguardando Retorno`.
- **Aba dedicada `Despachos`:** painel de acompanhamento (*Em Trânsito* vs *Retornados*) com filtros por setor, busca e prazo de volta, além de botão **Registrar Retorno** (que também acende a marcação `Retorno` junto com o retorno automático via PDF atualizado na Triagem), devolvendo o processo para `Em Análise` com o mesmo responsável.

### Busca Inteligente e Arquivamento de Concluídos
- **Busca Global Rápida (`Ctrl+K` ou `/`) e Catálogo (`SQLite FTS5`):** filtram por padrão apenas processos **não concluídos** para manter respostas rápidas (com opção **Incluir concluídos** nas duas telas). Pesquisa em NUP parcial, resumo, interessado, setor de origem, etiquetas, observações e texto completo dos PDFs com snippets e **Filtros avançados** agrupados no Catálogo (incluindo `HC`, `Demanda Interna/Externa` e `Origem (Setor)`).
- **Diretório separado para concluídos (`data/concluidos/`):** ao concluir um processo, seus PDFs são movidos automaticamente de `data/pdfs/` para `data/concluidos/` (facilitando arquivamento e limpeza pela TI).

### Notificações e Alertas Alarmantes
- **Alertas em tempo real (SSE + SMTP opcional) e limpeza de lidas:** avisos ao vivo de novas atribuições, retornos, urgências e atualizações, com limpeza automática diária de notificações lidas e botão manual **Limpar lidas**.
- **Popup alarmante com som e Soneca:** alerta sonoro offline (Web Audio API) para prazos próximos/atrasados (ADMs alertados apenas no vencimento do mesmo dia ou atraso), `HC`, retornos de despacho e urgências, exigindo **comentário de atualização** antes de adiar (`Adiar 2h`, `Adiar 4h` ou `Até amanhã`).

### Perfis, Operação Local e Tipografia
- **Acesso operacional unificado vs. Gestão ADM:** `Analista`, `Catalogador` e `Administrador` compartilham todas as telas operacionais; apenas `ADMIN` gerencia equipe (suportando múltiplos ADMs e proteção ao ADM principal), etiquetas (criar/editar/excluir), setores (criar/editar/desativar/excluir), auditoria, exclusão de processo e backup.
- **Modo Consulta vs. Modo Edição (`ADMIN`):** visão diária enxuta para os administradores, liberando telas e controles de edição sob demanda.
- **Identidade Visual PCCE, Segurança e Backup Offline:** interface com identidade visual da **PCCE** (`v2.0.0` — paleta institucional preto/branco/cinza com destaque âmbar e brasão da PCCE), barra de navegação abaixo do topo, modais nativos e fonte **Montserrat** embarcada localmente; sessões server-side (`scrypt`) com rate limit de login e troca obrigatória no 1º acesso, proteção CSRF, cabeçalhos CSP offline e backup consistente online em `.tar.gz` (`sistema.db` WAL + `pdfs/` + `concluidos/`), 100% em rede interna.

## Execução com Docker

> Pré-requisitos únicos: **Git** e **Docker** (com plugin **Docker Compose**). O procedimento abaixo é o mesmo para Windows, Linux ou macOS — Python e Tesseract OCR (`por`) já vêm embutidos na imagem.

1. Copie `.env.example` para `.env`, defina uma senha forte em `ADMIN_INITIAL_PASSWORD` (mantenha `SISTEMA_DATA_DIR=/app/data`) e crie a pasta local de dados:
   ```bash
   mkdir -p data   # no Windows PowerShell/CMD: mkdir data
   ```
2. Construa e inicie o contêiner em segundo plano:
   ```bash
   docker compose up -d --build
   ```
3. Acesse `http://127.0.0.1:3000` (ou `http://<IP_DA_MAQUINA>:3000` na rede interna; login inicial `chefe`, com troca obrigatória no 1º acesso). Os dados (`sistema.db`, `pdfs/`, `concluidos/`, `pendentes/` e `backups/`) ficam persistidos em `./data`.
4. Comandos essenciais do dia a dia:
   - Ver logs em tempo real: `docker compose logs -f`
   - Reiniciar o serviço: `docker compose restart`
   - Parar o contêiner (sem apagar `./data`): `docker compose down`
   - Atualizar versão: `git pull && docker compose up -d --build`

## Backup Manual / Agendado

```bash
docker compose exec radar sistema-policia backup
# ou via painel web: Equipe & Backup -> Gerar e Baixar Backup Completo (.tar.gz)
```

Veja o passo a passo completo de agendamento diário, retenção, verificação de integridade e restauração em [BACKUPS.pdf](BACKUPS.pdf).

## Testes Automatizados (Ambiente de Desenvolvimento)

```bash
uv run pytest -v
```

## Licença
Copyright © 2026 Mateus Bandeira. Todos os direitos reservados.
Disponível apenas para visualização. Se deseja modificar ou utilizar de alguma forma, entrar em contato com o dono do repositório.
