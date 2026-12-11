# 🍔 Bot Guloso Rankeador

Projeto inicial em Node.js para WhatsApp Cloud API oficial.

## O que já vem pronto
- Webhook GET para verificação da Meta.
- Webhook POST para receber mensagens.
- Comandos `!ajuda`, `!rank`, `!top`, `!votar` e `!regras`.
- Resposta a envio de imagem/vídeo sem armazenar a mídia.
- Ranking de demonstração em memória.

## Limitação importante sobre grupos
Este projeto usa a WhatsApp Cloud API oficial. Ela não funciona como um WhatsApp pessoal conectado por QR code e não pode ser adicionada livremente a qualquer grupo pessoal existente. O recurso oficial de grupos tem disponibilidade e requisitos próprios da Meta. Este código, na configuração básica, responde a conversas individuais suportadas pela API; não promete funcionar em um grupo comum.

## Publicar no Railway
1. Extraia o ZIP.
2. Envie a pasta para um repositório GitHub privado.
3. No Railway, escolha **New Project → Deploy from GitHub Repo**.
4. Selecione o repositório. O Railway detecta Node.js e executa `npm start`.
5. Em **Variables**, crie as variáveis listadas em `.env.example`.
6. Configure no painel Meta Developers o webhook:
   `https://SEU-DOMINIO-RAILWAY/webhook`
   com o mesmo `VERIFY_TOKEN`.
7. Assine o evento `messages` no produto WhatsApp.

## Variáveis necessárias
- `VERIFY_TOKEN`: segredo escolhido por você para validar o webhook.
- `WHATSAPP_TOKEN`: token de acesso da Meta.
- `PHONE_NUMBER_ID`: ID do número de WhatsApp Business.
- `GRAPH_API_VERSION`: versão Graph API ativa indicada no painel Meta (ex.: `vXX.X` deve ser substituído pela versão atual).

**Nunca compartilhe tokens, QR codes ou senhas.** Não coloque `.env` no GitHub.

## Observações
- O ranking fica apenas na memória do processo; pode zerar ao reiniciar ou redeployar. Para uso contínuo, adicione um banco persistente.
- O código não faz reconhecimento facial, não dá nota à aparência e não guarda fotos ou vídeos.
- Use apenas conteúdo enviado com consentimento dos participantes.
- A API pode exigir configuração e revisão da empresa/conta pela Meta.
