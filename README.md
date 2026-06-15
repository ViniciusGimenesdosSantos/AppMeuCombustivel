# MauiAppMeuCombustivel

Aplicativo desenvolvido em **.NET MAUI** para a disciplina de Programação para Dispositivos Móveis II da FATEC Jahu. O App resolve o clássico problema do "Etanol ou Gasolina?", comparando os preços informados pelo usuário e indicando qual combustível é mais vantajoso para abastecer.

## Funcionamento do App

A tela principal apresenta dois campos de entrada (`Entry`) onde o usuário informa:

- Preço do litro do Etanol
- Preço do litro da Gasolina

Ao clicar no botão **"Qual compensa mais?"**, o app converte os valores digitados para `double` e aplica a regra de decisão:

- Se o preço do Etanol for menor ou igual a 70% do preço da Gasolina, o **Etanol** compensa mais.
- Caso contrário, a **Gasolina** compensa mais.

Caso o usuário digite um valor inválido (não numérico), o app captura a exceção e exibe um `DisplayAlert` informando o erro, evitando que o aplicativo quebre.

## Conteúdos novos aprendidos

- Estrutura básica de um projeto **.NET MAUI** (Single Project, Platforms, Resources).
- Criação de interface declarativa com **XAML** (`ContentPage`, `ScrollView`, `VerticalStackLayout`, `Entry`, `Label`, `Button`).
- Manipulação de eventos no code-behind (`Clicked`), com nomenclatura `x:Name` para acessar controles via C#.
- Conversão e tratamento de entrada do usuário com `Convert.ToDouble`.
- Tratamento de exceções (`try/catch`) e exibição de alertas nativos com `DisplayAlert`.
- Lógica condicional aplicada a um problema do dia a dia (comparação de preços de combustíveis).

## Tecnologias

- .NET 10 (MAUI)
- C# / XAML
- Plataformas suportadas: Android, iOS, MacCatalyst, Windows

## Como executar

1. Clone o repositório.
2. Abra o arquivo `.slnx` no Visual Studio 2022 (ou superior) com a workload **.NET Multi-platform App UI** instalada.
3. Selecione o destino de execução (ex: Android Emulator ou Windows Machine).
4. Pressione **F5** ou clique em **Run** para compilar e executar o app.
