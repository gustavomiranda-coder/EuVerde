# EuVerde

EuVerde é um marketplace sustentável onde pessoas e empresas anunciam itens que iriam virar lixo, mas que ainda podem ser reutilizados, reaproveitados ou reciclados. A ideia é transformar descarte em oportunidade e conectar quem tem algo sobrando com quem pode dar um novo destino.

## O que é o EuVerde

Um marketplace inspirado na lógica da OLX, mas 100% voltado para a **economia circular**. Aqui, qualquer item que ainda tenha utilidade pode ganhar outra chance. Móveis usados, eletrônicos para conserto, roupas, sobras de reforma, embalagens, sucata limpa e muito mais.

## Como funciona

### Cadastro simples
O usuário monta um perfil simples e diz o que está descartando ou buscando. Empresas, cooperativas e recicladores também podem criar perfis próprios para anunciar, coletar materiais ou oferecer serviços

### Criar anúncio
O usuário tira foto do item, faz uma descrição, escolhe a categoria sustentável e informa localização e disponibilidade.

### Filtros estilo OLX
Localização, categoria, estado do item e urgência.  
A visibilidade regional é gratuita para todos, garantindo que o usuário encontre opções perto de casa.

### Chat interno
Os usuários conversam direto pelo app. Combinam retirada, valores simbólicos, doações ou trocas.

### Sistema de trocas
O app não gira só em torno de compra e venda. É possível trocar itens e ganhar pontos por doações. Esses pontos podem virar benefícios no app.

## Modos especiais

### Cooperativas e recicladores
Perfis profissionais que podem buscar materiais específicos e receber alertas de novos anúncios próximos do interesse deles.

### Empresas
Podem anunciar excedentes, resíduos limpos ou materiais aproveitáveis. Também podem criar vitrines profissionais dentro do app.

## Monetização

### Anúncios profissionais
Restauradores, recicladoras e empresas pagam mensalidade para manter vitrines e ter recursos extras.

### Features premium
O usuário pode pagar para destacar anúncios, impulsionar visibilidade ou adicionar selo profissional.

### Parcerias sustentáveis
Prefeituras, ONGs e cooperativas podem pagar para ter presença oficial no app, integrar sistemas de coleta ou promover campanhas de reciclagem.

### Marketplace de serviços
Marceneiros, técnicos, costureiras e artesãos podem oferecer serviços de restauração e reaproveitamento. O app cobra comissão nas vendas.

## Tecnologias Utilizadas

- Java com Spring Boot  
- Microsserviços  
- MySQL  
- Redis  
- Kafka ou RabbitMQ  
- Docker  
- AWS (ECS ou EKS, RDS, CloudWatch, S3)  
- JWT e criptografia  
- GitHub Actions ou Jenkins  
- React ou Angular no frontend  

## Arquitetura do Sistema

**User Service**  
Gerencia cadastro, autenticação e perfis.

**Listing Service**  
Criação, edição e exibição de anúncios.

**Chat Service**  
Chat interno em tempo real.

**Search Service**  
Filtros avançados, busca inteligente e geolocalização.

**Trade Service**  
Sistema de trocas e pontuação.

**Business Service**  
Perfis profissionais e vitrines premium.

**Payment Service**  
Assinaturas, comissões e destaques.

**Notification Service**  
Alertas, lembretes e notificações personalizadas.
