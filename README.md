# JLC Connect

JLC Connect é um aplicativo de celular e um painel web para as pessoas de uma construtora. O colaborador bate o ponto com GPS e foto, consulta o holerite e faz pedidos de férias, atestado e ajuste de ponto. O encarregado confere quem está na obra e o RH aprova os pedidos pelo próprio celular. A diretoria acompanha presença, folha, custo e prazo de cada obra no painel.

Fiz o projeto para uma empresa cliente, então o código é privado. Este repositório só mostra a descrição e as telas. Todos os nomes, obras, valores e documentos que aparecem nas imagens são fictícios, criados num banco de teste só para estes prints.

## Tecnologias

- **Aplicativo:** React Native com Expo
- **Back-end:** Java 17, Spring Boot, PostgreSQL, autenticação com JWT
- **Infraestrutura:** Docker

## Aplicativo

<table>
  <tr>
    <td align="center" valign="top"><img src="images/app-login.webp" width="200" alt="Tela de login"><br><sub>Entrada com o login da empresa e a senha.</sub></td>
    <td align="center" valign="top"><img src="images/app-inicio-colaborador.webp" width="200" alt="Início do colaborador"><br><sub>Início: relógio do dia, batidas já feitas e atalho para registrar a saída.</sub></td>
    <td align="center" valign="top"><img src="images/app-ponto.webp" width="200" alt="Tela do ponto"><br><sub>Ponto com a obra do dia, o horário da escala e as checagens de GPS, foto e aparelho.</sub></td>
    <td align="center" valign="top"><img src="images/app-meu-ponto.webp" width="200" alt="Resumo do mês"><br><sub>Resumo do mês: dias trabalhados, horas extras, atrasos e faltas.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="images/app-holerite.webp" width="200" alt="Holerite"><br><sub>Holerite de outubro com proventos, descontos e o FGTS do mês.</sub></td>
    <td align="center" valign="top"><img src="images/app-solicitacoes.webp" width="200" alt="Solicitações"><br><sub>Pedidos de férias, atestado e ajuste de ponto, cada um com o status atual.</sub></td>
    <td align="center" valign="top"><img src="images/app-efetivo-encarregado.webp" width="200" alt="Efetivo do dia"><br><sub>O encarregado confere quem está na obra hoje e gera o texto para o grupo.</sub></td>
    <td align="center" valign="top"><img src="images/app-gestao-rh.webp" width="200" alt="Gestão do RH"><br><sub>O RH aprova ou recusa atestados, férias e ajustes direto do celular.</sub></td>
  </tr>
</table>

## Painel web

![Painel executivo](images/painel-executivo.webp)

Painel da diretoria com pessoas, presença, folha do mês e aprovações pendentes.

![Presença e orçamento](images/painel-presenca-orcamento.webp)

Presença por dia nas últimas semanas, orçamento de cada obra e faltas e atrasos por obra.

![Obras e escalas](images/painel-obras-prazo.webp)

Obras com a equipe do dia, o orçamento e o aviso de entrega próxima ou atrasada.

![Equipe de hoje](images/painel-equipe-hoje.webp)

Quem já chegou, quem está atrasado e quem faltou em cada obra.

## Autor

Kelven, assistente de TI e estudante de Análise e Desenvolvimento de Sistemas.

- GitHub: [yzkkelven](https://github.com/yzkkelven)
- LinkedIn: [linkedin.com/in/john-undefined-8322b8422](https://www.linkedin.com/in/john-undefined-8322b8422)
- E-mail: johnkelves2031@gmail.com
