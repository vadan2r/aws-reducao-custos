# aws-reducao-custos
Projeto DIO Redução de custos em farmácias com serviço AWS

# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 13 jan 2026  
Empresa: Abstergo Industries  
Responsável: Rodrigo R.

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Rodrigo R.**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos em uma indústria farmacêutica que atua como hub de distribuição de produtos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1
- **Amazon EC2 com Savings Plans**
- **Foco da ferramenta:** Redução de custos em infraestrutura de servidores.  
- **Descrição de caso de uso:** A empresa atualmente não possui serviços em nuvem e depende de servidores físicos para processar pedidos e gerenciar estoques. Com a migração para **Amazon EC2**, é possível substituir servidores locais por instâncias na nuvem. Ao contratar **Savings Plans**, a empresa garante descontos significativos em uso contínuo de instâncias, reduzindo custos de operação e manutenção de hardware físico.

### Etapa 2
- **Amazon S3 (Simple Storage Service)**
- **Foco da ferramenta:** Armazenamento escalável e econômico.  
- **Descrição de caso de uso:** A Abstergo Industries lida com grandes volumes de dados, como catálogos de produtos, documentos regulatórios e históricos de pedidos. Com o **Amazon S3**, esses dados podem ser armazenados de forma segura e com custo variável conforme o uso. Além disso, o recurso de **S3 Intelligent-Tiering** permite mover automaticamente dados pouco acessados para camadas de menor custo, otimizando despesas de armazenamento.

### Etapa 3
- **AWS Lambda**
- **Foco da ferramenta:** Processamento sob demanda sem necessidade de servidores dedicados.  
- **Descrição de caso de uso:** A empresa pode automatizar tarefas como geração de relatórios de estoque, integração com sistemas de parceiros e envio de notificações sem manter servidores ativos. O **AWS Lambda** cobra apenas pelo tempo de execução do código, eliminando custos de infraestrutura ociosa e garantindo maior eficiência em processos repetitivos.

## Conclusão
A implementação de ferramentas na empresa *Abstergo Industries* tem como esperado **redução de custos operacionais, maior escalabilidade e eliminação de gastos com infraestrutura física**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos
- Manual de boas práticas de uso do Amazon EC2  
- Guia de configuração do Amazon S3  
- Documentação de funções Lambda para integração de sistemas  

Assinatura do Responsável pelo Projeto:  

**Rodrigo R.**
