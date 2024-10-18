#### **Descrição**
Workflow automatizado que envia um email de notificação aos administradores sobre novas inscrições em cursos, sem intervenção manual.

#### **O que faz**
O Workflow T21 é responsável por enviar um email automático para os administradores assim que uma nova inscrição é registrada no sistema. Ele utiliza um autoresponder configurado para personalizar a mensagem com as informações do cliente e do curso.

#### **Como é construído**
Este workflow é construído utilizando um BPM simples que começa com um gatilho de "Nova Inscrição". Após o evento de gatilho, um autoresponder previamente configurado envia o email para os destinatários especificados. O corpo do email é personalizado com variáveis dinâmicas.

**Componentes utilizados**:
- BPMN (Business Process Modeling Notation)
- Autoresponder com variáveis dinâmicas
- Gatilho de inscrição
- Emails automáticos (com moderação humana ativada)

#### **Por que**
O objetivo principal é manter os administradores informados sobre novas inscrições no sistema sem a necessidade de verificações manuais, agilizando a comunicação e aumentando a eficiência no acompanhamento das inscrições.

#### **Guia de configuração**
1. **Nome do Workflow**: T21 - Enviar email ao administrador sobre novas inscrições.
2. **Categoria**: Undefined.
3. **Gatilho**: Nova inscrição (a partir da data de criação do fluxo).
4. **Ação principal**: Enviar um email automático utilizando o autoresponder configurado.
5. **Autoresponder**: 
   - Remetente: ESSR - Info.
   - Assunto: Confirmation d’inscription - cours entreprise.
   - Destinatários: `essr-t21@essr.ch`.
   - BCC: `it-management+workflow-bcc+t21@essr.ch`.
   - Variáveis de personalização: Informações do cliente e do curso.
6. **Moderação humana**: Ativada para garantir que o conteúdo seja adequado antes do envio.
