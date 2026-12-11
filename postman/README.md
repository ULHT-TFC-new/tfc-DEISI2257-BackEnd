# Testar a API com o Postman

A coleção `DEISI2257_API.postman_collection.json` tem os pedidos para testar a API do backend de forma isolada, sem o frontend. Cada pedido tem testes automáticos (estado 200, resposta em JSON e o conteúdo esperado).

1. Arrancar o backend e a base de dados: `docker compose up` (na raiz do repositório).
2. Carregar os dados de demonstração: `docker compose exec backend python manage.py carregar_demo`.
3. No Postman: **Import** → escolher o ficheiro `DEISI2257_API.postman_collection.json`.
4. A variável da coleção `base_url` aponta para `http://localhost:8000`; mudar se o backend estiver noutro endereço.
5. Correr a coleção (**Run collection**): os 10 pedidos devem passar nos 33 testes.

| Pasta | Pedidos |
|---|---|
| 1. Estado do backend | `GET /api/estado/` (backend e ligação ao PostgreSQL), `GET /api/` (recursos disponíveis) |
| 2. Configuração (MP-01) | `GET /api/cursos/`, `GET /api/cursos/{id}/` |
| 3. Propostas (MP-02, UC-02.5) | `GET /api/propostas/` e os filtros `tecnologia`, `curso`, `orientador` e `pesquisa`; `GET /api/propostas/{id}/` |

Também se pode correr na linha de comandos, com o Newman: `npx newman run postman/DEISI2257_API.postman_collection.json`.
