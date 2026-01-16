# RELATÓRIO DE IMPLANTAÇÃO DE SERVIÇO AWS

Data: [16/01/2025]
Empresa: Abstergo Industries 
Responsável: [Josué Fernandes]

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa [Abstergo Industries], realizado por [Josué Fernandes]. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- [AWS Lambda (Compute Serverless)]
- [Fornecer 100% da infraestrutura de servidor para a aplicação, sem que seja necessário a equipe se preocupar com manutenção, dimensionamento ou escalonamento]
- [Hospedagem do backend da aplicação da farmácia, garantindo a disponibilidade, escalabilidade, flexibilidade, e o mais importante, com custos proporcionais à utilização]

Etapa 2: 
- [Amazon API Gateway]
- [Garantir a segurança do ambiente da Abstergo Industries, fazendo uma esposição segura de suas APIs, bem como fazendo a distribuição otimizada das requisições dos diversos clientes (aplicativo WEB, mobile etc.), bem como fazendo o balanceamento de carga entre as instâncias ativas, já que também possui integração com o AWS Lambda]
- [Exposição das APIs da Abstergo Industries para: aplicativo mobile, sistema web e integração com parceiros, eliminando custos com servidores web e balanceadores de carga, sendo cobrado um valor fixo por requisição]

Etapa 3: 
- [Amazon Aurora Serverless (RDS Serverless)]
- [Fornecer um banco de dados relacional escalável e totalmente gerenciado pela AWS, garantindo segurança e disponibilidade da base de dados]
- [Uso do banco de dados para armazenamento de produtos, estoque, vendas, clientes etc. Com possibilidade de escalar a capacidade do banco a depender da demanda e sem a necessidade de um DBA especializado]



## Conclusão
Segue abaixo uma tabela comparativa, utilizando valores estimados, entre o cenário de utilizarmos as ferramentas AWS ou seguirmos com tudo on premise (gerenciado pela Abstergo Industries, localmente):

## 📌 1) Estimativa de Custos Mensais — AWS Serverless
``` text
| Serviço AWS                    | Estimativa de custo mensal        | Justificativa |
|--------------------------------|----------------------------------|---------------|
| AWS Lambda                     | ~ USD 6,60 (~R$ 35)              | ~10 milhões de invocações/mês, cobrança por execução e tempo de computação |
| Amazon API Gateway (HTTP API)  | ~ USD 10,00 (~R$ 52)             | ~10 milhões de requisições/mês, cobrança por volume de chamadas |
| Amazon Aurora Serverless       | ~ USD 30–60 (~R$ 160–310)        | Banco de dados relacional serverless, cobrança por capacidade utilizada (ACUs) |
| **Total AWS Serverless**       | **~ USD 47–77 (~R$ 250–400)**    | Infraestrutura totalmente gerenciada e escalável |
```

## 📌 2) Estimativa de Custos Mensais — Cenário On-Premise
``` text
| Categoria                              | Estimativa mensal        | Considerações |
|---------------------------------------|--------------------------|---------------|
| Servidor de aplicação                 | R$ 800 – R$ 1.200        | Servidor físico ligado 24/7 |
| Servidor de banco de dados            | R$ 800 – R$ 1.500        | Banco relacional dedicado |
| Rede e segurança                      | R$ 300 – R$ 500          | Firewall, switches e link dedicado |
| Manutenção de infraestrutura / DBA   | R$ 1.500 – R$ 3.000      | Profissional dedicado ou terceirizado |
| Licenças de software                  | R$ 200 – R$ 500          | SO, ferramentas de backup e monitoramento |
| Energia, refrigeração e espaço físico | R$ 500 – R$ 1.000        | Custos fixos do ambiente |
| **Total On-Premise**                  | **R$ 4.100 – R$ 7.700**  | Alto custo fixo mensal |
```

## 📌 3) Tabela Comparativa — AWS Serverless vs On-Premise
``` text
| Categoria                    | AWS Serverless              | On-Premise                       |
|-----------------------------|-----------------------------|----------------------------------|
| Infraestrutura física       | Não necessária              | Necessária (servidores próprios) |
| Modelo de cobrança          | Pay-per-use                 | Custo fixo mensal                |
| Escalabilidade              | Automática                  | Manual                           |
| Custo mensal estimado       | R$ 250 – R$ 400             | R$ 4.100 – R$ 7.700              |
| Manutenção operacional      | Baixa (AWS gerencia)        | Alta (equipe interna)            |
| Necessidade de DBA/DevOps   | Baixa                       | Alta                             |
| Alta disponibilidade        | Nativa                      | Custo adicional                  |
| Infraestrutura ociosa       | Não                         | Sim                              |
```

As ferramentas propostas apresentam custos variáveis no formato pay as you go (pagamento conforme uso), evitando a necessidade de altos investimentos iniciais em hardware, contratação e manutenção de equipes especializadas em infraestrutura, segurança, devops e banco de dados. Além da redução estimada de custos mensais de até 90% (valores estimados) e redução de risco, a adoção dessas ferramentas de cloud computing permite que o time de TI da Abstergo Industries seja focado no desenvolvimento de software para o atendimento das necessidades dos clientes, gerando soluções mais assertivas e robustas (redução de custos indiretos com retrabalho e/ou insatisfação dos clientes).

## Anexos

[lista de anexos, como manuais, documentos, planilhas, entre outros]

Assinatura do Responsável pelo Projeto:

[Josué Fernandes]