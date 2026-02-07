📘 Automação de Testes Web – Framework BDD

QA Automation | Ruby | Cucumber | Capybara | Selenium

📌 Visão Geral

Este projeto é um framework de automação de testes web construído com foco em boas práticas de mercado, legibilidade e escalabilidade.

A solução utiliza BDD (Behavior Driven Development), permitindo que regras de negócio sejam escritas em linguagem natural enquanto a implementação técnica permanece desacoplada.

O objetivo é demonstrar habilidades em:

Modelagem de testes

Arquitetura de automação

Page Objects

Geração de evidências

Integração contínua (CI/CD)

Organização para times ágeis

🧰 Stack Tecnológica

Ruby

Cucumber

Capybara

Selenium WebDriver

RSpec (expectations)

Hooks e suporte customizado

🧠 Arquitetura do Framework

O projeto segue uma estrutura inspirada nos frameworks utilizados em ambientes corporativos.

.
├── features/
│   ├── pages/                # Page Objects
│   ├── step_definitions/     # Implementação dos passos
│   ├── support/              # Configurações, hooks, drivers
│   └── *.feature             # Cenários BDD
│
├── logs/                     # Evidências e screenshots
├── Gemfile
├── cucumber.yml


A separação garante:

✅ manutenção simples
✅ reuso de código
✅ fácil entendimento
✅ escalabilidade

🎯 BDD – Behavior Driven Development

Os testes começam pela regra de negócio, escrita em Gherkin.

Exemplo:
Funcionalidade: Login

Cenário: Login com sucesso
  Dado que acesso a página de login
  Quando realizo login com credenciais válidas
  Então devo visualizar a página principal


Isso permite comunicação clara entre:

QA

Dev

PO

Negócio

🧱 Page Objects (o coração do framework)

O padrão Page Object isola a lógica da interface.

👉 Se o layout mudar, você altera um único lugar.
👉 Os steps continuam iguais.

Exemplo:
class LoginPage
  include Capybara::DSL

  def abrir
    visit '/login'
  end

  def logar(usuario, senha)
    fill_in 'Usuário', with: usuario
    fill_in 'Senha', with: senha
    click_button 'Entrar'
  end
end

Step usando a página:
Dado('que acesso a página de login') do
  @login_page = LoginPage.new
  @login_page.abrir
end

🎥 Evidências automáticas

Em caso de falha, o sistema captura screenshot automaticamente.

Isso é essencial em times reais para:

análise de defeito

histórico de execução

rastreabilidade

Exemplo de Hook:

After do |scenario|
  if scenario.failed?
    save_screenshot("logs/screenshots/#{scenario.name}.png")
  end
end

⚙️ Configuração de Ambiente

As dependências do projeto são gerenciadas via Bundler.

bundle install

▶️ Execução dos testes
Suite completa
bundle exec cucumber

Por feature
bundle exec cucumber features/login.feature

Por tag
bundle exec cucumber -t @smoke

🧪 Estratégia de Testes

O framework permite trabalhar com:

Smoke tests

Regressão

Testes críticos de negócio

Execuções segmentadas por tags

Facilitando uso em pipelines.

🔄 CI/CD – Integração Contínua

O projeto foi preparado para execução em ambientes automatizados como:

GitHub Actions

GitLab CI

Jenkins

Azure DevOps

A execução típica envolve:

Instalar Ruby

Rodar bundle install

Executar cucumber

Publicar relatórios

Armazenar evidências

Exemplo simplificado de pipeline
- name: Install dependencies
  run: bundle install

- name: Run tests
  run: bundle exec cucumber

💡 Boas práticas aplicadas

✔ Page Objects
✔ Separação de responsabilidades
✔ Baixo acoplamento
✔ Reuso de código
✔ Evidência automática
✔ Preparado para CI/CD
✔ Escrita orientada a comportamento

🚀 Evoluções possíveis

O framework pode crescer facilmente para incluir:

Faker (massa de dados)

Banco de dados

Execução paralela

Docker

Relatórios avançados

Integração com APIs

🎓 Objetivo do projeto

Demonstrar conhecimento em automação profissional e capacidade de atuar em times que utilizam pipelines modernos e práticas de engenharia de qualidade.

👨‍💻 Autor

Desenvolvido por Fernando Papito Projeto criado apartir do curso BDD, Gherkin e Testes Automatizados Feito por Luís Kleber

Projeto voltado para estudos, prática e portfólio em QA.
