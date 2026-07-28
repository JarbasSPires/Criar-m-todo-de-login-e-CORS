# Criar método de login e CORS

Continuação da Web API **Exo.WebApi** (.NET 6, ASP.NET Core + Entity Framework Core + SQL Server). Nesta etapa foi implementado o **login com token JWT** e liberado o **CORS**, protegendo as operações de atualizar e excluir usuário com `[Authorize]`.

## O que mudou

- **`UsuariosController.cs`**: o antigo método `Cadastrar` (POST) foi comentado (conforme o tutorial) e substituído por um novo método `Post`, que agora funciona como **login**: recebe `email`/`senha`, valida via `UsuarioRepository.Login`, e retorna um token JWT (válido por 30 minutos) caso as credenciais estejam corretas.
- **`[Authorize]`** foi adicionado nos métodos `Atualizar` (PUT) e `Deletar` (DELETE) de usuários — só é possível chamá-los apresentando um token JWT válido.
- **`Program.cs`**: registra a autenticação JWT Bearer (mesma chave/issuer/audience usados na geração do token), habilita `UseAuthentication`/`UseAuthorization`, adiciona Swagger (conforme o material) e uma política de **CORS**.

## Endpoints

| Recurso  | Verbo  | Rota                 | Autenticação | Status de sucesso |
|----------|--------|----------------------|--------------|--------------------|
| Projetos | GET/POST/PUT/DELETE | `/api/projetos[...]` | Não | (igual às atividades anteriores) |
| Usuarios | GET    | `/api/usuarios`      | Não | 200 |
| Usuarios | GET    | `/api/usuarios/{id}` | Não | 200 (ou 404) |
| **Usuarios (login)** | **POST** | **`/api/usuarios`** | **Não** | **200 + `{ "token": "..." }`** (ou 404 se credenciais inválidas) |
| Usuarios | PUT    | `/api/usuarios/{id}` | **Sim (Bearer token)** | 204 (ou 401 sem token) |
| Usuarios | DELETE | `/api/usuarios/{id}` | **Sim (Bearer token)** | 204 (ou 401 sem token) |

## 1. Banco de dados e string de conexão

Igual às atividades anteriores: execute `cria-db.sql` no SSMS (se ainda não tiver o banco `ExoApi`) e ajuste a string de conexão em `Contexts/ExoContext.cs`, se necessário.

## 2. Rodar o projeto

```bash
cd Exo.WebApi
dotnet restore
dotnet build
dotnet run
```

## 3. Testar no Insomnia

Importe `insomnia_collection.json` (**Create > Import from File**). A pasta **Usuarios** agora tem uma requisição **"0 - Login / Gerar token"** no topo.

### Roteiro de teste (igual ao material da atividade)

1. **Sem token**: tente **Atualizar Usuario** ou **Deletar Usuario** (ambas marcadas `[requer token]`) — o resultado deve ser `401 Unauthorized`, pois têm `[Authorize]`.
2. **Login**: rode **"0 - Login / Gerar token"** com o corpo:
   ```json
   { "email": "email@sp.br", "senha": "1234" }
   ```
   A resposta traz `{ "token": "..." }`. Copie apenas o valor do token.
3. Cole o token na variável de ambiente `token` (no Insomnia: Environment > `token`). As requisições **Atualizar Usuario** e **Deletar Usuario** já estão configuradas para usar `Bearer {{ _.token }}` automaticamente.
4. Rode **Atualizar Usuario** (`PUT /api/usuarios/2`) com o corpo:
   ```json
   { "email": "email@sp.br", "senha": "aaaaa1234" }
   ```
   Agora deve retornar `204 No Content`.
5. Rode **Deletar Usuario** (`DELETE /api/usuarios/2`) — também deve retornar `204 No Content` com o token.
6. Confirme com **Listar Usuarios** que a alteração/remoção ocorreu.

## Ajustes em relação ao material original

- O PDF apresenta o novo método `Post` (login) **sem** o atributo `[HttpPost]`. Sem essa anotação o endpoint fica inacessível (ação sem rota), então adicionei `[HttpPost]` de volta — mantendo a mesma rota `POST /api/usuarios` que antes era do `Cadastrar`.
- O título da atividade menciona **CORS**, mas o corpo do PDF não traz o código correspondente. Adicionei uma política de CORS padrão (`AllowAnyOrigin/AllowAnyMethod/AllowAnyHeader`) em `Program.cs`, útil para liberar o consumo da API por um front-end em outra porta/origem (ex.: a aplicação Angular das atividades anteriores). **Para produção, recomenda-se restringir `AllowAnyOrigin` às origens conhecidas.**

## Observação sobre este ambiente

Assim como nas atividades anteriores, este código foi escrito e revisado manualmente — sem SQL Server e sem o .NET SDK disponíveis no ambiente onde foi gerado. Recomendo rodar `dotnet build`/`dotnet run` localmente, com o banco `ExoApi` criado, e seguir o roteiro acima no Insomnia antes da entrega.
