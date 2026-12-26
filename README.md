# Churn em telecom

Dashboard em Power BI sobre 7.043 clientes de uma operadora, para entender quem cancela e por quê. A taxa geral de churn é de **26,5%**.

![Visão geral do dashboard](Images/report_page-0001.jpg)

## Principais resultados

- **Contrato é o maior divisor.** O churn é de 45,8% no plano mensal e de 2,5% no contrato de dois anos.
- **Os primeiros seis meses são críticos.** Nessa faixa, 53,3% dos clientes cancelaram.
- **A concorrência pesa.** Os dois motivos mais citados são aparelhos melhores e ofertas melhores em concorrentes.
- **A Oferta E chama atenção.** Ela tem churn de 52,9%, contra 6,7% na Oferta A. Parte disso pode vir do tempo de casa, já que a Oferta E se concentra em clientes novos.
- **Fibra óptica cancela mais:** 40,7%, contra 18,6% no DSL.
- **Clientes sem dependentes cancelam mais:** 32,6%, contra 6,5% entre os que têm.

## O que eu testaria

1. Incentivo para migrar do plano mensal para contratos longos.
2. Acompanhamento ativo nos seis primeiros meses.
3. Revisão da Oferta E, comparando clientes com o mesmo tempo de casa.
4. Investigação de qualidade e preço na fibra.

Os números mostram associação, não causa. Cada ação pede um teste com grupo de controle.

<details>
<summary>Outras páginas do dashboard</summary>

![Motivos de cancelamento](Images/report_page-0002.jpg)
![Contrato e tempo de casa](Images/report_page-0003.jpg)
![Modelo de dados](Images/Data%20Modeling.png)

</details>

## Arquivos

- `churn.pbix`: dashboard
- `report.pdf`: versão para leitura
- `Dados/`: [IBM Telco Customer Churn](https://www.kaggle.com/datasets/ylchang/telco-customer-churn-1113_)
