# 🧹 Otimização de Escalas de Tarefas Domésticas em Repúblicas Estudantis

[cite_start]Uma abordagem exata baseada em restrições para automatizar e otimizar a divisão de limpeza em repúblicas estudantis[cite: 2].

## 📖 Sobre o Projeto
[cite_start]A convivência em repúblicas estudantis exige uma organização rigorosa para garantir a harmonia entre os moradores[cite: 6]. [cite_start]Atualmente, distribuições manuais de tarefas geram ineficiências, sobrecarga e percepções de injustiça, pois muitas vezes não respeitam a disponibilidade de tempo dos indivíduos[cite: 8, 9]. 

[cite_start]Este projeto, desenvolvido para a Avaliação 2 de Inteligência Artificial [cite: 1][cite_start], resolve esse problema automatizando a geração de escalas que sejam matematicamente ótimas e justas[cite: 17]. [cite_start]O algoritmo minimiza o "custo" da escala, ponderando a dificuldade de cada cômodo com a indisponibilidade dos moradores[cite: 18].

## 🧠 Inteligência Artificial: CSP & Backtracking
[cite_start]O núcleo do solucionador utiliza o modelo de **Problema de Satisfação de Restrições (CSP)** combinado com busca em profundidade (**Backtracking**)[cite: 20]. [cite_start]Essa abordagem exata garante que as regras rígidas não sejam violadas e oferece a melhor relação entre tempo e qualidade para o número de moradores de uma república[cite: 21, 24].

### Modelagem do Problema
* [cite_start]**Variáveis:** As decisões do algoritmo são estruturadas na variável $X_{semana, comodo, vaga}$[cite: 37, 38]. [cite_start]Ela define quem fará qual tarefa e em qual período[cite: 39, 40, 41].
* [cite_start]**Domínio:** O leque de opções disponível corresponde ao conjunto de todos os moradores cadastrados na república[cite: 31, 32, 44, 47].

### Restrições Rígidas (Hard Constraints)
[cite_start]Regras lógicas que separam uma solução válida de uma falha[cite: 34, 35]:
* [cite_start]Cada cômodo recebe o número exato de moradores definidos (preenchimento de vagas)[cite: 49, 51].
* [cite_start]Todas as tarefas devem ser realizadas a cada semana[cite: 52].
* [cite_start]Um morador não pode ser alocado a mais de um cômodo na mesma semana[cite: 54].
* [cite_start]Um morador não pode repetir o mesmo cômodo em semanas diferentes[cite: 56].
* [cite_start]Viabilidade global: a quantidade de moradores deve ser suficiente para cobrir todas as demandas[cite: 57, 58, 59].

### Restrições Suaves e Justiça (Soft Constraints)
[cite_start]Para tornar o sistema mais justo e focar no bem-estar, foi incluída uma preferência de negócio[cite: 61, 62]:
* [cite_start]**Alternância de Folgas:** O algoritmo verifica se o morador estava alocado na semana anterior[cite: 65, 68]. [cite_start]Se sim, é aplicada uma `PENALIDADE_CONSECUTIVO` (peso 10.000) multiplicada ao custo da tarefa[cite: 63, 66, 72]. [cite_start]O sistema só escalará alguém duas vezes seguidas se for matematicamente impossível encontrar outra solução[cite: 69].

### Otimização por Estratégia de Poda
[cite_start]Para evitar que o sistema trave processando bilhões de combinações, o algoritmo monitora o `custo_atual` da escala[cite: 80, 81, 82]. [cite_start]Se esse valor se igualar ou ultrapassar o `melhor_custo` já encontrado nas iterações anteriores, o ramo de busca é imediatamente descartado (poda)[cite: 83, 84]. [cite_start]Isso reduz drasticamente o tempo computacional[cite: 86].

## 👥 Equipe Desenvolvedora
* [cite_start]Fernanda Andrade [cite: 3]
* [cite_start]Hugo Faria [cite: 3]
* [cite_start]Luiz Carvalho [cite: 3]
* [cite_start]Marcos Euzébio [cite: 3]
* [cite_start]Nicole Bertolino [cite: 3]

## 🚀 Como Executar
1. Clone o repositório:
   ```bash
   git clone git@github.com:hugo-augusto/Escala-justa-pra-rep-blica.git