O Client já faz a gestão da autenticação, realizando descriptografia de challenge inclusive. Podemos trabalhar de duas formas:

## Connect AuthorizationCode

Este tipo de conexão é o mais comum

- Crie e conecte a instância

```csharp
var client = new PagSeguroClient(new ClientSettings
{
    Token = "<SEU_TOKEN>",
    ClientId = "<SEU_CLIENT_ID>",
    ClientSecret = "<SEU_CLIENT_SECRET>"
});

await client.ConnectAsync(new AuthorizationCodeWriteDto
{
    Code = "<CODIGO_REDIRECIONADO_URL>",
    RedirectUri = "<URL_REDIRECIONAMENTO>",
    Scope = ApiScopes.ReadAccounts //se omitido, utiliza todos os scopes
});
```

- Com o client conectado, agora é possível utilizar as APIs autenticadas

```csharp
var account = await client
    .ForAccount()
    .GetByIdAsync("accountId");
```

## Connect Challenge

O Challenge é usado apenas no fluxo de criação de certificados digitais.

- Crie a instância e solicite o challenge

```csharp
var client = new PagSeguroClient(new ClientSettings
{
    Token = "<SEU_TOKEN>",
    ClientId = "<SEU_CLIENT_ID>",
    ClientSecret = "<SEU_CLIENT_SECRET>",
    PrivateKey = "<SUA_PRIVATE_KEY>" // private key usada para descriptografar o challenge
});

await client.ConnectChallengeAsync();
```

- Com o client conectado, agora é possível criar certificados

```csharp
await client.ForCertificate().CreateAsync();
```
