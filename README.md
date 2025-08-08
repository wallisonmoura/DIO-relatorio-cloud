# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 08/08/2025  
Empresa: Abstergo Industries  
Responsável: Wallison MR

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Wallison MR. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:
- Amazon EC2 (Elastic Compute Cloud)
- Fornecimento de capacidade computacional escalável na nuvem.
- Substituição de servidores físicos locais por instâncias EC2, com reconfiguração para utilizar instâncias spot e reserved onde aplicável. Essa migração reduziu custos com hardware, manutenção e energia elétrica, além de permitir escalabilidade automática com Auto Scaling em horários de pico.

Etapa 2:
- Amazon S3 (Simple Storage Service)
- Armazenamento escalável, seguro e econômico de arquivos.
- Armazenamento de documentos, backups e ativos estáticos em buckets S3. Foi realizada a configuração de políticas de ciclo de vida para mover automaticamente arquivos antigos para classes mais baratas (S3 Glacier), reduzindo os custos de armazenamento a longo prazo.

Etapa 3:
- AWS Lambda
- Processamento sob demanda sem necessidade de servidores
- Com a adoção do AWS Lambda, diversos processos internos da empresa — como envio de relatórios automáticos, verificação de lotes e notificações de anomalias em tempo real — foram automatizados sem a necessidade de manter servidores em execução contínua, reduzindo custos com infraestrutura e otimizando o tempo da equipe de TI.

## Conclusão

A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução imediata de custos operacionais, a eliminação de servidores ociosos, a automação de processos manuais e a maior escalabilidade da infraestrutura de TI, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.
