# Meu Kit de IA — Mentor de Carreira e Recrutador ATS/ATC

Projeto baseado no desafio da DIO (*Meu Kit de IA*), adaptado para atuar com **dois agentes especialistas**:
- **Mentor de Carreira:** mapeia o perfil profissional, orienta estudos e aponta lacunas com base no histórico real.
- **Recrutador ATS/ATC:** alinha o currículo às palavras-chave da vaga sem inventar dados e estrutura a entrega em **PDF** com boa leitura automática e visual.

> **Regra central:** a IA não deve deduzir nem pressupor informações. Quando houver dúvida ou dado faltante, o agente pergunta ao usuário.

## Como Usar o Repositório

1. **Prepare o acervo no Google Drive:** crie uma pasta no Google Drive com seu currículo exportado do LinkedIn e seus certificados, e envie o link (ou anexe/cole os conteúdos no chat quando necessário).
2. **Escolha o agente e o fluxo:** use os arquivos em `04-skills/` e `01-prompts/` para iniciar a entrevista de mapeamento com o Mentor de Carreira ou a análise de vaga com o Recrutador ATS/ATC.
3. **Acompanhe os checkpoints:** valide o plano e as palavras-chave antes de gerar o currículo final em PDF (incluindo a opção de adicionar foto).
4. **Revise com os checklists:** confira fidelidade aos fatos, clareza visual e aderência antes de usar.

## Estrutura das Pastas

| Pasta | Para que serve neste projeto |
| :--- | :--- |
| `01-prompts/` | Prompts base para entrevista de perfil, mentoria e análise de vagas |
| `02-templates/` | Modelos de delegação e plano de palavras-chave ATS/ATC |
| `03-checklists/` | Checklists contra invenção de dados e de revisão de currículo (ATS + visual) |
| `04-skills/` | Regras completas das skills **Mentor de Carreira** e **Recrutador ATS/ATC** |
| `05-delegacao-e-automacao/` | Instrução de onboarding da pasta no Drive e pontos de aprovação |

## Princípios de Operação

- **Sem suposições:** dúvidas e lacunas viram perguntas ao usuário, nunca preenchimento automático.
- **Fato vs. Sugestão:** o que consta nos documentos e respostas fica separado do que é recomendação.
- **ATS + leitura humana:** palavras-chave relevantes da vaga em estrutura limpa, com apresentação organizada para PDF e opção de foto.
- **Privacidade:** este repositório não contém dados pessoais, e-mails, telefones, links privados ou informações sigilosas.

## Minha Entrega

### Minha Tarefa Real
O meu objetivo foi criar agentes de IA capazes de auxiliar um candidato a adaptar currículos para vagas específicas, sem que fossem descartados por softwares de triagem automática (ATS), além de oferecer mentoria com dicas para entrevistas, plano de carreira e sugestões de conteúdos para estudar. Durante o processo, senti falta de uma 3ª skill voltada para a busca automatizada de vagas e decidi evoluir a ideia: adicionei uma nova instrução (ainda fora do repositório) para que os agentes também analisem as vagas compartilhadas pelo usuário, usando essas informações para complementar o currículo, gerar novas metas de estudo e levantar perguntas que eu não havia pensado antes.

### Meus Atalhos
As duas skills principais — **Mentor de Carreira** e **Recrutador Especialista ATS / ATC** — são as que eu mais utilizo no fluxo. Já os checklists, templates e prompts funcionam como base de referência para a IA consultar durante a execução. Por exemplo, na hora de gerar o currículo, eu referencio o checklist de currículo em PDF e solicito que o agente complemente a análise com pesquisas quando necessário.

### Minha Delegação
- **Objetivo:** Mapear o perfil profissional a partir dos documentos no Google Drive, criar e manter atualizado o arquivo de memória compartilhada (`info-candidato.md`), gerar um currículo em PDF otimizado para ATS/ATC e com bom acabamento visual, e conduzir uma mentoria focada em preparação para entrevista.
- **Contexto:** Uso integrado com o Google Drive, contendo a pasta do projeto (`Agente-empregador` com todas as skills, prompts, templates e checklists) e uma pasta separada com currículo exportado do LinkedIn, histórico acadêmico e certificados.
- **Recursos:** Repositório do kit no Google Drive, pasta de documentos profissionais, arquivo `info-candidato.md` e cenário de entrevista com consultoria/headhunter para múltiplas frentes (Desenvolvimento, Automação, IA, Testes e abertura para vagas Júnior ou Trainee).
- **Limites:** Regra de zero suposição e zero invenção (perguntar sempre que houver dúvida ou divergência nos dados); separar explicitamente **Fato** de **Sugestão**; respeitar a privacidade (sem foto, sem pretensão salarial e sem expor dados sensíveis no repositório); parar no checkpoint do plano antes de gerar o currículo final.
- **Critério de sucesso:** `info-candidato.md` criado e corrigido sem divergências, plano de palavras-chave validado antes da entrega, currículo final exportado em PDF linear compatível com ATS e apresentação visual sóbria, e direcionamento claro de posicionamento para a entrevista.

