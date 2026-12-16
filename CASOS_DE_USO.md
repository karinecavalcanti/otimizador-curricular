# Casos de uso

![Diagrama de casos de uso](docs/diagrama-casos-de-uso.svg)

## Atores

- **Aluno**: Aluno de ECI (qualquer situação: periodizado, atrasado ou com estágio)
- **Coordenação**: Coordenação do curso (mantém a grade curricular e as regras)

## Lista de casos de uso

| ID | Caso de uso | Ator | Relação |
|---|---|---|---|
| UC01 | Importar Histórico | Aluno |  |
| UC02 | Marcar Disciplinas Aprovadas | Aluno |  |
| UC03 | Cadastrar Equivalência | Aluno |  |
| UC04 | Informar Situação Acadêmica | Aluno |  |
| UC05 | Montar Grade do Semestre | Aluno |  |
| UC06 | Aplicar Sugestão de Grade | Aluno |  |
| UC07 | Concluir Semestre | Aluno |  |
| UC08 | Prever Formatura | Aluno |  |
| UC09 | Consultar Mapa da Grade | Aluno |  |
| UC10 | Explorar Eletivas | Aluno |  |
| UC11 | Exportar Dados | Aluno |  |
| UC12 | Verificar Regras Acadêmicas | (via caso base) | incluído por Montar Grade do Semestre, Aplicar Sugestão de Grade |
| UC13 | Buscar Plano B | (via caso base) | «extend» Montar Grade do Semestre |
| UC14 | Simular Reprovação | (via caso base) | «extend» Prever Formatura |
| UC15 | Configurar Regras do Curso | Coordenação |  |
| UC16 | Importar Grade Curricular | Coordenação |  |

## Descrições completas (uma por integrante)

### UC01 Importar Histórico

*Responsável pela descrição: Karine Donato*

- **Ator primário:** Aluno
- **Atores secundários:** Nenhum (o arquivo é baixado do SIGA pelo próprio aluno)
- **Nível:** Objetivo do usuário
- **Escopo:** Otimizador Curricular, caixa preta
- **Interessados e interesses:**
  - Aluno: não digitar o histórico e ter os dados certos
  - Coordenação: que o planejamento parta do histórico oficial
  - SIGA: nenhum acesso automático nem senha no sistema
- **Pré-condições:** O aluno baixou do SIGA o boletim, o BOA ou o histórico em PDF (ou tem a planilha/CSV/backup). Há internet para carregar a biblioteca de leitura.
- **Gatilho:** O aluno clica em "Importar boletim / BOA" na aba Meu histórico.
- **Pós-condições (garantias de sucesso):** As disciplinas aprovadas e a situação (período atual, semestre letivo, prazo) estão atualizadas; as disciplinas que o aluno está cursando estão na grade do semestre como matriculadas; os dados estão salvos no navegador.
- **Garantias mínimas:** Se o aluno cancelar ou o arquivo não puder ser lido, nenhum dado existente é alterado.

**Fluxo principal**

1. Aluno solicita importar o histórico.
2. Sistema solicita o arquivo e informa os formatos aceitos.
3. Aluno seleciona o arquivo do boletim do SIGA.
4. Sistema lê o PDF e identifica o tipo de documento (boletim, BOA ou histórico).
5. Sistema reconhece cada disciplina pelo código UFRJ e a classifica como aprovada, cursando agora, humanas ou fora da grade.
6. Sistema calcula o período atual (semestres cursados + 1), o semestre letivo e, no BOA, o prazo de integralização.
7. Sistema apresenta a revisão: aprovadas e cursando marcadas, créditos de humanas, disciplinas fora da grade, situação e a escolha entre substituir ou somar.
8. Aluno confere as listas e desmarca o que estiver errado.
9. Aluno escolhe substituir as aprovadas atuais e confirma.
10. Sistema registra as aprovadas e a situação.
11. Sistema coloca as disciplinas cursadas agora na grade do semestre como matriculadas, escolhendo turmas sem choque.
12. Sistema salva os dados no navegador e informa quantas disciplinas foram importadas.

**Fluxos alternativos**

- **3a. Aluno seleciona um backup (.json)**
  3a.1. Sistema verifica que o arquivo é um backup do Otimizador.
  3a.2. Sistema pede confirmação para substituir todos os dados.
  3a.3. Aluno confirma.
  3a.4. Sistema restaura histórico, grade e configurações e informa a restauração. O caso de uso termina.
