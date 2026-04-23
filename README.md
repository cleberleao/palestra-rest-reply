# palestra-rest-reply


Perfeito 👍  
Abaixo está **um prompt completo, claro e bem estruturado** que você pode usar para pedir a outra IA (ou a mesma) gerar a **API REST em Python 3.14 com Django Rest Framework**, atendendo todos os requisitos que você descreveu.

***

## ✅ Prompt sugerido

> **Contexto:**  
> Você é um desenvolvedor especialista em **Python 3.14**, **Django**, **Django Rest Framework**, **OAuth2**, **JWT**, **Docker/Podman**, **PostgreSQL** e **boas práticas de APIs REST**.
>
> **Objetivo:**  
> Crie uma **API REST para um marketplace de venda de produtos na internet**, seguindo padrões profissionais de arquitetura, segurança e documentação.
>
> ***
>
> **Requisitos técnicos obrigatórios:**
>
> 1.  **Stack principal**
>     *   Python **3.14**
>     *   Django
>     *   Django Rest Framework (DRF)
>     *   Banco de dados **PostgreSQL**
> 2.  **Autenticação e segurança**
>     *   Implementar **OAuth2**
>     *   Utilizar **JWT (JSON Web Token)**
>     *   Tokens devem ser **versionados**, usando o prefixo **v1**  
>         Exemplo: `Authorization: Bearer v1.<token>`
>     *   Proteger todos os endpoints sensíveis com autenticação
> 3.  **Usuários**
>     *   Sistema de **registro e login**
>     *   Dois tipos de usuários:
>         *   **Usuário comprador**
>         *   **Usuário vendedor**
>     *   Controle de permissões baseado no tipo de usuário
>     *   Endpoint separado para:
>         *   Registro de compradores
>         *   Registro de vendedores
> 4.  **Marketplace**
>     *   Página/endpoint inicial listando os produtos disponíveis
>     *   Produtos criados apenas por usuários vendedores
>     *   Cada produto deve conter:
>         *   Nome
>         *   Descrição
>         *   Preço
>         *   Quantidade em estoque
>         *   Vendedor responsável
> 5.  **Carrinho de compras**
>     *   Usuário logado pode:
>         *   Adicionar produtos ao carrinho
>         *   Remover produtos do carrinho
>         *   Visualizar carrinho
>         *   Finalizar compra
>     *   Usuário **não logado**:
>         *   Pode visualizar produtos
>         *   Ao tentar comprar, deve ser **obrigado a autenticar**
> 6.  **Versionamento da API**
>     *   Todos os endpoints devem estar sob:
>             /api/v1/
> 7.  **Documentação**
>     *   Integrar **Swagger (OpenAPI)**
>     *   Integrar **Redoc**
>     *   Documentação acessível via endpoints, por exemplo:
>         *   `/api/docs/swagger/`
>         *   `/api/docs/redoc/`
> 8.  **Containerização**
>     *   Criar um **Dockerfile** compatível com **Podman**
>     *   Criar configuração para rodar:
>         *   API Django
>         *   Banco de dados PostgreSQL
>     *   Preferencialmente usando:
>         *   `docker-compose.yml` (compatível com Podman)
>     *   Variáveis de ambiente para:
>         *   Banco de dados
>         *   Chave secreta
>         *   Configurações de JWT
> 9.  **Boas práticas**
>     *   Separação clara de responsabilidades (apps, services, serializers, views)
>     *   Uso de serializers do DRF
>     *   Uso de viewsets quando aplicável
>     *   Código organizado, comentado e pronto para produção
>
> ***
>
> **Entrega esperada:**
>
> *   Estrutura completa do projeto
> *   Principais arquivos de código (models, serializers, views, urls, settings)
> *   Configuração de autenticação OAuth2 + JWT
> *   Configuração do Swagger e Redoc
> *   Dockerfile
> *   Arquivos de configuração para subir a API e o PostgreSQL no Podman
> *   Exemplos de requisições (login, cadastro, listagem de produtos, carrinho)
>
> Gere a solução de forma clara, organizada e seguindo padrões profissionais.
