# **Espectra - Auxiliando quem cuida**

---

## Termo de Abertura do Projeto
| Versão | Data       | Autores                                                                 | Nota da Revisão                                   |
|--------|------------|-------------------------------------------------------------------------|---------------------------------------------------|
| 1.0    | 17/03/2026 | Gabriel Lacerda, Maria Cecilia, Aline Alves, Enzo Felix, Nicolas dos Santos | Desenvolvimento inicial do TAP do produto Espectra |

---

## Objetivos do Projeto
Este documento tem como objetivo formalizar o início da aplicação **Espectra**, descrevendo o propósito, justificativas, principais requisitos e responsabilidades da equipe. Ele servirá como guia para o desenvolvimento e controle das etapas do projeto, garantindo alinhamento entre todos os envolvidos.

---

## Justificativa do Projeto
O **Espectra** foi concebido a partir da necessidade de psicopedagogos acompanharem de forma estruturada as habilidades desenvolvidas pelos pacientes ao longo do tempo. Além disso, a solução também visa proporcionar aos responsáveis a possibilidade de monitorar, de maneira clara e contínua, o desenvolvimento de seus filhos. O próximo passo é evoluir esse protótipo para uma aplicação oficial, com **banco de dados relacional**, **segurança** e **consistência dos dados**

****


## Critérios de Sucesso

- **Banco de Dados**
  - Banco de dados funcionando com integridade, persistência e precisão;
  - Banco de dados relacional;
  - Modelagem consistente.

- **Mobile**
  - Navegação e fluxo de telas;
  - Definição clara do fluxo, proporcionando uma boa experiência ao usuário.

- **Backend**
  - Desenvolvimento em Node.js;
  - Testes frequentes;
  - API na nuvem.

- **Frontend**
  - Desenvolvimento web responsivo;
  - Integração com APIs do backend.

- **Documentação**
  - Elaboração e desenvolvimento da TAP;
  - Levantamento de requisitos funcionais, não funcionais e de usuário;
  - Registro de atividades contínuas (Dailys) no Miro.

- **Usabilidade e Acessibilidade**
  - Sistema acessível e funcional, com foco em usabilidade, visando atender todos os tipos de usuário.

---

## Descrição do projeto e principais requisitos
O Espectra é uma plataforma digital desenvolvida em Node.js, cuja principal finalidade é auxiliar psicopedagogos no acompanhamento das habilidades desenvolvidas por seus pacientes, ao mesmo tempo em que possibilita aos responsáveis o monitoramento contínuo do desenvolvimento de seus filhos.

O sistema permitirá o cadastro de profissionais e responsáveis, bem como o registro de crianças com Transtorno do Espectro Autista (TEA). A partir disso, os responsáveis poderão acompanhar a evolução do desenvolvimento por meio de gráficos gerados com base nas atividades realizadas pelos psicopedagogos.

Para os profissionais, a plataforma oferecerá funcionalidades como a adição de novos pacientes por meio de um identificador fornecido pela família, a avaliação de habilidades com base no protocolo ABA (Análise do Comportamento Aplicada), e o planejamento de atividades personalizadas de acordo com os déficits de aprendizagem identificados em cada criança.

Após a realização das atividades, os dados coletados serão registrados no sistema e utilizados para a geração automática de gráficos de desempenho. Esses gráficos permitirão visualizar, de forma clara, as habilidades já desenvolvidas e aquelas ainda em defasagem, considerando a faixa etária da criança. Por exemplo, um paciente de 12 anos poderá apresentar habilidades de socialização equivalentes às de uma criança de 5 anos, possibilitando uma análise mais precisa e direcionada das intervenções necessárias.

---

## Principais requisitos técnicos
- Backend desenvolvido em Node.js;
- Banco de dados relacional (MySQL);
- Layout Web responsivo;
- Aplicação Mobile;
- Cadastro, login de profissionais e responsáveis;
- Acompanhamento da evolução através de gráficos;
- Adição de novos pacientes;
- Avaliação de habilidades, utilizando de referência o protocolo ABA;
- Registro de atividades personalizadas conforme a necessidade do paciente;
- Geração automática de gráficos de desempenho.

---

## Riscos
| Risco                                  | Impacto    | Estratégia de Mitigação                                      |
|----------------------------------------|------------|--------------------------------------------------------------|
| Falhas na segurança                    | Alto       | Implementar autenticação.                                    |
| Código com falhas                      | Médio      | Fazer testes constantes.                                     |
| Atrasos no cronograma                  | Médio      | Seguir cronograma com reuniões semanais.                     |
| Perda de dados                         | Alto       | Fazer backups e versionar os arquivos.                       |
| Baixa comunicação entre a equipe       | Médio/Alto | Manter contato frequente e divisão equilibrada de tarefas.   |

---

## Fluxo de Caixa do Projeto
| Tipo    | Descrição                                      | Valor Estimado (R$) |
|---------|------------------------------------------------|---------------------|
| Entrada | Patrocínio                                     | R$ 3.000,00         |
| Saída   | Infraestrutura tecnológica (Software pago)     | R$ 200,00           |

---

## **Total estimado do projeto:** R$2.800,00

---
