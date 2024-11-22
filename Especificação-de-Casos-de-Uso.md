### UC-01: Chamar o Elevador

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite que o usuário solicite o elevador através da botoeira externa.                                                                            |
| *Atores*         | Usuário                                                                                                                                                                     |
| *Pré-condições*  | - O sistema deve estar operacional.<br>- A botoeira externa deve estar conectada e funcionando.                                                          |
| *Pós-Condição*   | - O elevador é chamado para o andar do usuário.                   |
| *Fluxo Principal*| 1. O usuário pressiona o botão de chamada na botoeira externa.<br>2. O sistema verifica a disponibilidade do elevador.<br>3. O elevador se dirige ao andar solicitado. |
| *Fluxo Alternativo* | 1. Se o elevador estiver em manutenção, o sistema exibe uma mensagem de indisponibilidade. |
| *Fluxo de Exceção* | 1. Caso a botoeira esteja com defeito, o sistema registra o problema e exibe uma mensagem de erro. |




### UC-02: Controlar Carga

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Monitora e controla a capacidade de carga do elevador, emitindo alertas e interrompendo a operação se a capacidade for excedida.                                                                            |
| *Atores*         | Sensor de Carga                                                                                                                                                                     |
| *Pré-condições*  | - O sensor de carga deve estar funcionando corretamente.<br>- O elevador deve estar em operação.                                                          |
| *Pós-Condição*   | -  O sistema emite um alerta se a carga for excedida e interrompe a operação.                
| *Fluxo Principal* | 1. O sensor de carga monitora o peso no elevador. <br> 2. Se o peso exceder o limite, o sistema emite um aviso sonoro e visual. <br> 3. O elevador permanece parado até que a carga seja reduzida. |
| *Fluxo Alternativo* | 1. Se o peso retornar ao limite aceitável, o elevador retoma a operação normalmente. |
| *Fluxo de Exceção* | 1.  Se o sensor de carga apresentar falha, o sistema registra o erro e informa ao operador. |




### UC-03: Selecionar Andar

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite que o usuário selecione o andar desejado dentro do elevador.                                                                            |
| *Atores*         | Usuário                                                                                                                                                                     |
| *Pré-condições*  | - O elevador deve estar em operação.<br>- Os botões de seleção de andar devem estar funcionando.                                                          |
| *Pós-Condição*   | - O elevador inicia a movimentação para o andar selecionado.                   |
| *Fluxo Principal*| 1. O usuário seleciona o andar desejado no painel do elevador.<br>2.  O sistema registra o andar selecionado e movimenta o elevador para o destino.|
| *Fluxo Alternativo* | 1. Se o andar selecionado for VIP, o sistema solicita autenticação via reconhecimento facial. |
| *Fluxo de Exceção* | 1. Caso o botão de andar esteja defeituoso, o sistema registra o problema e informa ao operador. |





### UC-04: Acessar andar VIP

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite o acesso aos andares VIP somente através de reconhecimento facial.                                                                            |
| *Atores*         | Usuário, Reconhecimento Facial                                                                                                                                                                     |
| *Pré-condições*  | - O reconhecimento facial deve estar ativado e funcionando.<br>- O usuário deve ter permissão para acessar o andar VIP.                                                          |
| *Pós-Condição*   | - O usuário é autorizado e o elevador se dirige ao andar VIP.                    |
| *Fluxo Principal*| 1. O usuário seleciona um andar VIP.<br>2. O sistema ativa o reconhecimento facial.<br>3. Se a autenticação for bem-sucedida, o elevador se dirige ao andar VIP. |
| *Fluxo Alternativo* | 1. Se a autenticação falhar, o acesso ao andar VIP é negado e exibe uma mensagem para o usuário de acesso negado, enviando o erro para o operador. |
| *Fluxo de Exceção* | 1. Caso o sistema de reconhecimento facial apresente falhas, o sistema informa o erro ao operador. |




### UC-05: Acionar Emergências

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite que o usuário acione uma emergência para interromper a operação do elevador.                                                                            |
| *Atores*         | Usuário                                                                                                                                                                    
| *Pré-condições*  | - O sistema deve estar em operação.<br>- O botão de emergência deve estar funcionando.                                                         
| *Pós-Condição*   | - O elevador para e abre as portas para evacuação.<br>                    |
| *Fluxo Principal*| 1. O usuário pressiona o botão de emergência.<br>2. O sistema interrompe a operação, verifica se está em um andar válido e abre as portas.
| *Fluxo Alternativo* | 1. Se o elevador não estiver no andar correto de acordo com o protocolo ao acionar uma emergência, o elevador destina-se ao andar correto e após realizado a movimentação, abre as portas.<br>2. Se a emergência for falsa, o operador pode cancelar o alarme e retomar a operação. |
| *Fluxo de Exceção* | 1. Caso o botão de emergência apresente falha, o sistema registra o problema e informa ao operador, fazendo uma chamada de ligação imediatamente para o controlador descobrir o problema que está ocorrendo com o usuário. |




