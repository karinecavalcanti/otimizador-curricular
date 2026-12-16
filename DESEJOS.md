# Desejos das partes interessadas (MoSCoW)

Projeto **Otimizador Curricular** · Grupo B · EEL873 2026/2

Para cada parte interessada levantamos 5 desejos em relação ao software e classificamos todos pelo método **MoSCoW**:
- **Must** (tem que ter): sem isso o produto não cumpre seu objetivo.
- **Should** (deveria ter): importante, mas o produto funciona sem.
- **Could** (poderia ter): desejável se houver tempo.
- **Won't** (não terá agora): fora do escopo desta versão.

## Aluno de ECI periodizado

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Ver em que semestre vai se formar | **Must** | É o objetivo central do produto. |
| 2 | Montar a grade do semestre sem choque de horário | **Must** | Sem isso a grade sugerida não serve para a inscrição. |
| 3 | Importar o boletim do SIGA em vez de marcar disciplina por disciplina | **Should** | Economiza muito tempo, mas dá para marcar à mão. |
| 4 | Receber sugestões de eletivas pelas áreas de interesse | **Could** | Melhora a experiência, não bloqueia o uso. |
| 5 | Fazer login com a conta do SIGA e se inscrever direto pelo sistema | **Won't** | Exigiria integração oficial com o SIGA, fora do escopo. |

## Aluno de ECI atrasado (não periodizado)

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Saber se ainda cabe no prazo de integralização | **Must** | Risco de desligamento: é a maior dor desse aluno. |
| 2 | Simular uma reprovação e ver o impacto na formatura | **Should** | Ajuda a decidir entre trancar e continuar. |
| 3 | Ver quais disciplinas são gargalo (destravam muitas outras) | **Should** | Orienta a prioridade, mas a previsão já leva isso em conta. |
| 4 | Aproveitar disciplinas de outro currículo por equivalência | **Should** | Necessário para quem mudou de currículo ou curso. |
| 5 | Receber alerta por e-mail antes do prazo de inscrição | **Won't** | Exige servidor e cadastro de e-mail; o sistema roda só no navegador. |

## Aluno de ECI que faz estágio

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Limitar a grade aos créditos que o estágio permite (ex.: 22) | **Must** | Sem o limite, as sugestões ficam inviáveis para ele. |
| 2 | Priorizar obrigatórias quando há menos créditos disponíveis | **Must** | Evita atrasar a formatura por excesso de eletivas. |
| 3 | Aplicar o limite só até o semestre em que o estágio termina | **Should** | Deixa a previsão realista depois do estágio. |
| 4 | Bloquear no quadro semanal os horários do estágio | **Could** | Útil, mas o aluno ainda consegue conferir à mão. |
| 5 | Ter um aplicativo nativo de celular | **Won't** | A página web já funciona no celular. |

## Coordenação do curso de ECI

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Que as regras sigam o regulamento (pré-requisitos, prazo, limites de créditos) | **Must** | Um planejamento fora das regras prejudica o aluno. |
| 2 | Que os dados dos alunos fiquem só no computador deles | **Must** | Privacidade e LGPD; não há servidor guardando históricos. |
| 3 | Atualizar a grade e os horários a cada semestre por planilha, sem programar | **Should** | Mantém o sistema vivo sem depender da equipe original. |
| 4 | Usar o sistema para outros cursos importando outra grade | **Could** | Amplia o alcance, mas o foco é ECI. |
| 5 | Ver estatísticas de demanda por disciplina de todos os alunos | **Won't** | Exigiria coletar dados dos alunos; conflita com a privacidade. |

## Orientador acadêmico

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Que o aluno chegue com uma grade viável (sem choque e com pré-requisitos) | **Must** | Reduz retrabalho na orientação. |
| 2 | Avisos claros do motivo de cada bloqueio (pré-requisito, oferta, período) | **Should** | Facilita explicar ao aluno. |
| 3 | Bloquear disciplinas sem pré-requisito em vez de só avisar | **Should** | Diminui pedidos de quebra de pré-requisito. |
| 4 | Receber o plano do aluno em planilha (Aluno.xlsx) | **Could** | Ajuda a conversa, mas pode ser feita pela tela. |
| 5 | Painel com todos os orientandos | **Won't** | Exigiria contas e servidor. |

