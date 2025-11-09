Challenge 2025 – Advanced Business Development with .NET
Repositório de Testes Automatizados – Quality Assurance (Sprint 4)
👥 Grupo

Pablo Lopes Doria de Andrade – RM 556834

Vinicius Leopoldino de Oliveira – RM 557047

📘 Plano de Testes Manuais (Azure Boards)

📋 O plano de testes manuais foi criado no Azure Boards, contendo:

Casos de teste detalhados com entrada, saída e passos;

Validação dos principais fluxos da API;

Evidências de execução e resultados;

Correlação com os épicos e features do Challenge .NET.

🔗 Acesse o Plano de Testes:
👉 https://dev.azure.com/RM556834/Challenge/_boards/board/t/Challenge%20Team/Backlog%20items

🏗️ Justificativa da Arquitetura de Testes

Este repositório foi criado para centralizar todos os testes automatizados e evidências de Quality Assurance (QA) do projeto principal
Challenge 2025 – Advanced Business Development with .NET.

A arquitetura segue o mesmo padrão da aplicação principal, garantindo clareza, manutenibilidade e cobertura completa de todas as camadas:

Challenge.Tests/
│── App/
│   ├── Controllers/     → Testes de endpoints REST (xUnit + WebApplicationFactory)
│   ├── Service/         → Testes unitários de regras de negócio e validações
│   └── Integration/     → Testes ponta a ponta (requisição → resposta → persistência)
│
│── Dependencies/        → Referências de pacotes (xUnit, Moq, FluentAssertions)
│── Challenge.Tests.csproj

🧰 Tecnologias Utilizadas

.NET 8 (C#)

xUnit – framework principal de testes

Moq – mock de dependências

FluentAssertions – assertivas legíveis

Microsoft.AspNetCore.Mvc.Testing – testes de integração com WebApplicationFactory

Oracle Database – banco real para validação de integração

Postman / Azure Boards – documentação e testes manuais

🧪 Tipos de Teste Implementados
Tipo	Descrição	Objetivo
Unitário	Valida regras de negócio e serviços isolados	Garantir consistência lógica
Integração	Testa endpoints reais via HTTP	Validar comunicação entre camadas
Health Check	Verifica status da aplicação e banco Oracle	Garantir disponibilidade
JWT	Valida autenticação e geração de token	Garantir segurança de acesso
ML.NET	Testa endpoint de predição do modelo	Validar integração com IA
📁 Estrutura de Pastas
App/
├── Controllers/
│   ├── MotoControllerTest.cs
│   ├── EnderecoControllerTest.cs
│   ├── ZonaPatioControllerTest.cs
│   └── ...
│
├── Service/
│   ├── MotoServiceTest.cs
│   ├── FilialServiceTest.cs
│   ├── StatusMotoServiceTest.cs
│   └── ...
│
└── Integration/
    ├── MotoIntegrationTest.cs
    ├── EnderecoIntegrationTest.cs
    ├── HealthCheckIntegrationTest.cs
    └── ...

📊 Exemplos de Testes
🔹 Teste de Controller
[Fact]
public async Task DeveRetornarListaDeMotos()
{
    var response = await _client.GetAsync("/api/v1/ControllerMoto");
    response.EnsureSuccessStatusCode();

    var resultado = await response.Content.ReadAsStringAsync();
    Assert.Contains("placa", resultado);
}

🔹 Teste de Service
[Fact]
public void DeveValidarStatusDisponivel()
{
    var status = new StatusMoto { Descricao = "Disponível", Disponivel = "S" };

    Assert.Equal("S", status.Disponivel);
    Assert.IsType<StatusMoto>(status);
}

🔹 Teste de Integração – Health Check
[Fact]
public async Task DeveRetornarStatusHealthy()
{
    var response = await _client.GetAsync("/health");
    response.EnsureSuccessStatusCode();

    var resultado = await response.Content.ReadAsStringAsync();
    Assert.Contains("Healthy", resultado);
}


📋 Descrição:
Confirma que o endpoint /health está ativo e a API se comunica corretamente com o banco Oracle.

🔹 Teste de Autenticação JWT
[Fact]
public async Task DeveGerarTokenJwtValido()
{
    var login = new { email = "admin@mottu.com.br", senha = "Admin@123" };
    var response = await _client.PostAsJsonAsync("/api/Admin/login", login);

    response.EnsureSuccessStatusCode();
    var resultado = await response.Content.ReadAsStringAsync();

    Assert.Contains("token", resultado);
}

▶️ Como Executar os Testes

Clonar o repositório

git clone https://github.com/Pablo0703/Challenge_2025_Dotnet_Tests_QA.git


Restaurar dependências

dotnet restore


Executar os testes

dotnet test


Gerar relatório detalhado (opcional)

dotnet test --logger:"trx;LogFileName=TestResults.trx"

🎥 Vídeo Demonstrativo dos Testes

Assista à execução completa dos testes automatizados e integração do QA no YouTube:
🔗 https://youtu.be/SEU_LINK_DO_VIDEO

O vídeo demonstra:

Estrutura do projeto Challenge.Tests

Execução dos testes (xUnit)

Validação Health Check, JWT e ML.NET

Resultados no terminal e relatório de sucesso

<img width="1770" height="540" alt="image" src="https://github.com/user-attachments/assets/xunit-tests-execution" />


✅ Requisitos da Sprint 4 Atendidos

Plano de Testes Manuais no Azure Boards

Mínimo de 4 testes automatizados implementados

Testes unitários e de integração com xUnit

Cobertura dos endpoints principais (API .NET 8)

Validação Health Check, JWT e ML.NET

Vídeo demonstrativo no YouTube

Documentação completa (README + links oficiais)
