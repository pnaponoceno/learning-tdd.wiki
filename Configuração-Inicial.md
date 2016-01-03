Dê fork no projeto diretamente para seu github, assim você já terá a estrutura inicial para os estudos ou siga os seguintes passos:

- Criar `Gemfile` com o seguinte conteúdo
  ```Gemfile
  source 'https://rubygems.org'

  gem 'rspec'
  ```

- `bundle install`

- `rspec --init`

- Gerar arquivo especificando o gemset `.ruby-gemset` com 
  ```
  learning-tdd
  ```

- Gerar arquivo `.ruby-version` especificando a versão do Ruby *quanto mais nova, melhor*
  ```
  2.3.0
  ```

- Testar rspec *deve passar e estar tudo OK*
  ```bash
  rspec
  ```