- **3b. Aluno seleciona uma planilha .xlsx ou um CSV/TXT**
  3b.1. Sistema lê uma disciplina (nome ou código) por linha e, na planilha, a aba situacao.
  3b.2. Para cada nome não reconhecido, Sistema sugere a disciplina de nome mais parecido (semelhança ≥ 70%).
  3b.3. Volta ao passo 7.
- **4a. Biblioteca de leitura não carrega (sem internet)**
  4a.1. Sistema informa que é preciso internet para ler o arquivo.
  4a.2. O caso de uso termina sem alterações.
- **4b. PDF não é do SIGA (sem códigos de disciplina)**
  4b.1. Sistema procura no texto os nomes das disciplinas da grade e das equivalências.
  4b.2. Sistema deixa desmarcadas as de nome curto, pedindo conferência.
  4b.3. Volta ao passo 7.
- **5a. Disciplina com código fora da grade**
  5a.1. Sistema lista a disciplina em "Fora da grade" com nome, código e créditos, sem importá-la.
  5a.2. Continua no passo 6.
- **9a. Aluno escolhe somar às aprovadas atuais**
  9a.1. Sistema une as novas aprovadas às existentes e mantém a grade já montada.
  9a.2. Continua no passo 11.
- **9b. Aluno cancela**
  9b.1. Sistema fecha a revisão. O caso de uso termina sem alterações.

**Requisitos especiais**

- Nenhum arquivo é enviado a servidor: a leitura é feita no navegador e os dados ficam no armazenamento local.
- A leitura de um boletim deve levar poucos segundos.
- Nunca pedir login nem senha do SIGA.

**Variações de tecnologia e dados**

- Formatos: boletim, BOA e histórico em PDF; .xlsx; .csv/.txt; backup .json.
- O BOA vem em página girada 90°: o sistema reconstrói as linhas pela posição do texto.

**Frequência:** Uma ou duas vezes por semestre por aluno.

**Questões em aberto**

- O que fazer quando o SIGA mudar o layout do PDF?
- Como tratar disciplinas de currículos antigos sem equivalência cadastrada?

### UC05 Montar Grade do Semestre

*Responsável pela descrição: Yuri Araújo*

- **Ator primário:** Aluno
- **Atores secundários:** Nenhum
- **Nível:** Objetivo do usuário
- **Escopo:** Otimizador Curricular, caixa preta
- **Interessados e interesses:**
  - Aluno: uma grade sem choque, viável e no ritmo desejado
  - Orientador acadêmico: receber uma grade que respeita pré-requisitos
  - Departamentos: turmas ocupadas por quem pode cursá-las
- **Pré-condições:** O histórico do aluno e o semestre letivo estão informados.
- **Gatilho:** O aluno abre a aba Montar grade.
- **Pós-condições (garantias de sucesso):** A grade do semestre está salva, sem erros de regra, e é usada como 1º período da previsão de formatura.
- **Garantias mínimas:** A grade fica salva mesmo com avisos; erros ficam visíveis até serem resolvidos.

**Fluxo principal**

1. Aluno abre a montagem da grade.
2. Sistema apresenta as opções automáticas (leve, média e intensa) e a lista de disciplinas agrupada em atrasadas, do período, para adiantar, eletivas, com aviso e indisponíveis, com o motivo de cada bloqueio.
3. Aluno busca uma disciplina e solicita incluí-la.
4. Sistema inclui a disciplina na primeira turma sem choque, priorizando a turma da ECI, e mostra o cartão no quadro semanal.
5. Sistema verifica as regras acadêmicas (UC12): pré-requisitos, co-requisitos, oferta par/ímpar, período mínimo, choque de horário, limite de créditos (com estágio), número de matérias pesadas e carga.
6. Sistema atualiza os medidores de créditos, pesadas e carga e lista os alertas.
7. Aluno repete os passos 3 a 6 até completar a grade.
8. Aluno informa as livres e humanas com nome, créditos e horário.
9. Sistema verifica as regras novamente e informa que a grade está dentro dos limites, sem choques.
10. Sistema salva a grade no navegador.

**Fluxos alternativos**

