# NailControl — Cronos Afiações

Painel web de gestão operacional (CRM de clientes, agendamentos de coleta/entrega e fluxo financeiro) da **Cronos Afiações**, conectado ao projeto Firebase **`nailcontrol-21607`**.

## Segurança e Arquitetura

- **Autenticação obrigatória (`Firebase Authentication`):** o acesso ao painel exige login por E-mail/Senha (`firebase-auth-compat.js`) com sessão persistente local.
- **Zero dados pessoais no Git:** nenhum nome, telefone, endereço ou registro financeiro de clientes fica armazenado neste repositório — todos os dados residem exclusivamente no **Firebase Realtime Database** (`nailcontrol-21607`) protegido por regras de acesso (`auth != null`).
- **Fluxo financeiro real (Entrega):** a receita automática de serviço em `concluirAgendamento()` e o indicador *A Receber* consideram exclusivamente agendamentos de **`entrega`** (alinhado ao recebimento real no ato da devolução das peças).
- **Origem do Cliente (opcional):** o cadastro de cliente inclui o campo `Origem` (`Meta Ads`, `Recorrente`, `Indicação`, `Instagram`, `Rua`, `Outro`) para cruzar com o CFO e medir o CAC real por canal.

## Observações

- A antiga página pública `agendar.html` foi removida intencionalmente por não estar mais em uso.
- Após validar o login no painel e a autenticação dos agentes, as regras do Realtime Database em `nailcontrol-21607` devem exigir `auth != null`, bloqueando automaticamente o repositório legado sem login.
