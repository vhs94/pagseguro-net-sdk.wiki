
Operações diponíveis em `client.ForApplication()`

### Criar Application

```csharp

ApplicationReadDto result = await Client
    .ForApplication()
    .CreateAsync(new ApplicationWriteDto()); //preencher objeto

```

### Consultar Application por ID

```csharp
ApplicationReadDto result = await Client
    .ForApplication()
    .GetByClientIdAsync("client-id");

```