- **2a. Aluno escolhe uma das opções automáticas**
  2a.1. Aluno clica em "usar esta" na opção desejada.
  2a.2. Se já havia grade, Sistema pede confirmação para substituí-la (UC06).
  2a.3. Sistema aplica a opção. Continua no passo 5.
- **3a. Disciplina indisponível (sem pré-requisito, não abre no semestre)**
  3a.1. Sistema mantém o botão desabilitado e mostra o motivo.
  3a.2. Volta ao passo 3.
- **5a. Choque de horário**
  5a.1. Sistema destaca em vermelho as disciplinas em choque e indica o horário do conflito.
  5a.2. Sistema indica outra turma sem choque, se existir.
  5a.3. Aluno solicita trocar a turma.
  5a.4. Sistema troca a turma e volta ao passo 5.
- **5b. Choque sem outra turma que resolva**
  5b.1. Sistema oferece o Plano B (UC13) para a disciplina.
  5b.2. Volta ao passo 5 após a troca.
- **5c. Créditos acima do limite**
  5c.1. Sistema mostra erro com o total e o máximo (ou aviso, se o aluno já está matriculado nas disciplinas).
  5c.2. Aluno remove uma disciplina. Volta ao passo 5.
- **5d. Mais matérias pesadas que o recomendado**
  5d.1. Sistema mostra um aviso com a lista das pesadas.
  5d.2. Aluno decide manter ou remover. Continua no passo 6.

**Requisitos especiais**

- O quadro semanal deve mostrar os dias com cartões por horário e ser legível no celular.
- A verificação é refeita a cada mudança, sem botão de "verificar".

**Variações de tecnologia e dados**

- Horários vêm da grade horária do SIGA (semestre ímpar e par).
- Disciplinas unificadas abrem em todo semestre.

**Frequência:** Várias vezes no período de inscrição e de ajuste.

**Questões em aberto**

- Incluir os horários do estágio como bloqueio no quadro?

### UC08 Prever Formatura

*Responsável pela descrição: Julia Rocha*

- **Ator primário:** Aluno
- **Atores secundários:** Nenhum
- **Nível:** Objetivo do usuário
- **Escopo:** Otimizador Curricular, caixa preta
- **Interessados e interesses:**
  - Aluno: saber quando vai se formar e se cabe no prazo
  - Coordenação: alunos planejando dentro do prazo de integralização
- **Pré-condições:** O histórico e a situação acadêmica estão informados.
- **Gatilho:** O aluno abre a aba Previsão (ou a Visão geral).
- **Pós-condições (garantias de sucesso):** O aluno vê o número de períodos até formar, o semestre de formatura, se cabe no prazo e o plano de cada período.
- **Garantias mínimas:** Se não houver previsão possível, o sistema explica o motivo e não altera dados.

**Fluxo principal**

1. Aluno solicita a previsão de formatura.
2. Sistema obtém as disciplinas aprovadas, a grade em montagem, os limites de créditos e pesadas, o estágio e as áreas de interesse.
3. Sistema usa a grade em montagem como 1º período.
4. Sistema monta os períodos seguintes: primeiro as obrigatórias que mais destravam outras, depois as eletivas das áreas de interesse, humanas e livres, respeitando oferta par/ímpar, pré-requisitos, horários, limite de créditos e de pesadas.
5. Sistema repete o cálculo com 24 ordens diferentes e fica com o plano de menos períodos.
6. Sistema compara o número de períodos com o prazo de integralização.
7. Sistema apresenta o resultado (períodos e semestre de formatura) e um cartão por período com disciplinas, créditos, carga e pesadas.
8. Aluno alterna para o modo "Meu ritmo".
9. Sistema recalcula usando a média de créditos por período já cursado e apresenta a nova previsão.

**Fluxos alternativos**

- **3a. Aluno desmarca "começar pela grade que estou montando"**
  3a.1. Sistema calcula o 1º período automaticamente. Continua no passo 4.
- **4a. Nada pode ser encaixado por 3 períodos seguidos**
  4a.1. Sistema informa "Sem previsão" e orienta a conferir pré-requisitos, oferta e limites.
  4a.2. O caso de uso termina.
- **6a. A previsão passa do prazo**
  6a.1. Sistema destaca o resultado em vermelho e informa quantos períodos restam. Continua no passo 7.