### O Plano da IA
Antes de gerar o currículo final, o agente (skill recrutador) seguiu o protocolo em etapas: primeiro leu todos os arquivos do kit e da pasta de documentos no Drive, apontou divergências encontradas (como datas de formação e certificações não oficiais) e conduziu uma entrevista objetiva de 6 perguntas para fechar as lacunas sem deduzir nada. Em seguida, apresentou o **Checkpoint 3 (Plano de Palavras-Chave e Estrutura)** para aprovação, já com o `info-candidato.md` atualizado e consolidado.

Os principais ajustes que fiz antes da execução final foram:
- Corrigir datas da formação acadêmica e remover certificações que não eram oficiais.
- Definir o foco de atuação (Desenvolvimento, IA e Automação, descartando redes/segurança/infra) e separar a stack principal da secundária.
- Restringir os dados exibidos no currículo (sem foto, sem pretensão salarial e mantendo apenas informações essenciais).
- Solicitar que o PDF não ficasse visualmente "cru" ou todo branco, mantendo a compatibilidade com leitura automática (coluna única e texto selecionável).

Já o Mentor de Carreira me guiou sobre qual deveria ser o meu foco na entrevista, partindo do histórico consolidado no info-candidato.md para mapear o que já era fato e o que ainda precisava de atenção. Ele apontou lacunas em aberto — como a falta de experiência formal em testes/QA, a definição do modelo de trabalho e o registro final no info-candidato.md — e propôs um fio condutor unificando desenvolvimento, automação, IA com base na minha vivência prática, além de orientar como me posicionar entre vagas júnior e programas de trainee com job rotation antes de avançar para a simulação da conversa.
<img width="658" height="225" alt="image" src="https://github.com/user-attachments/assets/d2d874bc-6728-4454-b228-4029e57311fa" />

### O Resultado
Consegui executar o agente diretamente no Gemini com integração ao Google Drive. Criei a pasta contendo o projeto `Agente-empregador` e solicitei a execução da skill **Recrutador ATS / ATC**. Conforme esperado, a IA leu o acervo, identificou as divergências, atualizou o `info-candidato.md`, validou o plano e gerou o currículo final em PDF (`layout` linear em coluna única, títulos padrão, palavras-chave alinhadas e visual sóbrio em azul-marinho e grafite).
<img width="694" height="388" alt="image" src="https://github.com/user-attachments/assets/2793d63d-e421-4a35-804b-7ff571ce5e43" />

Logo depois, ativei a skill **Mentor de Carreira** para testar um cenário real: um profissional com múltiplas áreas de interesse (IA, automação, desenvolvimento e testes) se preparando para uma entrevista com uma agência/consultoria que poderia indicá-lo para diversas vagas (tanto júnior quanto trainee com *job rotation*). O agente separou o que era fato do que era lacuna, apontou os pontos ainda em aberto (como modelo de trabalho preferido e atualização final do `info-candidato.md`) e propôs um eixo central para unificar o discurso na entrevista.

<img width="721" height="293" alt="image" src="https://github.com/user-attachments/assets/3588adf5-0da5-4a03-8160-dd61f1fbceb6" />

### Como Foi para Você
O fluxo mudou completamente a forma como eu uso IA para carreira. Em vez de pedir um currículo genérico e correr o risco de a IA inventar experiências ou ignorar filtros ATS, passei a ter um processo estruturado em que eu valido os fatos, respondo às lacunas reais e aprovo o plano antes do resultado final. A memória compartilhada no `info-candidato.md` evitou retrabalho entre o Recrutador e o Mentor de Carreira, tornando a preparação para vagas e entrevistas muito mais rápida, organizada e confiável.
