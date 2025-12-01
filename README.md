# EuVerde
Marketplace sustentável em microsserviços com Java Spring Boot e MySQL. O EuVerde conecta pessoas e empresas para reutilizar materiais, com matching inteligente, chat, gamificação e arquitetura focada em escalabilidade, resiliência, mensageria, CI/CD e deploy em AWS.
# EuVerde

**EuVerde** é um marketplace sustentável onde pessoas e empresas anunciam itens que iriam virar lixo, mas que ainda podem ser reutilizados, reaproveitados ou reciclados.  
A proposta é simples: transformar descarte em oportunidade e aproximar quem tem algo sobrando de quem pode dar um novo destino.

---

## O que é o EuVerde

Um marketplace inspirado na dinâmica da OLX, mas 100% voltado para a **economia circular**.  
Aqui, qualquer coisa que ainda tenha vida útil encontra um novo caminho: móveis usados, eletrônicos para conserto, roupas, restos de reforma, embalagens, sucata limpa e muito mais.

---

## Como funciona

### Cadastro simples
- O usuário cria um perfil rápido.  
- Informa o que costuma descartar ou o que procura.  
- Perfis especiais para cooperativas, recicladores e empresas.

### Criar anúncio
- Tira foto do item.  
- Descreve o estado.  
- Escolhe uma categoria sustentável.  
- Informa localização e disponibilidade.  

### Filtros estilo OLX
- Localização  
- Categoria  
- Condição do item  
- Urgência  
- O app mostra quem está mais perto, reduzindo transporte desnecessário.

### Chat interno
- Mensagens diretas entre usuários.  
- Combinam retirada, trocas, doações ou até valores simbólicos.

### Sistema de trocas
- Não precisa ser só compra e venda.  
- Itens podem ser trocados diretamente.  
- Doações viram pontos acumulados que podem gerar benefícios.

---

## Modos especiais

### Cooperativas e recicladores
- Perfil profissional.  
- Podem buscar materiais específicos (ex.: PET limpa, vidro, papelão, sucata).  
- Recebem alertas quando alguém perto anuncia algo relevante.

### Empresas
- Podem anunciar excedentes, resíduos limpos ou materiais reaproveitáveis.  
- Podem criar vitrines profissionais para apresentar seus materiais e oportunidades.

---

## Monetização

O EuVerde não é só sustentável ambientalmente, mas também financeiramente.  
As principais fontes de receita são:

### Anúncios profissionais
- Restauradores, recicladoras e empresas pagam mensalidade.  
- Ganhando **vitrines** e destaque dentro do app.

### Features premium
- Destaques de anúncios.  
- Impulsionamento nos resultados de busca.  
- Visibilidade regional.

### Parcerias sustentáveis
- Prefeituras, ONGs e cooperativas podem pagar por:  
  - presença oficial  
  - integração com sistemas públicos de coleta  
  - campanhas locais de reciclagem

### Marketplace de serviços
- Técnicos, marceneiros, costureiras e artesãos podem vender serviços relacionados a reaproveitamento.  
- O app cobra uma comissão.

---

## Tecnologias Utilizadas

- **Backend:** Java + Spring Boot (Microsserviços)  
- **Banco de Dados:** MySQL  
- **Cache:** Redis  
- **Mensageria:** Kafka / RabbitMQ  
- **Containerização:** Docker  
- **Cloud:** AWS (ECS/EKS, RDS, CloudWatch)  
- **Segurança:** JWT, criptografia de dados sensíveis  
- **CI/CD:** GitHub Actions / Jenkins  
- **Frontend (opcional):** React ou Angular  
- **Armazenamento de imagens:** AWS S3  

---

## Arquitetura do Sistema

1. **User Service**  
   Gerencia cadastro, autenticação, perfis simples e profissionais.

2. **Listing Service**  
   Criação, edição e gerenciamento de anúncios.

3. **Chat Service**  
   Mensagens internas em tempo real.

4. **Search Service**  
   Filtros, busca inteligente, geolocalização e ranking de resultados.

5. **Trade Service**  
   Sistema de trocas, pontuação e benefícios.

6. **Business Service**  
   Perfis profissionais, assinatura de vitrines e recursos premium.

7. **Payment Service**  
   Pagamentos, mensalidades, comissões e destaques.

8. **Notification Service**  
   Push notifications, alertas de novos anúncios e mensagens.

---

## Como Rodar Localmente

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/eu-verde.git
cd eu-verde

# Sobe a stack com Docker
docker-compose up --build
