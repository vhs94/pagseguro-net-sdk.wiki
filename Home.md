
[![codecov](https://codecov.io/gh/vhs94/pagseguro-net-sdk/branch/main/graph/badge.svg?token=DBC135AXUC)](https://codecov.io/gh/vhs94/pagseguro-net-sdk)

## Install

* **Package Manager Console (Visual Studio)**

```sh
Install-Package PagSeguro.DotNet.Sdk
```

* **dotnet cli**

```sh
dotnet add package PagSeguro.DotNet.Sdk
```

## Como usar

* Crie uma instância de PagSeguroClient, caso queira usar o ambiente de Produção, o Environment pode ser omitido.

```csharp
var client = new PagSeguroClient(new ClientSettings
{
    Environment = PagSeguroEnvironment.Sandbox,
    Token = "<SEU_TOKEN>"
});
```

* Use as fluent interfaces para manipular as APIs

```csharp
var creditCardOrder = await client
    .ForOrder()
    .WithReferenceId("ref-id")
    .WithNotificationUrl("https://my.url")
    .WithCreditCard()
    .AddCharge(new ChargeByCreditCardWriteDto())
    .CreateAsync();
```
