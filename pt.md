---
layout: default
title: Política de Privacidade do PlayEven
lang: pt
---

[Italiano](index.md) · [English](en.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Deutsch](de.md)

# Política de Privacidade do PlayEven

*Última atualização: 13 de dezembro de 2026*

Esta política aplica-se ao aplicativo **PlayEven** para iPhone, incluindo o Widget da tela de início e a Atividade ao Vivo na tela bloqueada e na Dynamic Island.

## Em resumo

- O PlayEven não exige criação de conta e não possui servidores próprios do desenvolvedor: seus dados permanecem no seu dispositivo e no iCloud (CloudKit).
- Nenhum dado é enviado ao desenvolvedor: o PlayEven não exibe anúncios nem utiliza ferramentas de análise, perfilamento ou rastreamento.
- Os grupos compartilhados funcionam pelo compartilhamento do iCloud da Apple (CKShare): somente quem recebe o link de convite pode acessar o grupo.

## 1. Controlador de dados

Matteo Piccadaci, e-mail [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).

O tratamento está em conformidade com o Regulamento Geral sobre a Proteção de Dados da União Europeia (RGPD/GDPR, Regulamento UE 2016/679).

## 2. Dados armazenados no seu dispositivo

- **Grupos e jogadores:** nome do grupo, lista de jogadores, avaliações técnicas e nota geral (visíveis e editáveis no app somente para administradores do grupo), times gerados, restrições de duplas e preferências locais.
- **Partidas e presenças:** histórico de partidas, placares, artilheiros, gols contra, anotações, partidas agendadas (data, horário, formato e local opcional), respostas de presença (Vou, Talvez, Não) e nome visível dos participantes.
- **Partida ao vivo e Widget:** a partida em andamento no placar ao vivo permanece salva apenas no seu iPhone até o apito final e pode atualizar a Atividade ao Vivo local (`ActivityKit`). Um resumo da próxima partida (nome do grupo, data, local, contagem de presenças e sua eventual resposta) é compartilhado localmente no dispositivo entre o PlayEven e seu Widget por meio do App Group.
- **Lembretes locais:** se você ativar o lembrete de uma partida agendada, o PlayEven agenda uma notificação local no seu iPhone pelo iOS, sem passar por nenhum servidor.
- **Importação de capturas do WhatsApp:** se você importar uma captura dos votos de uma enquete do WhatsApp pelo seletor de fotos do sistema ou pela área de transferência, o reconhecimento de texto (Apple Vision) acontece inteiramente no seu iPhone sem conceder acesso à biblioteca de fotos; as capturas não são salvas nem enviadas para fora do dispositivo e eventuais associações nome-jogador ficam armazenadas apenas localmente.
- **Backups, exportações e compartilhamento:** os arquivos JSON exportados (elenco e histórico) e as imagens compartilhadas (campo tático, cartão de resultado) ficam sob seu controle total e chegam apenas às pessoas ou aplicativos que você escolher.

## 3. Sincronização e compartilhamento pelo iCloud (CloudKit)

O PlayEven utiliza exclusivamente a infraestrutura iCloud (CloudKit) da Apple para sincronizar e compartilhar grupos:

- **Banco privado do criador:** quando você cria um grupo, os dados são salvos no banco de dados privado do iCloud da sua Conta Apple.
- **Compartilhamento por link (CKShare):** para convidar outras pessoas, o PlayEven gera um link de compartilhamento do iCloud com permissão de leitura e gravação. Quem abre esse link entra no grupo pelo banco compartilhado do iCloud da Apple e pode visualizar e atualizar jogadores, partidas, presenças e seu próprio nome visível. No app, a visualização e a edição das avaliações dos jogadores e das configurações do grupo permanecem restritas ao criador e aos administradores designados.
- **Notificações silenciosas:** o Apple CloudKit usa notificações push silenciosas em segundo plano apenas para avisar os dispositivos quando um grupo é atualizado.
- **Sem acesso do desenvolvedor:** os dados são mantidos pela Apple conforme os termos e a política de privacidade do iCloud. O desenvolvedor do PlayEven não tem acesso aos seus grupos nem pode lê-los.

## 4. Dados que saem do dispositivo

Apenas os dados do grupo sincronizados pelo iCloud (CloudKit) descritos na seção 3, na sua conta Apple e compartilhados exclusivamente com quem possui o link do grupo. O PlayEven nunca envia dados para servidores do desenvolvedor nem para terceiros.

## 5. Sem anúncios nem rastreamento

O PlayEven não exibe anúncios, não inclui bibliotecas de terceiros de análise, telemetria ou perfilamento e não rastreia você entre aplicativos e sites.

## 6. Controle, retenção e exclusão

- **Criador do grupo:** você pode remover qualquer participante a qualquer momento (revogando imediatamente o acesso ao grupo compartilhado) ou excluir o grupo para todos diretamente pelo app.
- **Participantes:** você pode sair de um grupo a qualquer momento nas configurações do grupo, removendo-o imediatamente do seu dispositivo.
- **Desinstalação e iCloud:** desinstalar o PlayEven apaga os dados locais do dispositivo; grupos salvos no seu banco privado do iCloud também podem ser gerenciados ou excluídos nos Ajustes do iPhone, na seção iCloud.
- **Suporte:** como o PlayEven não armazena dados em servidores próprios, para qualquer dúvida sobre seus dados escreva para [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com): respondemos em até 30 dias, sem custo.

## 7. Seus direitos (RGPD)

Nos termos dos artigos 15 a 22 do RGPD, você tem direito de acesso, retificação, exclusão e portabilidade dos seus dados: administradores podem exportar elenco e partidas em formato aberto JSON, e os dados no iCloud permanecem sempre sob controle da sua Conta Apple. Você também pode apresentar reclamação à autoridade de proteção de dados do seu país ou à autoridade italiana ([www.garanteprivacy.it](https://www.garanteprivacy.it)).

## 8. Alterações

Se esta política for alterada, a versão atualizada ficará disponível diretamente no app (Configurações do grupo › Informações › Política de Privacidade) com a nova data de atualização.

## Contato

Para dúvidas, relatos ou sugestões sobre o PlayEven, escreva para [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).
