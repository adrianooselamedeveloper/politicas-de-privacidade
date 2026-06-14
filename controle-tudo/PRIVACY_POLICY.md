# Política de Privacidade — Controle Tudo

**Última atualização:** 13 de junho de 2026

Esta Política de Privacidade descreve como o aplicativo **Controle Tudo** ("Aplicativo"), desenvolvido por **Softal** ("nós", "nosso"), coleta, utiliza, armazena e protege as informações dos usuários. Ao instalar ou utilizar o Aplicativo, você concorda com os termos descritos neste documento.

---

## 1. Sobre o Aplicativo

O Controle Tudo é um aplicativo mobile destinado a consultoras de cosméticos (Natura, Avon, O Boticário, Eudora e similares) para gerenciamento digital de pedidos, clientes, estoque, contas a receber (fiado) e fluxo de caixa. O Aplicativo funciona **primariamente offline**, armazenando todos os dados diretamente no dispositivo do usuário.

---

## 2. Dados Coletados

### 2.1 Dados fornecidos pelo usuário

O Aplicativo coleta e armazena localmente no dispositivo as seguintes informações:

| Categoria | Exemplos |
|---|---|
| **Perfil da consultora** | Nome, e-mail, telefone |
| **Clientes** | Nome, telefone, endereço, observações |
| **Pedidos** | Produtos, quantidades, valores, datas, status de pagamento |
| **Estoque** | Marcas, categorias, produtos cadastrados |
| **Fiado / Contas a receber** | Saldos devedores por cliente |
| **Fluxo de caixa** | Entradas e saídas registradas manualmente |

### 2.2 Dados gerados automaticamente

- **PIN de acesso:** armazenado localmente em formato criptografado (SHA-256 com salt) via `flutter_secure_storage`. Nunca transmitido.
- **Identificadores internos:** IDs únicos (UUID v4) gerados localmente para controle dos registros. Não vinculados à identidade do usuário fora do dispositivo.
- **Datas e horários:** registrados automaticamente em operações de criação e atualização de registros.

### 2.3 Dados de compras no aplicativo

Caso você realize compras de funcionalidades premium dentro do Aplicativo, as transações são processadas diretamente pela **Google Play Store**. O Aplicativo utiliza o SDK **RevenueCat (purchases_flutter)** para verificar o status das assinaturas. Nesse contexto, o RevenueCat pode receber:

- Identificador anônimo de usuário gerado pelo SDK
- Status e histórico de assinaturas/compras

Consulte a política de privacidade do RevenueCat em: https://www.revenuecat.com/privacy

### 2.4 O que NÃO coletamos

- Não coletamos dados de localização (GPS)
- Não acessamos câmera, microfone ou galeria de fotos
- Não coletamos dados de navegação ou comportamento de uso para fins analíticos ou publicitários
- Não compartilhamos dados com redes de publicidade
- Não realizamos sincronização automática com servidores externos (os dados ficam no dispositivo)

---

## 3. Finalidade do Uso dos Dados

Os dados coletados são utilizados exclusivamente para:

- Permitir o funcionamento das funcionalidades do Aplicativo (gestão de pedidos, clientes, estoque, fiado e caixa)
- Autenticar o acesso via PIN local
- Verificar o status de assinaturas premium (via RevenueCat)
- Enviar notificações locais de lembrete (quando autorizadas pelo usuário)

Os dados **não são utilizados** para fins de marketing, publicidade ou análise de comportamento.

---

## 4. Armazenamento e Segurança dos Dados

### 4.1 Armazenamento local

Todos os dados são armazenados no banco de dados SQLite do próprio dispositivo, acessível apenas pelo Aplicativo. O PIN de acesso é protegido pelo sistema de armazenamento seguro do sistema operacional (`flutter_secure_storage`, que utiliza Android Keystore no Android).

### 4.2 Sem transmissão para servidores

O Aplicativo **não transmite dados pessoais para servidores externos** da Softal. A única exceção é a verificação de assinaturas, descrita na seção 2.3.

