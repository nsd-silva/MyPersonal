# MyPersonal

MyPersonal é uma aplicação web front-end para centralizar o acompanhamento entre profissionais de saúde — como personal trainers e nutricionistas — e seus alunos. A interface reúne informações de treino, dieta, agenda, mensagens e evolução física em um único ambiente responsivo.

> Projeto acadêmico desenvolvido em equipe e preservado nesta cópia como peça de portfólio. Esta versão mantém o escopo e a implementação original da aplicação, com a documentação ajustada para publicação profissional.

## Objetivo

Oferecer uma experiência organizada para o acompanhamento de alunos, reduzindo a dispersão de informações entre diferentes canais e facilitando a consulta de rotinas, compromissos e indicadores de evolução.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (ES6+)
- Web Storage (`localStorage`) para persistência local dos dados de demonstração
- SVG e JavaScript para visualização de dados

## Principais funcionalidades

- Autenticação e seleção de perfil para aluno, personal trainer, nutricionista e perfil combinado.
- Painéis e navegação adaptados ao perfil selecionado.
- Cadastro e acompanhamento de alunos.
- Gestão de treinos, dietas e compromissos.
- Agenda e troca de mensagens entre profissional e aluno.
- Registro de avaliações corporais, incluindo medidas, comparativo com avaliação anterior e fotos opcionais.
- Histórico e gráficos de evolução física.
- Layout responsivo para diferentes tamanhos de tela.

## Como executar

Como o projeto é estático, não há etapa de instalação de dependências.

1. Clone este repositório.
2. Inicie um servidor HTTP na raiz do projeto. Por exemplo, com a extensão Live Server do VS Code.
3. Acesse `src/index.html` pelo servidor iniciado.

Na primeira execução, a aplicação cria dados demonstrativos no `localStorage`. A tela de login exibe a conta de demonstração disponível.

## Estrutura do projeto

```text
src/
├── index.html                 # Entrada da aplicação
├── assets/
│   ├── css/                   # Estilos globais, componentes e páginas
│   └── js/                    # Regras de interface e persistência local
└── pages/
    ├── aluno/                 # Telas do aluno
    ├── profissional/          # Telas dos profissionais
    └── auth/                  # Cadastro e seleção de perfil
```

## Minha participação

> As contribuições descritas abaixo referem-se exclusivamente às atividades pelas quais fui responsável e não representam todo o trabalho realizado pela equipe.

Minhas contribuições estiveram concentradas nas telas de avaliações e na etapa de integração do projeto. Atuei no desenvolvimento completo das interfaces de avaliação, incluindo HTML, CSS e JavaScript, além do suporte à persistência local, validações, tabelas e gráficos de evolução.

Também participei da integração das diferentes partes da aplicação, identificando duplicidades, reaproveitando funções e componentes quando possível e verificando erros e inconsistências após a unificação. Realizei ainda ajustes de responsividade e padronização visual para manter uma experiência consistente entre as páginas.

O histórico do repositório registra alterações nas telas de nova avaliação, histórico e estatísticas, bem como nos scripts de dados, tabelas e gráficos relacionados às avaliações. Ele também registra contribuições de integração e ajustes de responsividade em páginas de diferentes áreas do sistema.

## Créditos

Este projeto foi desenvolvido em equipe durante a graduação.

Por respeito à privacidade dos integrantes, esta versão pública não identifica os demais participantes nem descreve suas contribuições individuais.

Caso algum membro da equipe deseje ter seu nome e sua participação registrados neste repositório, basta entrar em contato comigo que farei essa atualização com prazer.
