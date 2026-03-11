# 🧹 Otimização de Escalas de Tarefas Domésticas em Repúblicas Estudantis

Uma abordagem exata baseada em restrições para automatizar e otimizar a divisão de limpeza em repúblicas estudantis[cite: 2].

## 📖 Sobre o Projeto
A convivência em repúblicas estudantis exige uma organização rigorosa para garantir a harmonia entre os moradores. Atualmente, distribuições manuais de tarefas geram ineficiências, sobrecarga e percepções de injustiça, pois muitas vezes não respeitam a disponibilidade de tempo dos indivíduos. 

Este projeto, desenvolvido para a Avaliação 2 de Inteligência Artificial , resolve esse problema automatizando a geração de escalas que sejam matematicamente ótimas e justas. O algoritmo minimiza o "custo" da escala, ponderando a dificuldade de cada cômodo com a indisponibilidade dos moradores.

## 🧠 Inteligência Artificial: CSP & Backtracking
O núcleo do solucionador utiliza o modelo de **Problema de Satisfação de Restrições (CSP)** combinado com busca em profundidade (**Backtracking**).Essa abordagem exata garante que as regras rígidas não sejam violadas e oferece a melhor relação entre tempo e qualidade para o número de moradores de uma república.

### Modelagem do Problema
**Variáveis:** As decisões do algoritmo são estruturadas na variável $X_{semana, comodo, vaga}. Ela define quem fará qual tarefa e em qual período].
**Domínio:** O leque de opções disponível corresponde ao conjunto de todos os moradores cadastrados na república.

### Restrições Rígidas (Hard Constraints)
Regras lógicas que separam uma solução válida de uma falha:
Cada cômodo recebe o número exato de moradores definidos (preenchimento de vagas).
Todas as tarefas devem ser realizadas a cada semana.
Um morador não pode ser alocado a mais de um cômodo na mesma semana.
Um morador não pode repetir o mesmo cômodo em semanas diferentes.
Viabilidade global: a quantidade de moradores deve ser suficiente para cobrir todas as demandas.

### Restrições Suaves e Justiça (Soft Constraints)
Para tornar o sistema mais justo e focar no bem-estar, foi incluída uma preferência de negócio[:
**Alternância de Folgas:** O algoritmo verifica se o morador estava alocado na semana anterior. Se sim, é aplicada uma `PENALIDADE_CONSECUTIVO` (peso 10.000) multiplicada ao custo da tarefa.O sistema só escalará alguém duas vezes seguidas se for matematicamente impossível encontrar outra solução.

### Otimização por Estratégia de Poda
Para evitar que o sistema trave processando bilhões de combinações, o algoritmo monitora o `custo_atual` da escala. Se esse valor se igualar ou ultrapassar o `melhor_custo` já encontrado nas iterações anteriores, o ramo de busca é imediatamente descartado (poda).Isso reduz drasticamente o tempo computacional.

## 👥 Equipe Desenvolvedora
Fernanda Andrade,
Hugo Faria,
Luiz Carvalho, 
Marcos Euzébio, 
Nicole Bertolino 

## 🚀 Como Executar
1. Clone o repositório:
   ```bash
   git clone git@github.com:hugo-augusto/Escala-justa-pra-rep-blica.git