### 4.3 Medidas de segurança

- Autenticação por PIN com hash SHA-256 e salt
- Armazenamento seguro de credenciais via Android Keystore
- Acesso ao banco de dados restrito ao escopo do Aplicativo pelo sistema operacional Android

### 4.4 Responsabilidade do usuário

Como os dados ficam no dispositivo, a segurança física do aparelho é responsabilidade do usuário. Recomendamos:

- Manter o dispositivo com bloqueio de tela ativo
- Não compartilhar o PIN do Aplicativo
- Realizar backups regulares do dispositivo

---

## 5. Compartilhamento de Dados

**Não vendemos, alugamos nem compartilhamos dados pessoais dos usuários com terceiros**, exceto:

- **RevenueCat:** para verificação de compras, conforme descrito na seção 2.3
- **Google Play:** as compras realizadas seguem a política de privacidade do Google: https://policies.google.com/privacy
- **Obrigação legal:** quando exigido por lei, ordem judicial ou autoridade competente

---

## 6. Notificações

O Aplicativo pode solicitar permissão para enviar **notificações locais** (ex.: lembretes de cobrança de fiado). Essas notificações são geradas e exibidas localmente no dispositivo, sem comunicação com servidores externos. Você pode desativar as notificações a qualquer momento nas configurações do seu dispositivo.

---

## 7. Direitos do Usuário

De acordo com a **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)**, você tem o direito de:

- **Acessar** os dados armazenados (todos visíveis dentro do próprio Aplicativo)
- **Corrigir** dados incompletos, inexatos ou desatualizados (via edição no Aplicativo)
- **Excluir** seus dados (disponível nas configurações do Aplicativo ou desinstalando o Aplicativo)
- **Portabilidade** dos dados (exportação futura prevista em versões próximas)
- **Revogar o consentimento** a qualquer momento, desinstalando o Aplicativo

Para exercer direitos que não possam ser realizados dentro do Aplicativo, entre em contato pelo e-mail abaixo.

---

## 8. Dados de Menores

O Aplicativo é destinado exclusivamente a maiores de 18 anos em exercício de atividade profissional como consultoras de vendas diretas. **Não coletamos conscientemente dados de menores de 18 anos.** Se tomarmos conhecimento de que dados de um menor foram inseridos, iremos orientar a exclusão imediata.

---

## 9. Retenção dos Dados

Os dados permanecem armazenados no dispositivo enquanto o Aplicativo estiver instalado. A desinstalação do Aplicativo remove o banco de dados local e todos os registros associados. Não mantemos cópias dos dados em servidores próprios.

---

## 10. Alterações nesta Política

Podemos atualizar esta Política de Privacidade periodicamente. Alterações relevantes serão comunicadas por meio de aviso dentro do Aplicativo. A data de "última atualização" no topo deste documento sempre indicará a versão vigente. O uso continuado do Aplicativo após a publicação de alterações implica aceitação das novas condições.

---

## 11. Conformidade com as Políticas do Google Play

Este Aplicativo foi desenvolvido em conformidade com as **Políticas do Programa para Desenvolvedores do Google Play**, incluindo:

- [Política de dados do usuário](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Política de permissões](https://support.google.com/googleplay/android-developer/answer/9888170)
- [Política de compras no aplicativo](https://support.google.com/googleplay/android-developer/answer/9858738)
- [Diretrizes para a família](https://support.google.com/googleplay/android-developer/answer/9893335) (não aplicável — app para adultos)

---

## 12. Contato

Para dúvidas, solicitações ou reclamações relacionadas a esta Política de Privacidade:

**Softal**
E-mail: adrianooselame@gmail.com

Você também pode registrar reclamações junto à **Autoridade Nacional de Proteção de Dados (ANPD)**: https://www.gov.br/anpd

---

*Este documento constitui a Política de Privacidade oficial do aplicativo Controle Tudo e deve ser publicado em URL pública e permanente para cadastro na Google Play Console.*
