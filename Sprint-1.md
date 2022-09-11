# Sprint 1

Para o primeiro sprint criei o sistema de orquestramento de trials com o docker para a nossa missão do LabSamples com o MissionControl. 

Meu objetivo era executar uma missão no gazebo com o pytrees dentro do ambiente docker programável com possibilidade de execução distribuída dos trials.

## O que foi implementado

Implementei alguns wrappers ao redor dos containers do docker sdk que possibilitam programaticamente adicionar containers baseados em Dockerfiles prévios. Também pode-se adicionar mounts, volumes, variáveis de ambiente, etc. dinamicamente para seu container.

Além disso, adicionei funções para facilitar a execução de containers com interface gráfica, o que geralmente é um pouco chato na linha de comando. Adicionei funções para execução de interfaces gráficas "normais" e interfaces baseadas no OpenGL que precisam dos drivers da nvidia.

## A simulação

A simulação consiste nos containers do Gazebo, de cada Turtlebot e do Nav2.