## Professor da disciplina (cliente e avaliador)

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Repositório e página no GitHub com a proposta e o valor entregue | **Must** | É entrega obrigatória da disciplina. |
| 2 | Partes interessadas, histórias e casos de uso coerentes entre si | **Must** | É o que a disciplina avalia. |
| 3 | Plano de projeto com EAP, cronograma e valor agregado | **Must** | Entrega de Gestão de Projeto. |
| 4 | Produto funcionando para demonstração | **Should** | Mostra que a análise virou software. |
| 5 | Teste com usuários reais (colegas de ECI) | **Could** | Valida o produto, mas não é exigido em todas as entregas. |

## Equipe de desenvolvimento (Grupo B)

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Funcionar sem servidor, como uma página estática | **Must** | Custo zero e publicação simples no GitHub Pages. |
| 2 | Reaproveitar a base Disciplinas_v2.xlsx | **Must** | A base já foi levantada na atividade D do plano. |
| 3 | Isolar a leitura do boletim para ajustar fácil se o SIGA mudar o PDF | **Should** | Reduz o risco de quebra a cada semestre. |
| 4 | Rodar o modelo MILP (PuLP) junto com a página | **Could** | A heurística atende; o MILP refina o resultado. |
| 5 | Virar sistema oficial da UFRJ | **Won't** | Depende de decisões institucionais fora do projeto. |

## Departamentos que ofertam disciplinas

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Não precisar alimentar o sistema manualmente | **Must** | Os horários vêm da grade pública do SIGA. |
| 2 | Horários das turmas corretos e atualizados | **Should** | Sugestões com horário errado geram inscrições erradas. |
| 3 | Que o aluno prefira a turma própria da ECI quando ela existe | **Should** | Equilibra a ocupação das turmas. |
| 4 | Menos inscrições muito adiantadas em relação ao período recomendado | **Could** | Aviso de maturidade já ajuda. |
| 5 | Receber a demanda prevista por disciplina | **Won't** | Exigiria juntar dados de todos os alunos. |

## SIGA / Superintendência de TIC da UFRJ

| # | Desejo | MoSCoW | Por quê |
|---|---|---|---|
| 1 | Nenhum acesso automático (robô) ao SIGA | **Must** | Evita carga e problemas de segurança. |
| 2 | Nenhuma senha do SIGA digitada ou guardada no sistema | **Must** | Segurança das contas dos alunos. |
| 3 | Usar só documentos que o aluno já baixa (boletim, BOA) | **Should** | Mantém o SIGA como fonte oficial. |
| 4 | Citar o SIGA como fonte dos horários | **Could** | Transparência sobre a origem dos dados. |
| 5 | Integração por API oficial | **Won't** | Não existe API pública disponível. |

## Resumo por prioridade

### Must (16)

- Ver em que semestre vai se formar *(Aluno de ECI periodizado)*
- Montar a grade do semestre sem choque de horário *(Aluno de ECI periodizado)*
- Saber se ainda cabe no prazo de integralização *(Aluno de ECI atrasado (não periodizado))*
- Limitar a grade aos créditos que o estágio permite (ex.: 22) *(Aluno de ECI que faz estágio)*
- Priorizar obrigatórias quando há menos créditos disponíveis *(Aluno de ECI que faz estágio)*
- Que as regras sigam o regulamento (pré-requisitos, prazo, limites de créditos) *(Coordenação do curso de ECI)*
- Que os dados dos alunos fiquem só no computador deles *(Coordenação do curso de ECI)*
- Que o aluno chegue com uma grade viável (sem choque e com pré-requisitos) *(Orientador acadêmico)*
- Repositório e página no GitHub com a proposta e o valor entregue *(Professor da disciplina (cliente e avaliador))*
- Partes interessadas, histórias e casos de uso coerentes entre si *(Professor da disciplina (cliente e avaliador))*
- Plano de projeto com EAP, cronograma e valor agregado *(Professor da disciplina (cliente e avaliador))*
- Funcionar sem servidor, como uma página estática *(Equipe de desenvolvimento (Grupo B))*
- Reaproveitar a base Disciplinas_v2.xlsx *(Equipe de desenvolvimento (Grupo B))*
- Não precisar alimentar o sistema manualmente *(Departamentos que ofertam disciplinas)*
- Nenhum acesso automático (robô) ao SIGA *(SIGA / Superintendência de TIC da UFRJ)*
- Nenhuma senha do SIGA digitada ou guardada no sistema *(SIGA / Superintendência de TIC da UFRJ)*

