# Sistema de agendamento do refeitório escolar.

## Visão Geral
Este sistema faz que o aluno que virá jantar no refeitório, marque a sua presença. Para que seja evitado a falta ou a sobra de comida feita.

## User Stories:

### Para usuários:
1. **Como um usuário,** eu quero poder fazer o agendamento para que eu consiga jantar na escola.
2. **Como um usuário,** eu quero receber notificações para que eu consiga ver se tem janta ou não e caso eu tenha um aviso de ausência. 

### Para diretores e coordenadores:
1. **Como um diretor,** eu quero poder monitorar e editar os agendamentos para que eu consiga ter controle de quantas pessoas irão.
2. **Como um coordenador,** eu quero poder desbloquear os alunos para que eu consiga entender a sitação.

## Requisitos Não Funcionais:
1. O site terá como mudar sua foto de perfil no site.
2. O site terá como ver cada pessoa que marcou, para o administrador, com opções de marcar ausente.
3. As pessoas que poderam modificar serão a diretoria e coordenadores, e para moderar, secretaria, porteiro e um controle.
4. O sistema de bloqueio fará que a pessoa que ficou com 3 ausências seja bloqueado e para desbloquear, terá que contatar a diretoria ou coordenador.

## Regras de negócios:
1. Caso marque e falte, terá o limite de de 3 ausências.
2. Se chegar no limite de 3 faltas, será bloqueado de marcar a presença.

## Tecnologias Utilizadas
- Back-end: Node.js, Express
- Front-end: React
- Banco de dados: MongoDB
- Servidor: AWS
