
Operações diponíveis em `client.ForApplication()`

### Criar Public Key

```csharp
PublicKeyReadDto result = await Client
    .ForPublicKey()
    .CreateAsync();

```

### Update Public Key

```csharp
PublicKeyReadDto result = await Client
    .ForPublicKey()
    .UpdateAsync();

```

### Consulta Public Key

```csharp
PublicKeyReadDto result = await Client
    .ForPublicKey()
    .GetAsync();

```
