As Exceptions lançadas podem ser de dois tipos:

## Validation Exception

Ocorrem antes da request ser enviada ao PagSeguro. São Elas:

| Exception  |  Causa |
|---|---|
| ClientNotConnectedException |  Client não conectado. Tente chamar o **_.ConnectAsync()_** |
| ClientNotConnectedWithChallengeException | Client não conectado por challenge. Tente chamar o **_.ConnectChallengeAsync()_**   |
| MissingClientApplicationException |  faltando clientId e/ou clientSecret, informar ao criar o client ou chamar o método **_ConfigureClientApplication()_** |

## HTTP Exception

Ocorrem depois que a request é feita ao PagSeguro. Estão mapeadas:

| Exception  |  Causa |
|---|---|
| BadRequestException | Ver property **.Response** |
| ConflictException | Conflito na chave de Idempotencia |
| ForbiddenException | - |
| InternalServerErrorException | - |
| NotAcceptableException | Http Verb inválido para o recurso |
| NotFoundException | - |
| UnauthorizedException | - |
| UnknownHttpException | Retornada quando HTTP Status diferente dos mapeados |