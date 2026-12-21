# Cibersegurança — Mengão em Tempo Real

Documento do **agente de cibersegurança** da redação: o papel responsável por
proteger as páginas e as contas do projeto para que a conta cresça sem ser
invadida, suspensa ou usada para golpe contra a Nação.

## Ativos protegidos

| Ativo | O que é | Risco principal |
|---|---|---|
| Blog (`blog/`) | Site estático com as matérias que ancoram os posts | Publicar arquivo sensível, link malicioso, perder o conteúdo |
| Conta no X `@mengaotemporeal` | Canal de publicação, marcada como automatizada e gerenciada por `@EncryptedOff` | Invasão, postagem fraudulenta, suspensão |
| E-mail `mengaotemporeal@gmail.com` | Chave de recuperação da conta do X e dos cadastros do projeto | Se o e-mail cair, cai tudo que ele recupera |
| Conta gerenciadora `@EncryptedOff` | Conta pessoal que gerencia a automação no X | Comprometimento atinge o projeto e a conta pessoal |
| Repositório / hospedagem (GitHub Pages ou similar) | Onde blog e código serão publicados, tudo de graça | Segredo commitado, conta invadida, site adulterado |
| Links de afiliado (`config/afiliados.json`) | Monetização futura | Link trocado por golpe, conta de afiliado invadida |

## Papel do agente de cibersegurança

- **Prevenir:** manter o checklist abaixo em dia (senhas, 2FA, sessões,
  permissões, backups) e revisar qualquer mudança antes de publicar.
- **Auditar:** rodar `src/agents/ciberseguranca.py` na rotina semanal e antes
  de cada publicação do blog/repositório; guardar o relatório gerado em
  `blog/relatorio-seguranca.md`.
- **Revisar links:** todo link externo novo (fonte, afiliado, parceiro) passa
  pela revisão de links antes de entrar em matéria ou post.
- **Responder:** se algo der errado (invasão, post estranho, e-mail de alerta),
  seguir o plano de resposta a incidente deste documento e registrar no
  registro de incidentes.
- **Treinar a redação:** phishing e engenharia social são o vetor nº 1 contra
  contas de torcida em crescimento; o agente mantém as regras abaixo vivas.

Regra de ouro: **nenhuma senha, chave ou código de verificação é compartilhado
em chat, e-mail ou documento do projeto.** Senha se digita só na tela oficial
do serviço ou no cofre seguro; código de verificação não se passa para ninguém,
nem para "suporte" de plataforma alguma.

## Checklist de proteção

### Senhas

- [ ] Senha **forte e única** para cada conta (X do projeto, Gmail do projeto,
      GitHub, programas de afiliado): frase longa ou 16+ caracteres gerados.
- [ ] Senhas guardadas em **gerenciador de senhas / cofre seguro**, nunca em
      arquivo do projeto, bloco de notas ou conversa.
- [ ] **Trocar qualquer senha que já tenha sido exposta** (digitada em chat,
      print, e-mail) — exposição conhecida = senha queimada, mesmo que "ninguém
      tenha visto".
- [ ] Nunca reutilizar a senha da conta pessoal na conta do projeto (e vice-versa).
- [ ] Revisar senhas a cada 6 meses ou após qualquer alerta de vazamento.

### Verificação em duas etapas (2FA)

- [ ] 2FA ativada no **Gmail do projeto** (app autenticador ou chave de
      segurança; SMS só como último recurso).
- [ ] 2FA ativada no **X `@mengaotemporeal`** e na conta gerenciadora
      `@EncryptedOff`.
- [ ] 2FA ativada no **GitHub** (hospedagem/repositório) e nos programas de
      afiliado.
- [ ] Códigos de recuperação (backup codes) gerados e guardados **fora** das
      contas (cofre seguro / papel guardado), nunca em print no celular.
