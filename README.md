# MITBLAZOR

Painel digital para ponto de venda (totem) desenvolvido com .NET MAUI Blazor. Rotaciona entre uma tabela de preços e uma tela de senha de atendimento com timer automático.

## Funcionalidades

- Tabela de preços rotativa com MudBlazor
- Tela de senha com captura de teclas via JSInterop
- Navegação automática entre páginas por timer
- Carrossel de imagens configurável

## Requisitos

- .NET 8+ com workload MAUI instalado
- MudBlazor

## Compilar e rodar

```bash
dotnet workload install maui
dotnet build
dotnet run
```

## Estrutura

```
Mitblazor.FrontEnd/
├── Components/
│   ├── TablePricePages/
│   │   ├── TablePriceMainPage.razor       ← tabela de preços + carrossel
│   │   └── TablePricePasswordMainPage.razor ← tela de senha + teclas
│   └── HTMLViewsPage/
│       └── HTMLMainViewPage.razor         ← iframe rotativo de URLs externas
```

## Variáveis de configuração

Os produtos e configurações de carrossel estão atualmente hardcoded em `TablePriceMainPage.razor`. Para customizar, edite a lista `tableProducts` e a classe `Config` nesse arquivo.
