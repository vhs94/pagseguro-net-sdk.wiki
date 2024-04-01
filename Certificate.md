
Operações diponíveis em `client.ForCertificate()`

### Criar Certificado

```csharp
//necessário connectChallenge primeiro
await Client.ConnectChallengeAsync();

// com client conectado, agora é possivel criar certificado
CertificateReadDto result = await Client
    .ForCertificate()
    .CreateAsync();

```
