Curso -Engenharia de Software
Disciplina: Algoritmos de Programação, Projetos e Computação- APPC (PRÁTICA)
Atividade Avaliativa A1– 2026
Orientações
• Data de Entrega: 10/05/2026 até as 23h59min
• Este trabalho deve ser elaborado TIMES DE NO MÍNIMO 03 E MÁXIMO 04 ALUNOS
• O Time deverá elaborar o que é pedido e entregar os arquivos via Canvas
• O Time deve ser composto de elementos que estão na mesma sala da AULA PRÁTICA.
• Crie o seu Time no Canvas. Siga as orientações da professora
• TRABALHE NESSE PROJETO SOMENTE COM OS COMANDOS BÁSICOS VISTOS ATÉ O
MOMENTO, OU SEJA, FUNÇÕES.
• ATENÇÃO!!! Trabalhos envolvendo conceitos não discutidos em aula até a semana de
10/04, podem ser desconsiderados, ou seja, a nota atribuída ao Time será zero
Projeto: Sistema de Escoamento de Unidades de Carga (SEUC-4)
IDEIA –
O Dilema da Refinaria Delta-9
A Refinaria Delta-9 opera com um Duto Principal de Escoamento (DPE), que mantém a operação da
Refinaria “viva”.
Durante um turno, várias leituras de pressão hidrodinâmica são realizadas nesse duto que tem com
unidade de medida a UPC (Unidade de Pressão Constrita)
Recentemente, uma tempestade geomagnética fritou os chips de memória estática do servidor central.
O resultado? O sistema perdeu a capacidade de "armazenar" dados. Ele consegue ler o que está
acontecendo agora, mas esquece o que aconteceu há um segundo. Portanto, a Refinaria Delta-9 está
operando com o duto de escoamento sem memória de armazenamento.
Atualmente, o controle de pressão está sendo feito manualmente por operadores exaustos. Se a
pressão subir demais e não for detectada, o duto rompe; se cair demais, o fluído cristaliza e entope o
sistema.
Como engenheiros de software, vocês foram contratados para criar o SEUC-4, um código "leve" o
suficiente para rodar diretamente nos buffers dos sensores, sem depender de memória de
armazenamento. O sistema deve ser uma sentinela de fluxo: ele “observa” o dado passar, aplica a
matemática necessária, atualiza os registros de segurança e descarta o valor para abrir espaço para o
próximo.
O maior medo da diretoria é o "Efeito de Fadiga de Material":
• Um pico isolado de pressão (Zona Vermelha) o duto aguenta.
• Se dois picos ocorrerem em sequência, a vibração harmônica destruirá as juntas de
expansão. E a interrupção deve ser imediata.
A missão do seu Time é garantir que o SEUC-4 seja o cérebro que falta à Delta-9. Considerando que não
dá para olhar para trás e ver o histórico; vocês devem programar o sistema para "sentir" o perigo
enquanto ele acontece.
PROJETO
O TIME deverá desenvolver um programa em linguagem PYTHON que solicite ao operador o número total
de leituras da pressão hidrodinâmica que serão realizadas no seu turno. Cada leitura passará por um
processamento lógico imediato.
Regras de Negócio e Restrições desse processamento:
• Ajuste Térmico: Leituras acima de 150 UPCs sofrem um acréscimo de 8% (expansão térmica).
• Leituras abaixo ou iguais a 150 UPCs sofrem uma redução de 4% (contração).
• Classificação de Estabilidade:
• Zona Verde (Estável): Entre 120 UPCs e 180 UPCs (após o ajuste).
• Zona Amarela (Oscilação): Fora da Zona Verde, mas abaixo de 250 UPCs (após o ajuste).
• Zona Vermelha (Crítica): Qualquer valor acima de 250 UPCs (após o ajuste).
• Protocolo de Travamento: Se o sistema detectar duas leituras consecutivas na Zona Vermelha,
o escoamento deve ser interrompido imediatamente por segurança.
• Métricas Finais: Ao encerrar (por conclusão ou travamento), o sistema deve exibir:
1. A média das pressões já ajustadas.
2. A menor pressão registrada durante todo o processo.
3. A porcentagem de leituras que ficaram na "Zona Verde".
4. Se houve travamento, o percentual de leituras realizadas
Atenção!!! A criatividade do Time é muito importante para o desenvolvimento do projeto. Nos
âmbitos de Interface com o usuário, cálculos extras para a Refinaria etc.
Entregas
• O Time deverá entregar um RELATÓRIO apresentando o projeto desenvolvido. Este relatório deverá
ser apresentado da seguinte forma:
• Arquivo em pdf, contendo:
• Capa com Nome e RA dos Alunos em Ordem Alfabética
• Introdução – Descrição do Problema, apresentação do problema que foi resolvido.
Considere que quem irá ler este relatório não tem noção nenhuma do sistema que foi
desenvolvido pelo Time.
• Desenvolvimento do Projeto –
• Falar sobre a construção do projeto, se usou alguma biblioteca a mais e justificar.
• Descrever as dificuldades e soluções que o Time encontrou durante o
desenvolvimento. As ideias extras que o Time implementou para ajudar a Refinaria,
justificando a sua importância e explicando sua implementação.
• Deixar claro qual IDLE em que o sistema deve ser executado
• Referência Bibliográfica – Se forem de sites colocar a data de acesso.
• TODO RELATÓRIO POSSUI REFERÊNCIA BIBLIOGRÁFICA.
• PODEM SER A NOTAS DE AULA DO CANVAS.
• PESQUISE COMO INSERIR CORRETAMENTE EM UM RELATÓRIO A REFERÊNCIA
• O arquivo contendo o projeto em Linguagem Python, ou seja, o ARQUIVO COM EXTENSÃO py.
• Compatível com IDLE do PHYTON.org ou VSCODE.
Critério de Avaliação
• Todo o conteúdo pedido deve ser entregue e na forma descrita acima. O desrespeito dessa regra
acarreta perda de nota
• A professora irá acompanhar o desenvolvimento do projeto durante as aulas, avaliando a participação
de cada integrante, ISSO FAZ PARTE DA NOTA E AVALIAÇÃO DE CADA INTEGRANTE DO TIME
• Caso a professora considere necessário o Time irá apresentar o projeto e será questionado sobre ele.
Todos os alunos devem estar presentes na apresentação. A falta do aluno acarreta a NÃO
ATRIBUIÇÃO DE NOTA PARA O MESMO
• As notas do projeto serão atribuídas de forma comparativa, ou seja, do melhor projeto ao pior
• As notas dentro do Time serão de acordo com o desempenho do aluno na arguição
