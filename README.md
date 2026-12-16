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

*(Preencha esta seção com o resumo da sua execução, seus prompts/delegações adaptados e até 1 ou 2 prints sem dados pessoais.)*

### Minha Tarefa Real
*Descreva a tarefa escolhida e por que ela vale a pena.*

### Meus Atalhos
*Descreva o que ficou fixo e o que muda a cada uso, e cole seus dois atalhos adaptados.*

### Minha Delegação
*Cole aqui a delegação com objetivo, contexto, recursos, limites e critério de sucesso.*

### O Plano da IA
*Adicione aqui o print do plano (sem dados pessoais) e o que foi ajustado antes da execução.*

### O Resultado
*Adicione aqui o print do resultado (sem dados pessoais) e como você conferiu antes de usar.*

### Como Foi para Você
*Resuma em poucas linhas o que mudou no seu fluxo.*
