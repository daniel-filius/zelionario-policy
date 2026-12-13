---
title: Exclusão de Conta — Zé-lionário
---

# Exclusão de Conta — Zé-lionário

**App:** Zé-lionário (`br.com.zelionario.game`)
**Desenvolvedor:** Daniel Filho
**Última atualização:** 13 de dezembro de 2026

Este documento descreve como excluir sua conta e os dados associados ao aplicativo **Zé-lionário**. Há dois caminhos: direto no app (imediato) ou por e-mail.

---

## Opção 1 — Excluir pelo app (imediato)

1. Abra o Zé-lionário e toque no ícone de engrenagem (Configurações).
2. Na seção **Conta**, toque em **Excluir conta e dados**.
3. Confirme. Se sua conta Google estiver conectada, o app pede que você a selecione de novo para confirmar que é você.

A exclusão acontece na hora e não pode ser desfeita.

---

## Opção 2 — Solicitar por e-mail

Use esta opção se você não tem mais o app instalado. Envie um e-mail para **danielfilho8@gmail.com** com:

- **Assunto:** `[Zé-lionário] Solicitação de exclusão de conta`
- **Corpo:** o e-mail vinculado à sua conta Google no app (se você conectou). Se você jogou apenas no modo anônimo, mencione isso e descreva a data aproximada do último acesso.

Confirmaremos o recebimento em até **48 horas úteis** e processaremos a exclusão em até **15 dias corridos**, conforme exigido pela Lei Geral de Proteção de Dados (LGPD).

---

## Quais dados são excluídos

Quando você solicita exclusão, removemos **permanentemente**:

- Seu **identificador único anônimo (UID)** do Firebase Authentication.
- Seu **save de progresso** armazenado no Firestore (`users/{uid}`).
- Sua **entrada no ranking** (nome de perfil e progresso), se houver.
- A **vinculação com sua conta Google**, se houver.
- **Eventos de Analytics** vinculados ao seu UID (no Firebase, esses dados ficam disponíveis para nossa visualização agregada por até 14 meses, mas perdem qualquer vínculo com o seu UID após a exclusão).
- O **progresso salvo no aparelho**, quando a exclusão é feita pelo app.

---

## Quais dados são mantidos

Por obrigação legal ou operacional, **mantemos** após a exclusão:

- **Logs de transações de compra** (IAPs feitos via Google Play Billing) — pelo prazo legal de 5 anos para fins fiscais. Esses logs contêm apenas o ID da transação e o produto comprado, sem dados pessoais.
- **Dados de Analytics agregados e anonimizados** que não permitem identificação individual (ex: "X jogadores chegaram ao Tier 12 em maio/2026").

---

## Dados locais no seu dispositivo

Na exclusão pelo app, o progresso salvo no aparelho é apagado junto. Na exclusão por e-mail, os dados armazenados **localmente no seu celular** (banco de dados Hive, configurações de volume, modo noturno) são apagados quando você **desinstala o app** — basta desinstalar.

---

## Período adicional de armazenamento

Após a confirmação da exclusão:

- Os dados são removidos imediatamente da nossa base ativa.
- Ficam por até **30 dias adicionais em backups internos** automáticos do Google Firebase, depois dos quais são apagados de forma irreversível.

---

## Contato

Dúvidas sobre o processo:

**Daniel Filho**
E-mail: **danielfilho8@gmail.com**

Você também tem direito de contatar a **Autoridade Nacional de Proteção de Dados (ANPD)** caso entenda que seus direitos não foram respeitados:
<https://www.gov.br/anpd/pt-br>