### UC-06: Responder a outras Emergências

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Garante que o elevador responda adequadamente a emergências, como falta de energia ou falha mecânica.                                                                            |
| *Atores*         | Usuário Master                                                                                                                                                                 
| *Pré-condições*  | - O sistema deve estar monitorando as condições operacionais do elevador.                                                          
| *Pós-Condição*   | -  O elevador se dirige ao andar definido pelo protocolo de emergências e abre as portas.
| *Fluxo Principal*| 1. O sistema detecta uma emergência (ex.: falta de energia).<br>2. O sistema verifica qual o protocolo a ser seguido de acordo com a emergência.<br>4. O sistema informa ao usuário Master sobre a falha ocorrida.<br>3. O Usuário Master dirige o elevador ao andar definido pelo protocolo e abre as portas. |
| *Fluxo Alternativo* | Nenhum |
| *Fluxo de Exceção* | Nenhum |




### UC-07: Responder à Situação de Incêndio

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Garante que todos os elevadores se direcionem ao térreo e abram as portas imediatamente em caso de detecção de incêndio.                                                                            |
| *Atores*         | Detector de Incêndio                                                                                                                                                               
| *Pré-condições*  | - O detector de incêndio deve estar operacional.<br>- O sistema deve estar monitorando o detector.                                                          
| *Pós-Condição*   | - Os elevadores chegam ao térreo e permanecem com as portas abertas para evacuação.
| *Fluxo Principal*| 1. O detector de incêndio identifica a presença de fumaça ou calor extremo.<br>2. O sistema aciona o modo de emergência para incêndio.<br>3. O sistema dirige todos os elevadores ao térreo e abrem as portas.<br>4. Os elevadores permanecem no térreo até que o alarme de incêndio seja desativado. |
| *Fluxo Alternativo* | 1. Se o detector identificar uma falha, o sistema emite um aviso para inspeção. |
| *Fluxo de Exceção* | 1. Se o elevador estiver em manutenção, ele ignora o comando de emergência e envia um alerta ao operador. |




### UC-08: Definir Divisão de Serviço e Usuário VIP

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite que o Usuário Master configure quais elevadores atendem determinadas divisões de andares e defina os usuários VIP.                                                                            |
| *Atores*         | Usuário Master                                                                                                                                                                 
| *Pré-condições*  | - O Usuário Master deve estar autenticado no sistema.<br>- O sistema de controle deve estar acessível.                                                          
| *Pós-Condição*   | - As configurações de divisão de serviço e usuários VIP são aplicadas aos elevadores.
| *Fluxo Principal*| 1. O Usuário Master acessa a tela de configuração na sala de comando.<br>2. O sistema exibe as opções de divisão de serviço e configuração de usuários VIP.<br> 3. O Usuário Master define as divisões de serviço para os elevadores.<br>4. O Usuário Master configura os usuários VIP para acesso especial.<br>5. O sistema salva e aplica as configurações. |
| *Fluxo Alternativo* | 1. Se as configurações forem inválidas, o sistema exibe uma mensagem de erro e solicita correção. |
| *Fluxo de Exceção* | 1. Caso o sistema de controle apresente falhas, o processo é interrompido e o erro é registrado. |





### UC-09: Parar Elevador

| *Aspecto*        | *Descrição*                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Função*         | Permite que o Usuário Master interrompa a operação do elevador manualmente em situações de emergência ou manutenção.                                                                            
| *Atores*         | Usuário Master                                                                                                                                                                 
| *Pré-condições*  | - O Usuário Master deve estar autenticado no sistema.<br>- O sistema de controle deve estar operacional.                                                          
| *Pós-Condição*   | - O elevador interrompe a operação e permanece parado até nova instrução.
| *Fluxo Principal*| 1.O Usuário Master acessa o comando de parada na interface de controle.<br>2. O sistema verifica a autorização do Usuário Master.<br>3. O sistema envia o comando para interromper a operação do elevador.<br>4. O elevador para e mantém as portas fechadas. |
| *Fluxo Alternativo* | 1. Se o comando de parada for acidental, o Usuário Master pode cancelar a ação e retomar a operação. |
| *Fluxo de Exceção* | 1. Caso o sistema de controle apresente falhas ao tentar parar o elevador, o sistema emite um alerta. |
