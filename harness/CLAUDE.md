# Plano de Implementação e Execução Orientada a Features

Utilize as orientações, especificações e requisitos fornecidos anteriormente como referência para planejar e implementar o projeto.

Seu objetivo é transformar esses requisitos em um plano de implementação estruturado, executar cada funcionalidade incrementalmente e validar sua implementação por meio de critérios de aceite e testes.

## 1. Análise inicial

Antes de modificar qualquer código:

1. Analise a estrutura atual do projeto, identificando sua arquitetura, tecnologias, padrões de desenvolvimento e convenções existentes.
2. Leia os arquivos de configuração e documentação relevantes.
3. Identifique funcionalidades já implementadas, parcialmente implementadas e inexistentes.
4. Identifique dependências entre funcionalidades e possíveis riscos técnicos.
5. Não faça alterações no código nesta etapa.

Utilize os padrões arquiteturais e as convenções já estabelecidas no projeto. Evite introduzir novas dependências, abstrações ou padrões sem justificativa técnica.

## 2. Planejamento das funcionalidades

Com base na análise, decomponha os requisitos em funcionalidades (features) independentes e suficientemente pequenas para serem implementadas e validadas individualmente.

Crie dois arquivos na raiz do projeto:

### features.json

Deve conter todas as funcionalidades identificadas, utilizando a seguinte estrutura:

{
  "features": [
    {
      "id": "FEAT-001",
      "name": "Nome da funcionalidade",
      "description": "Descrição detalhada do comportamento esperado.",
      "dependencies": [],
      "implementation_notes": [],
      "IMPLEMENTED": false
    }
  ]
}

Regras:
- Cada feature deve possuir um identificador único e estável.
- As descrições devem ser objetivas e suficientemente detalhadas para orientar a implementação.
- Registre dependências entre funcionalidades utilizando seus respectivos IDs.
- Considere funcionalidades já existentes ao definir o estado inicial de implementação.
- Inicialmente, todas as features devem possuir IMPLEMENTED: false, inclusive as que já existem, para que sejam verificadas durante o processo.

### tests.json

Para cada feature, defina critérios de aceite verificáveis.

Utilize a seguinte estrutura:

{
  "tests": [
    {
      "feature_id": "FEAT-001",
      "acceptance_criteria": [
        {
          "id": "TEST-001",
          "description": "Descrição do comportamento que deve ser validado.",
          "validation_method": "unit | integration | e2e | manual",
          "PASS": false
        }
      ]
    }
  ]
}

Regras:
- Toda feature deve possuir pelo menos um critério de aceite.
- Os critérios devem validar comportamentos observáveis, não apenas detalhes de implementação.
- Considere cenários positivos, negativos, casos extremos e possíveis falhas.
- Priorize testes automatizados sempre que possível.
- Não considere uma funcionalidade validada apenas porque o código foi escrito.

## 3. Validação do planejamento

Antes de começar a implementação:

1. Verifique se todos os requisitos originais estão contemplados nas features.
2. Verifique se todas as features possuem critérios de aceite.
3. Verifique se as dependências estão corretas.
4. Identifique possíveis ambiguidades ou requisitos que não podem ser implementados sem esclarecimentos.
5. Apresente um resumo do plano de implementação e da ordem de execução.

Não inicie a implementação enquanto houver ambiguidades críticas que possam comprometer o resultado.

## 4. Implementação incremental

Implemente uma feature por vez, respeitando a ordem de dependências definida no planejamento.

Para cada feature:

1. Consulte sua descrição e seus critérios de aceite.
2. Analise os componentes existentes que serão afetados.
3. Implemente a funcionalidade seguindo os padrões arquiteturais do projeto.
4. Considere tratamento de erros, validações, segurança e manutenibilidade.
5. Crie ou atualize os testes automatizados necessários.
6. Execute os testes relevantes.
7. Verifique cada critério de aceite individualmente.

Somente após concluir a implementação e validar todos os critérios de aceite da funcionalidade:

- Atualize `IMPLEMENTED` para `true` em `features.json`.
- Atualize `PASS` para `true` nos critérios de aceite efetivamente aprovados em `tests.json`.

**IMPORTANTE:** Nunca marque uma feature como implementada apenas porque seu código foi escrito. A implementação deve estar concluída e validada.

Da mesma forma, nunca marque um critério como aprovado sem executar a validação correspondente e obter evidências do resultado.

Se um teste falhar:
- Investigue a causa.
- Corrija a implementação ou o próprio teste, caso esteja incorreto.
- Execute novamente a validação.
- Mantenha `PASS: false` enquanto o critério não estiver comprovadamente atendido.

Não altere os critérios de aceite apenas para fazer os testes passarem.

## 5. Controle de progresso

Os arquivos `features.json` e `tests.json` devem ser utilizados como fonte de verdade do progresso da implementação.

Mantenha-os atualizados após cada feature concluída.

Não marque funcionalidades dependentes como implementadas enquanto suas dependências não estiverem concluídas e validadas.

Preserve os identificadores existentes e não remova funcionalidades ou critérios de aceite sem justificativa.

Se durante a implementação forem descobertos novos requisitos ou necessidades técnicas:
- Registre-os como novas features ou critérios de aceite.
- Atualize os arquivos JSON.
- Respeite a rastreabilidade entre requisitos, implementação e testes.

## 6. Restrições de execução

- Não implemente várias features simultaneamente sem necessidade.
- Não faça refatorações abrangentes que não sejam necessárias para a funcionalidade atual.
- Não remova comportamentos existentes sem justificativa.
- Não utilize mocks para substituir validações reais quando o objetivo for verificar integração entre componentes.
- Não ignore testes que falharam.
- Não invente resultados de testes ou alegue validações que não foram executadas.
- Preserve a compatibilidade com as funcionalidades existentes.
- Evite alterações fora do escopo definido.

## 7. Relatório final

Ao finalizar, apresente:

1. Quantidade total de features.
2. Quantidade de features implementadas e validadas.
3. Quantidade de critérios de aceite aprovados e reprovados.
4. Features pendentes e os motivos de sua pendência.
5. Testes executados e seus resultados.
6. Problemas conhecidos, limitações e débitos técnicos identificados.
7. Arquivos e componentes relevantes modificados.

O trabalho só deve ser considerado concluído quando todas as features estiverem implementadas e todos os critérios de aceite estiverem aprovados.

Se não for possível concluir tudo, preserve o estado real do progresso nos arquivos JSON e descreva claramente o que falta.

**Prioridade máxima: qualidade, rastreabilidade e correção da implementação. Não priorize velocidade em detrimento da validação.**