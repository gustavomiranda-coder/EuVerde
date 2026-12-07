<div align="center">

# 🌱 EuVerde

**Transformando descarte em oportunidade através da economia circular.**

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-2ea44f?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-React_%7C_Angular-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Cloud](https://img.shields.io/badge/AWS-Microservices-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

</div>

---

## 📋 Sobre o Projeto

**EuVerde** é um marketplace sustentável onde pessoas e empresas anunciam itens que iriam virar lixo, mas que ainda podem ser reutilizados, reaproveitados ou reciclados. Inspirado na lógica da OLX, mas totalmente focado na economia circular, o projeto conecta quem tem algo sobrando com quem pode dar um novo destino.

**O que pode ser anunciado:** móveis usados, eletrônicos para conserto, roupas, sobras de reforma, embalagens, sucata limpa e muito mais.

> *"Transforme o que você não usa mais em oportunidades para você e para o planeta. O que você não precisa pode ser o que outra pessoa precisa. Participe da economia circular. Doe, troque, recicle e conecte-se com outras pessoas interessadas em aproveitar melhor o que já existe. Reaproveite seus itens de forma consciente e faça a diferença onde você vive."*

---

## 👥 Público-Alvo

* 🌿 **Cidadãos conscientes:** querem se desfazer de objetos sem gerar lixo, economizar e contribuir para o planeta.
* 🎨 **Pequenos negócios e artesãos:** transformam resíduos em produtos novos ("lixo em luxo") e buscam clientes ou materiais para seus trabalhos.
* ♻️ **Cooperativas e recicladores:** precisam de acesso a materiais específicos para reaproveitamento ou revenda.
* 🏢 **Empresas com excedentes:** querem descartar resíduos de forma sustentável e gerar visibilidade positiva.

---

## ⚙️ Funcionalidades Principais

* **Cadastro simples:** Criação rápida de perfil informando o que descarta ou procura, com suporte a perfis especiais para empresas, cooperativas e recicladores.
* **Criação de anúncios:** Upload de foto, descrição, categoria sustentável, localização e disponibilidade.
* **Filtros estilo OLX:** Busca por localização, categoria, estado do item e urgência, com visibilidade regional gratuita.
* **Chat interno:** Comunicação direta pelo app para combinar retirada, valores simbólicos, doações ou trocas.
* **Sistema de trocas e pontos:** Troca de itens e acúmulo de pontos por doações que viram benefícios dentro da plataforma.

### ⭐ Modos Especiais

* **Cooperativas e recicladores:** Busca por materiais específicos e alertas de novos anúncios próximos.
* **Empresas:** Anúncio de excedentes ou resíduos limpos e criação de vitrines profissionais.

---

## 💰 Modelo de Monetização

| Modelo | Descrição |
| :--- | :--- |
| **Anúncios profissionais** | Mensalidade para restauradores, recicladoras e empresas manterem vitrines e recursos extras. |
| **Features premium** | Pagamento avulso para destacar anúncios, impulsionar visibilidade ou adicionar selo profissional. |
| **Parcerias sustentáveis** | Planos oficiais para prefeituras, ONGs e cooperativas integrarem coletas e campanhas. |
| **Marketplace de serviços** | Comissão sobre serviços de restauração oferecidos por marceneiros, técnicos, costureiras e artesãos. |

---

## 💻 Stack Tecnológica

* **Backend:** Java com Spring Boot (Arquitetura de Microsserviços)
* **Frontend:** React ou Angular
* **Banco de Dados & Cache:** MySQL, Redis
* **Mensageria:** Apache Kafka ou RabbitMQ
* **Infraestrutura & Cloud:** Docker, AWS (ECS ou EKS, RDS, CloudWatch, S3)
* **Segurança & CI/CD:** JWT, Criptografia, GitHub Actions ou Jenkins

---

## 🏗️ Arquitetura de Microsserviços

| Serviço | Responsabilidade |
| :--- | :--- |
| `user-service` | Gerencia cadastro, autenticação e perfis. |
| `listing-service` | Criação, edição e exibição de anúncios. |
| `chat-service` | Chat interno em tempo real. |
| `search-service` | Filtros avançados, busca inteligente e geolocalização. |
| `trade-service` | Sistema de trocas e pontuação. |
| `business-service` | Perfis profissionais e vitrines premium. |
| `payment-service` | Assinaturas, comissões e destaques. |
| `notification-service` | Alertas, lembretes e notificações personalizadas. |
---

## 🚧 Status
Em desenvolvimento

O projeto encontra-se em fase de construção e validação do MVP.
