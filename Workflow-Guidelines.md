# Table of contents
- [Ciclo de Desenvolvimento](#ciclo-de-desenvolvimento)
  * [Develop and main branches](#develop-and-main-branches)
  * [Feature branches](#feature-branches)
  * [Release branches](#release-branches)
  * [Hotfix branches](#hotfix-branches)
  * [Key points](#key-points)



# Ciclo de Desenvolvimento

## Develop and main branches

Em vez de uma única _branch_ `main`, nosso _workflow_ usa duas _branches_ para registrar o histórico do projeto. 
A _branch_ `main` armazena o histórico de lançamento oficial e a _branch_ `develop` serve como uma _branch_ de integração para _features_. 
Também é conveniente marcar todos os _commits_ no branch `main` com um número de versão.

## Feature branches

Cada novo _feature_ deve residir em seu próprio _branch_, que pode ser enviado ao repositório central para backup / colaboração. Mas, em vez de se ramificar do `main`, os _branches_ de `feature` usam `develop` como seu _parent branch_. Quando uma `feature` é concluído, ela é mesclada (aka _merged_) de volta ao `develop`. _Features_ nunca devem interagir diretamente com o `main`.

<img src = "https://wac-cdn.atlassian.com/dam/jcr:34c86360-8dea-4be4-92f7-6597d4d5bfae/02%20Feature%20branches.svg?cdnVersion=81" height = 400>

## Release branches

Depois que o `develop` adquiriu _features_ suficientes para um lançamento (ou uma data de lançamento predeterminada está se aproximando), faz-se _fork_ 
de um _branch_ `release` a partir do `develop`. A criação deste _branch_ inicia o próximo ciclo de lançamento, portanto, nenhuma nova _features_ pode ser adicionada após este ponto - apenas correções de bugs, geração de documentação e outras tarefas orientadas ao lançamento devem ser incluídos neste _branch_. Assim que estiver pronto para _ship_, o _branch_ de `release` é mesclado (aka _merged_) com a `main` e marcado (_aka tagged_) com um número de versão. Além disso, ela deve ser mesclado (aka _merged_) de volta ao `develop`, que pode ter progredido desde o início do lançamento. Por fim, o _branch_ `release` será excluído.

## Hotfix branches

_Branches_ de manutenção ou “_hotfix_” são usadas para corrigir rapidamente as versões de produção. _Branches_ de hotfix são muito parecidas com _branches_ de `release` e _branches_ de `features`, exceto que são baseadas em `main` ao invés de `develop`. Este é o único _branch_ que deve bifurcar (aka _fork_) diretamente da `main`. Assim que a correção for concluída, ela deve ser mesclada (aka _merged_) em `main` e `develop` (ou o _branch_ de `release` atual), e `main` deve ser marcado com um número de versão atualizado.

## Key points

1. A `develop` branch is created from `main`
2. A `release` branch is created from `develop`
3. `Feature` branches are created from `develop`
4. When a `feature` is complete it is merged into the `develop` branch
5. When the `release` branch is done it is merged into `develop` and `main`
6. If an issue in `main` is detected a `hotfix` branch is created from `main`
7. Once the `hotfix` is complete it is merged to both `develop` and `main`


