# Relatório do supervisor — Mengão em Tempo Real

Auditoria do agente supervisor em **22/12/2026 23:06 -03** (`python -m src.agents.supervisor`). Regras e checklist manual em `blog/SUPERVISOR.md`.

## Veredito: ✅ **LIBERADO** — nenhuma violação grave; conferir o checklist manual em `blog/SUPERVISOR.md` e publicar.

| Severidade | Achados |
|---|---|
| 🔴 Crítica | 0 |
| 🟠 Alta | 0 |
| 🟡 Média | 3 |
| 🔵 Baixa | 0 |
| ⚪ Info | 3 |

## Violações e correções orientadas

- 🟡 Média **[POST-LINK-BLOG]** Noticia nasce no blog; post no X linka a materia — `blog/posts-x.md`: Post ainda com placeholder [LINK DO BLOG] no registro. **Correção:** Substituir pela URL publica da materia ao publicar e atualizar posts-x.md.
- 🟡 Média **[POST-LINK-BLOG]** Noticia nasce no blog; post no X linka a materia — `blog/posts-x.md`: Post ainda com placeholder [LINK DO BLOG] no registro. **Correção:** Substituir pela URL publica da materia ao publicar e atualizar posts-x.md.
- 🟡 Média **[POST-LINK-BLOG]** Noticia nasce no blog; post no X linka a materia — `blog/posts-x.md`: Post ainda com placeholder [LINK DO BLOG] no registro. **Correção:** Substituir pela URL publica da materia ao publicar e atualizar posts-x.md.
- ⚪ Info **[HORARIO-RAJADA]** Posts em horarios diferentes do dia, nunca em rajada — `blog/DESEMPENHO.md`: Posts em rajada em 21/12/2026: "Chegamos: apresentação da conta" (15h33) e "Ano campeão 2026: bicampeão brasileiro e tri carioca" (16h10), 37 min de intervalo (historico, anterior a regra). **Correção:** Espalhar os posts pelas janelas do dia (manha, almoco, noite); excecao so cobertura de jogo em tempo real.
- ⚪ Info **[HORARIO-RAJADA]** Posts em horarios diferentes do dia, nunca em rajada — `blog/DESEMPENHO.md`: Posts em rajada em 21/12/2026: "Ano campeão 2026: bicampeão brasileiro e tri carioca" (16h10) e "Personagens de 2026: Pedro, Lino, Rossi e Jardim" (16h11), 1 min de intervalo (historico, anterior a regra). **Correção:** Espalhar os posts pelas janelas do dia (manha, almoco, noite); excecao so cobertura de jogo em tempo real.
- ⚪ Info **[HORARIO-RAJADA]** Posts em horarios diferentes do dia, nunca em rajada — `blog/DESEMPENHO.md`: Posts em rajada em 21/12/2026: "Personagens de 2026: Pedro, Lino, Rossi e Jardim" (16h11) e "O que esperar de 2027: era Papa e Supercopa" (16h12), 1 min de intervalo (historico, anterior a regra). **Correção:** Espalhar os posts pelas janelas do dia (manha, almoco, noite); excecao so cobertura de jogo em tempo real.

## Checklist manual (a automação não vê)

- [ ] A foto mostra quem/o que a notícia cita (não genérica no lugar do jogador)?
- [ ] Tese forte na primeira linha do post, sem prometer mais que a fonte?
- [ ] Pauta é assunto do momento (preferência: mercado de transferência), com fonte confiável?
- [ ] Rumor/negociação rotulado semanticamente certo no título, na matéria e no post?
- [ ] Horário do post em janela própria, longe do post anterior?
- [ ] Vídeo: declaração de IA marcada no upload do YouTube?
