# Bot de moderação para grupos do WhatsApp

Bot em TypeScript usando `whatsapp-web.js`.

## Regras implementadas

- Remove e bane membros comuns que enviarem links.
- Remove a nova publicação do mesmo membro se ele publicar novamente antes de 2 horas.
- Envia boas-vindas quando um membro entra.
- Administradores do grupo ficam isentos da moderação automática.
- O intervalo e a mensagem de boas-vindas são configuráveis por variáveis de ambiente.

## Como executar

1. Instale Node.js 20+.
2. Execute `npm install`.
3. Copie `.env.example` para `.env` e ajuste as opções.
4. Execute `npm run dev` na primeira execução.
5. Leia o QR code no WhatsApp em **Configurações > Aparelhos conectados**.
6. Torne o número do bot administrador do grupo.

Em produção, use `npm run build` e depois `npm start`. A sessão fica em `.wwebjs_auth/` e o estado do limite fica em `data/state.json`.

O endpoint `GET /health` pode ser usado pelo monitoramento.
