# Sprint 2

Meus objetivos eram ter o pytrees integrado com a simulação e gravar um vídeo da execução das missões.

## O que foi implementado

Implementei containers adicionais para o pytrees e o MissionControl e integrei todos os componentes do robô (pytrees, nav2) em um só modelo. Além disso adicionei o mapa e outras características do ambiente para a simulação.

O ambiente agora pode ser iniciado com o json da descrição do experimento criado pelo MissionControl e os robôs são criados com as características descritas na configuração.

Tive vários problemas para conseguir a navegação no mapa, mas ao longo do final de semana consegui resolvê-los. Havia feito a colisão no blender errado e dessa forma o LIDAR do robô atravessa as paredes.

## O que falta a ser implementado

Maior integração do pytrees com o ambiente, sensores de bateria e modificar atributos do nav2 (como velocidade média) conforme a descrição do experimento.