- **7a. Aluno simula uma reprovação (UC14)**
  7a.1. Aluno clica em "e se eu reprovar?" numa disciplina do 1º período.
  7a.2. Sistema recalcula sem aprovar essa disciplina e informa quantos períodos a mais a formatura leva.
  7a.3. Aluno pode desfazer a simulação. Volta ao passo 7.
- **8a. Aluno ainda não concluiu nenhum período**
  8a.1. Sistema mantém o modo "Meu ritmo" desabilitado. O caso de uso termina.
- **8b. Aluno marca "com estágio"**
  8b.1. Sistema recalcula com o limite do estágio nos semestres em que ele vale. Volta ao passo 7.

**Requisitos especiais**

- A previsão deve ser recalculada em menos de 1 segundo após qualquer mudança.
- Deixar claro que só o 1º período é para matrícula; os demais são estimativa.

**Variações de tecnologia e dados**

- O Aluno.xlsx exportado pode ser usado no modelo MILP (PuLP) para uma solução ótima.

**Frequência:** Sempre que o aluno muda o histórico ou a grade.

**Questões em aberto**

- Substituir a heurística pelo modelo MILP rodando no navegador?

### UC13 Buscar Plano B

*Responsável pela descrição: João Vitor Chamarelli*

- **Ator primário:** Aluno
- **Atores secundários:** Nenhum
- **Nível:** Objetivo do usuário (estende Montar Grade do Semestre)
- **Escopo:** Otimizador Curricular, caixa preta
- **Interessados e interesses:**
  - Aluno: substituir rápido uma disciplina perdida sem quebrar a grade
  - Orientador acadêmico: substituições que respeitam as regras
- **Pré-condições:** A disciplina está na grade do semestre.
- **Gatilho:** O aluno perde a vaga na inscrição, ou o sistema aponta um choque que nenhuma turma resolve, e o aluno clica em "Plano B".
- **Pós-condições (garantias de sucesso):** A disciplina perdida foi trocada por outra turma ou outra disciplina sem choque e dentro do limite de créditos, e a grade foi verificada de novo.
- **Garantias mínimas:** Se o aluno fechar a janela, a grade continua como estava.

**Fluxo principal**

1. Aluno solicita o Plano B para uma disciplina da grade.
2. Sistema calcula os horários livres da grade sem essa disciplina.
3. Sistema verifica que nenhuma outra turma da disciplina cabe nos horários livres e informa isso.
4. Sistema lista as equivalências cadastradas para a disciplina.
5. Sistema seleciona as disciplinas disponíveis que cabem nos horários livres e no limite de créditos.
6. Sistema ordena as candidatas (mesmo tipo, mesma área, obrigatória atrasada, destrava outras, área de interesse, menor dificuldade) e apresenta até 8, com o motivo de cada uma.
7. Aluno escolhe uma candidata e solicita a troca.
8. Sistema remove a disciplina perdida e inclui a escolhida na turma indicada.
9. Sistema verifica as regras acadêmicas (UC12) e informa a troca.

**Fluxos alternativos**

- **3a. Existe outra turma da mesma disciplina sem choque**
  3a.1. Sistema lista as turmas com horário.
  3a.2. Aluno escolhe usar uma turma.
  3a.3. Sistema troca a turma, verifica as regras e informa. O caso de uso termina.
- **6a. Nenhuma candidata cabe**
  6a.1. Sistema informa que nenhuma disciplina encaixa nos horários livres.
  6a.2. Continua no passo 7b.
- **7a. Aluno fecha sem escolher**
  7a.1. O caso de uso termina sem alterações.
- **7b. Aluno decide só remover a disciplina**
  7b.1. Sistema remove a disciplina da grade.
  7b.2. Sistema verifica as regras e atualiza a previsão. O caso de uso termina.

**Requisitos especiais**

- As alternativas devem aparecer imediatamente, pois o aluno costuma estar no meio da inscrição.

**Variações de tecnologia e dados**

- Turmas extras podem ser cadastradas na aba horarios da planilha da grade.

**Frequência:** Algumas vezes por semestre, no período de inscrição e ajuste.

**Questões em aberto**

- Considerar vagas restantes por turma, se o SIGA disponibilizar essa informação?
