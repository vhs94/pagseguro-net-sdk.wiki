
Operações diponíveis em `client.ForAcount()`

### Criar conta

```csharp
CreatedAccountDto result = await client
    .ForAccount()
    .CreateAsync(new AccountWriteDto()); //preencher objeto

```

### Consultar conta por ID

```csharp
AccountReadDto result = await client
    .ForAccount()
    .GetByIdAsync("account-id");

```
