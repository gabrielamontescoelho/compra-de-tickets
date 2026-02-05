# 🎟️ E-Ticket - Sistema de Reserva de Ingressos

O **E-Ticket** é uma aplicação interativa para simulação de compra de ingressos em tempo real. O projeto foca em uma experiência de usuário (UX) fluida, utilizando manipulação dinâmica do **DOM** para gerenciar estoques de diferentes setores de um evento.

<img width="1348" height="609" alt="Captura de tela 2026-02-05 181446" src="https://github.com/user-attachments/assets/3c859747-29e4-4093-afbf-cd461a3c740c" />


---

## 🚀 Tecnologias Utilizadas

<img src="https://img.shields.io/badge/HTML-239120?style=for-the-badge&logo-html5&logoColor-white" height="50"> <img src="https://img.shields.io/badge/CSS-239120?&style=for-the-badge&logo-CSS3&logoColor=white" height="50" > <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" height="50" >


---

## 🛠️ Funcionalidades

* **Validação de Entrada**: O sistema impede a compra se a quantidade for menor ou igual a zero ou se o campo estiver vazio.
* **Controle de Estoque Real**: Diminui automaticamente a quantidade disponível de acordo com o tipo de ingresso selecionado (Pista, Cadeira Superior ou Cadeira Inferior).
* **Feedback ao Usuário**: Alertas personalizados para informar o sucesso da compra ou erro de disponibilidade.

---

## 💻 Como funciona a lógica?

O sistema utiliza funções para processar a venda. Ao clicar no botão comprar:
1. O script identifica o setor escolhido no menu suspenso.
2. Verifica se a quantidade solicitada é válida (número positivo).
3. Compara a solicitação com o saldo disponível no elemento HTML (`textContent`).
4. Se houver estoque, subtrai o valor e atualiza o visor em tempo real.

---

## Desenvolvido por:

**Gabriela Montes**, estudante de desenvolvimento web.

Projeto feito a partir de modelo do curso Alura.