### Should (13)

- Importar o boletim do SIGA em vez de marcar disciplina por disciplina *(Aluno de ECI periodizado)*
- Simular uma reprovação e ver o impacto na formatura *(Aluno de ECI atrasado (não periodizado))*
- Ver quais disciplinas são gargalo (destravam muitas outras) *(Aluno de ECI atrasado (não periodizado))*
- Aproveitar disciplinas de outro currículo por equivalência *(Aluno de ECI atrasado (não periodizado))*
- Aplicar o limite só até o semestre em que o estágio termina *(Aluno de ECI que faz estágio)*
- Atualizar a grade e os horários a cada semestre por planilha, sem programar *(Coordenação do curso de ECI)*
- Avisos claros do motivo de cada bloqueio (pré-requisito, oferta, período) *(Orientador acadêmico)*
- Bloquear disciplinas sem pré-requisito em vez de só avisar *(Orientador acadêmico)*
- Produto funcionando para demonstração *(Professor da disciplina (cliente e avaliador))*
- Isolar a leitura do boletim para ajustar fácil se o SIGA mudar o PDF *(Equipe de desenvolvimento (Grupo B))*
- Horários das turmas corretos e atualizados *(Departamentos que ofertam disciplinas)*
- Que o aluno prefira a turma própria da ECI quando ela existe *(Departamentos que ofertam disciplinas)*
- Usar só documentos que o aluno já baixa (boletim, BOA) *(SIGA / Superintendência de TIC da UFRJ)*

### Could (8)

- Receber sugestões de eletivas pelas áreas de interesse *(Aluno de ECI periodizado)*
- Bloquear no quadro semanal os horários do estágio *(Aluno de ECI que faz estágio)*
- Usar o sistema para outros cursos importando outra grade *(Coordenação do curso de ECI)*
- Receber o plano do aluno em planilha (Aluno.xlsx) *(Orientador acadêmico)*
- Teste com usuários reais (colegas de ECI) *(Professor da disciplina (cliente e avaliador))*
- Rodar o modelo MILP (PuLP) junto com a página *(Equipe de desenvolvimento (Grupo B))*
- Menos inscrições muito adiantadas em relação ao período recomendado *(Departamentos que ofertam disciplinas)*
- Citar o SIGA como fonte dos horários *(SIGA / Superintendência de TIC da UFRJ)*

### Won't (8)

- Fazer login com a conta do SIGA e se inscrever direto pelo sistema *(Aluno de ECI periodizado)*
- Receber alerta por e-mail antes do prazo de inscrição *(Aluno de ECI atrasado (não periodizado))*
- Ter um aplicativo nativo de celular *(Aluno de ECI que faz estágio)*
- Ver estatísticas de demanda por disciplina de todos os alunos *(Coordenação do curso de ECI)*
- Painel com todos os orientandos *(Orientador acadêmico)*
- Virar sistema oficial da UFRJ *(Equipe de desenvolvimento (Grupo B))*
- Receber a demanda prevista por disciplina *(Departamentos que ofertam disciplinas)*
- Integração por API oficial *(SIGA / Superintendência de TIC da UFRJ)*
