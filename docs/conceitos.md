# Conceitos Fundamentais

## 1. O que é força bruta?

A força bruta é uma técnica de tentativa de autenticação que consiste em testar diferentes combinações de credenciais até encontrar uma combinação válida.
Esse tipo de comportamento pode comprometer contas quando existem senhas fracas, ausência de mecanismos de proteção ou monitoramento insuficiente.

## 2. O que é a Medusa?

A Medusa é uma ferramenta de auditoria de autenticação que permite avaliar a segurança de serviços que utilizam login e senha.
Ela é conhecida por trabalhar com diferentes módulos de autenticação e pela possibilidade de realizar verificações paralelas.
Neste projeto, sua finalidade será estudada conceitualmente, sem executar tentativas reais de descoberta de credenciais.

## 3. O que são listas de palavras (Wordlists)?

Wordlists são arquivos que armazenam palavras ou combinações de texto utilizadas em diferentes atividades de segurança.

Em auditorias de autenticação, elas podem representar possíveis senhas. Seu uso inadequado pode facilitar tentativas automatizadas de acesso.

## 4. Serviços estudados

- **FTP:** protocolo utilizado para transferência de arquivos. A autenticação pode ser um ponto vulnerável quando não existem controles adequados.
- **HTTP:** protocolo utilizado na comunicação entre navegadores e servidores. Sistemas web podem apresentar formulários de autenticação.
- **SMB:** protocolo utilizado para compartilhamento de arquivos e recursos em redes.

## 5. Diferença entre força bruta e password spraying

- **Força bruta:** concentra-se em testar várias combinações de senha contra uma conta.
- **Password spraying:** utiliza uma quantidade reduzida de senhas comuns em diferentes contas.

Ambas as práticas podem gerar riscos de segurança e devem ser identificadas por mecanismos de monitoramento.

## 6. Importância da auditoria

Auditorias de autenticação ajudam a identificar falhas nos mecanismos de proteção, avaliar políticas de senhas e propor melhorias para reduzir acessos indevidos.