- [ ] E-mail e telefone de recuperação conferidos e atualizados em todas as
      contas; o Gmail do projeto não pode ser a única recuperação de si mesmo.

### Sessões ativas e dispositivos

- [ ] Revisar mensalmente as **sessões ativas** do X e do Google: encerrar
      qualquer sessão/dispositivo não reconhecido.
- [ ] Revisar **apps conectados** (X: Configurações → Segurança → Apps e
      sessões; Google: Segurança → Acesso de terceiros) e revogar o que não
      for do projeto. Decisão vigente: **sem chaves de API do X** — se aparecer
      app/chave que ninguém criou, tratar como incidente.
- [ ] Manter a marcação de **conta automatizada** ativa no X, gerenciada por
      `@EncryptedOff` (regra da plataforma e proteção contra suspensão).
- [ ] Alertas de login por e-mail ativados; alerta inesperado = investigar no
      mesmo dia, não "depois".

### Permissões e repositório

- [ ] `.env` **fora do git** (coberto pelo `.gitignore`) e sem valores reais em
      `.env.example` — só nomes das variáveis, valores vazios.
- [ ] Nenhum segredo hardcoded no código: chave/token/senha só via variável de
      ambiente ou cofre. A auditoria local procura isso automaticamente.
- [ ] Antes do primeiro `git push`: rodar a auditoria e conferir `git status`
      arquivo por arquivo. Segredo que entrou no histórico do git está vazado,
      mesmo apagando depois — a correção é **trocar a credencial**.
- [ ] Repositório com o mínimo de colaboradores; quem não precisa de escrita,
      não tem escrita. Se o blog for público, o repositório pode ser público
      **somente** depois da auditoria limpa.
- [ ] Dependências mínimas e conhecidas (`requirements.txt` enxuto); nada de
      script de terceiros colado no blog sem revisão (script externo = código
      de estranho rodando na página da Nação).

### Backups do blog e do estado

- [ ] Blog versionado (git) = backup do conteúdo e do histórico de matérias.
- [ ] `data/state.json` (cota, posts já feitos, pendências) com cópia de
      segurança antes de mudanças grandes; perder o estado = risco de post
      duplicado e estouro de cota.
- [ ] Regra 3-2-1 simplificada: cópia no repositório, cópia local e cópia fora
      da máquina (nuvem/Drive) das pastas `blog/`, `config/` e `data/`.
- [ ] Testar a restauração de vez em quando: backup que nunca foi restaurado
      é só uma esperança.
- [ ] Assets (cards, foto de perfil, banner) guardados junto do projeto, não
      só na conta do X.

### Revisão de links de afiliado e links externos

- [ ] Link de afiliado só de programa oficial (Amazon Associados, Awin,
      Shopee Afiliados, Mercado Livre etc.), colado de dentro do painel do
      programa — nunca de mensagem de "parceiro" em DM.
- [ ] Conferir o domínio final do link antes de salvar em
      `config/afiliados.json`: HTTPS, domínio conhecido, sem encurtador
      estranho, sem domínio parecido com o oficial (ex.: `amaz0n`, `shopee-*.xyz`).
- [ ] Link de afiliado **nunca** no post principal; só no auto-reply, 1 a cada
      3 notícias e após gol/vitória (regra editorial e de alcance).
- [ ] Links de fontes nas matérias: HTTPS, veículo reconhecido, e o texto do
      link dizendo de onde é a fonte. A auditoria lista todos os domínios
      externos do blog para revisão.
- [ ] Mudou um link de afiliado? Registrar quem mudou, quando e por quê no
      registro de incidentes (mudança de link é o golpe clássico em conta
      invadida).

### Phishing e engenharia social

- [ ] Desconfiar de DM/e-mail de "suporte do X", "verificação da conta",
      "selo azul grátis", "parceria paga" pedindo login, código ou clique:
      plataforma nenhuma pede senha ou código por mensagem.
- [ ] Alerta de direitos autorais, suspensão ou "atividade suspeita" só se
      confere **dentro** do app/site oficial, digitando o endereço — nunca pelo
      link da mensagem.
- [ ] Proposta comercial (patrocínio, afiliado, "gerente de conta") só avança
      por canal verificável e sem instalar nada, sem baixar "contrato" executável
      e sem logar em página enviada pelo proponente.
- [ ] Urgência é sinal de golpe: "sua conta será excluída em 24h" serve para
      fazer clicar sem pensar. Parar, respirar, conferir pelo canal oficial.
- [ ] Ninguém da redação passa código de verificação para ninguém — inclusive
      para quem se diz da própria redação em conta nova/parecida.

## Rotina de auditoria semanal

Toda semana (sugestão: segunda-feira, antes da pauta da semana) e **sempre
antes de publicar** blog, repositório ou mudança de links:

1. Rodar a auditoria local:
   `python -m src.agents.ciberseguranca`
   e ler `blog/relatorio-seguranca.md` até o fim.
2. Corrigir achados de severidade **crítica/alta** antes de qualquer
   publicação; registrar os demais com prazo.
3. Conferir sessões ativas e apps conectados do X e do Google (5 minutos).
4. Conferir se houve alerta de segurança não lido no Gmail do projeto.
5. Conferir `config/afiliados.json`: links são os mesmos da semana passada?
6. Confirmar backup recente de `blog/`, `config/` e `data/state.json`.
7. Anotar a auditoria no registro abaixo (data, quem rodou, resultado).

Mensalmente: revisar 2FA, e-mails/telefones de recuperação, colaboradores do
repositório e dependências do projeto.

## Se a conta for invadida (resposta a incidente)

Sinais: post que ninguém fez, DM enviada sozinha, e-mail/senha alterados,
alerta de login desconhecido, link de afiliado trocado, seguidores relatando
golpe vindo da conta.

1. **Conter (primeiros minutos):** trocar a senha da conta afetada a partir de
   dispositivo confiável; encerrar todas as sessões; revogar apps conectados.
   Se o Gmail do projeto for o afetado, ele é a prioridade nº 1 — é a chave de
   recuperação de todo o resto.
2. **Proteger o entorno:** trocar também as senhas que compartilhavam a mesma
   senha (não deveria haver nenhuma) e conferir a conta gerenciadora
   `@EncryptedOff` e o GitHub.
3. **Limpar:** apagar posts/DMs do invasor, desfazer curtidas/seguidas em massa,
   restaurar bio/foto/links originais (conferir `config/afiliados.json`).
4. **Comunicar:** post fixado avisando a Nação do ocorrido e que nenhum link
   publicado no período deve ser clicado; se houve golpe com link, avisar
   explicitamente. Transparência protege a audiência e a reputação.
5. **Reportar:** denunciar a invasão pelos canais oficiais do X/Google e
   guardar prints, horários e e-mails de alerta como evidência.
6. **Aprender:** registrar tudo no registro de incidentes, identificar a porta
   de entrada (phishing? senha reutilizada? sessão esquecida?) e fechar essa
   porta antes de voltar à rotina normal.
7. **Não pagar resgate** nem negociar com invasor; recuperação é pelos canais
   oficiais da plataforma.

## Registro de incidentes e auditorias

| Data | Tipo | Descrição | Ação tomada | Status |
|---|---|---|---|---|
| 2026-12-21 | Exposição de credencial | Senha da conta do X do projeto foi digitada em conversa de chat durante a criação da conta (valor não registrado aqui). | Orientada a troca imediata da senha e o uso do cofre seguro; senha não foi salva em memória nem neste documento. | Pendente: confirmar a troca |
| 2026-12-21 | Auditoria | Primeira auditoria local do agente de cibersegurança (`src/agents/ciberseguranca.py`). | Relatório em `blog/relatorio-seguranca.md`. | Concluída |
