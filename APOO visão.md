```md
# Documento de Visão

## Histórico de Revisões

| Data | Versão | Descrição | Autores |
| :--: | :----: | :-------: | :-----: |
| 14/05/2026 | 1.0 | Versão inicial do documento de visão do sistema ExpoTecno | Equipe ADS |
| - | - | - | - |

---

# 1. Visão Geral do Sistema Proposto

O sistema ExpoTecno será uma aplicação web desenvolvida para gerenciar a Exposição de Tecnologia e Ciências do campus. O objetivo principal é substituir os processos manuais atualmente realizados por planilhas e formulários em papel, tornando o gerenciamento do evento mais organizado, seguro e eficiente.

O sistema permitirá o cadastro e submissão de projetos pelos alunos, avaliação pelos professores orientadores, lançamento de notas pelos avaliadores durante o evento e geração automática do ranking final pela coordenação.

Além disso, o sistema contará com integração ao sistema acadêmico para autenticação dos usuários, funcionamento responsivo em dispositivos móveis e suporte ao armazenamento offline das avaliações.

---

# 2. Descrição do Problema

| - | - |
| :-: | :-: |
| **Problema** | O gerenciamento da ExpoTecno é realizado manualmente através de planilhas e formulários físicos, causando desorganização e falhas no controle das informações. |
| **Afeta** | Alunos, professores orientadores, avaliadores e coordenação do evento. |
| **Impacta** | Controle de inscrições, organização das equipes, avaliações, divulgação de resultados e gerenciamento geral do evento. |
| **Solução** | Desenvolvimento de um sistema web integrado para automatizar inscrições, avaliações, gerenciamento de equipes e geração de resultados da ExpoTecno. |

---

# 3. Descrição dos Usuários

| Usuário | Descrição | Responsabilidades |
| :-----: | :-------: | :--------------: |
| Aluno | Participante da feira que submete projetos | Criar projeto, formar equipe e acompanhar situação da proposta |
| Professor Orientador | Professor responsável pela avaliação inicial das propostas | Aprovar ou recusar projetos submetidos |
| Avaliador | Professor ou convidado externo responsável pelas notas durante o evento | Avaliar projetos e registrar notas |
| Coordenação | Comissão organizadora da ExpoTecno | Gerenciar o evento, encerrar avaliações e gerar ranking |
| Sistema Acadêmico | Sistema externo utilizado para autenticação | Validar login dos usuários |

---

# 4. Descrição do Ambiente dos Usuários

| Usuário | Ambiente operacional |
| :-----: | :------------------: |
| Aluno | Acesso via navegador web em computadores ou dispositivos móveis |
| Professor Orientador | Acesso via navegador web conectado à internet |
| Avaliador | Utilização em tablets e celulares durante o evento |
| Coordenação | Utilização em computadores administrativos do campus |
| Sistema Acadêmico | Integração via API externa |

---

# 5. Principais Necessidades dos Usuários

> Apresentadas no formato de tópicos

1. **Aluno**
   - Realizar login utilizando credenciais institucionais
   - Submeter projetos
   - Adicionar integrantes à equipe
   - Receber retorno sobre aprovação ou recusa

1. **Professor Orientador**
   - Visualizar projetos da sua área
   - Aprovar projetos
   - Recusar projetos com justificativa

1. **Avaliador**
   - Avaliar projetos durante o evento
   - Registrar notas rapidamente
   - Utilizar o sistema em dispositivos móveis
   - Continuar avaliações mesmo sem internet

1. **Coordenação**
   - Encerrar avaliações
   - Gerar ranking automaticamente
   - Exportar resultados em PDF

---

# 6. Alternativas Concorrentes

1. **Planilhas eletrônicas**
   - Controle manual das informações
   - Alto risco de inconsistências e perda de dados

1. **Formulários em papel**
   - Processo lento e sujeito a erros
   - Dificuldade de organização e consolidação dos resultados

1. **Sistemas genéricos de eventos**
   - Não atendem às regras específicas da ExpoTecno
   - Pouca integração com o sistema acadêmico

---

# 7. Regras de Negócio

| ID  | Regra | Descrição |
| :-: | :---: | :-------: |
| RN01 | Quantidade mínima de integrantes | Cada equipe deve possuir no mínimo 2 alunos |
| RN02 | Quantidade máxima de integrantes | Cada equipe deve possuir no máximo 4 alunos |
| RN03 | Participação única | Um aluno só pode participar de um único projeto por ano |
| RN04 | Restrição de convites | Um aluno já vinculado a uma equipe não pode ser convidado para outra |
| RN05 | Encerramento das inscrições | As inscrições devem ser encerradas automaticamente 15 dias antes do evento |
| RN06 | Área de conhecimento | Professores orientadores visualizam apenas projetos da sua área |
| RN07 | Justificativa obrigatória | Projetos recusados devem possuir justificativa obrigatória |
| RN08 | Limite de notas | As notas devem variar entre 0 e 10 |
| RN09 | Ranking por área | O ranking deve ser gerado por área de conhecimento |
| RN10 | Encerramento oficial | Apenas a coordenação pode encerrar as avaliações |

---

# 8. Requisitos Funcionais

| Código | Nome | Descrição | Prioridade |
| :----: | :--: | :-------: | :--------: |
| RF01 | Login institucional | Permitir login com matrícula e senha do sistema acadêmico | Alta |
| RF02 | Integração com API | Integrar autenticação com API do sistema acadêmico | Alta |
| RF03 | Submeter projeto | Permitir cadastro de propostas de projetos | Alta |
| RF04 | Informar título | Permitir informar título do projeto | Alta |
| RF05 | Informar área | Permitir selecionar área de conhecimento | Alta |
| RF06 | Informar resumo | Permitir adicionar resumo do projeto | Alta |
| RF07 | Adicionar integrantes | Permitir convidar alunos para a equipe | Alta |
| RF08 | Buscar aluno por nome | Permitir localizar alunos pelo nome | Média |
| RF09 | Buscar aluno por matrícula | Permitir localizar alunos pela matrícula | Média |
| RF10 | Validar participação | Impedir inclusão de alunos já vinculados a outro projeto | Alta |
| RF11 | Encerrar inscrições | Encerrar inscrições automaticamente | Alta |
| RF12 | Visualizar projetos | Permitir visualização dos projetos submetidos | Alta |
| RF13 | Aprovar projeto | Permitir aprovação de propostas | Alta |
| RF14 | Recusar projeto | Permitir recusa de propostas | Alta |
| RF15 | Informar justificativa | Permitir preenchimento de justificativa na recusa | Alta |
| RF16 | Enviar e-mail | Enviar e-mail aos alunos em caso de recusa | Média |
| RF17 | Avaliar projeto | Permitir registro de avaliações | Alta |
| RF18 | Registrar nota de inovação | Permitir atribuir nota para inovação | Alta |
| RF19 | Registrar nota técnica | Permitir atribuir nota para execução técnica | Alta |
| RF20 | Registrar nota de apresentação | Permitir atribuir nota para apresentação | Alta |
| RF21 | Salvar offline | Salvar avaliações offline no navegador | Alta |
| RF22 | Sincronizar avaliações | Sincronizar dados após retorno da internet | Alta |
| RF23 | Encerrar avaliações | Permitir encerramento das avaliações | Alta |
| RF24 | Calcular médias | Calcular média final das equipes | Alta |
| RF25 | Gerar ranking | Gerar ranking por área de conhecimento | Alta |
| RF26 | Exportar PDF | Exportar resultados em PDF | Média |

> **Prioridade**: alta, média ou baixa

---

# 9. Requisitos Não-funcionais

| Código | Nome | Descrição | Categoria | Classificação |
| :----: | :--: | :-------: | :-------: | :-----------: |
| NF01 | Aplicação web | O sistema deve funcionar em ambiente web | Implementação | Obrigatório |
| NF02 | Design responsivo | O sistema deve adaptar-se a celulares e tablets | Usabilidade | Obrigatório |
| NF03 | Compatibilidade de navegadores | O sistema deve funcionar nos principais navegadores modernos | Suportabilidade | Obrigatório |
| NF04 | Funcionamento offline | O sistema deve permitir armazenamento local das avaliações | Confiabilidade | Obrigatório |
| NF05 | Sincronização automática | O sistema deve sincronizar dados automaticamente após reconexão | Confiabilidade | Obrigatório |
| NF06 | Segurança de autenticação | O sistema deve utilizar autenticação segura via API | Segurança | Obrigatório |
| NF07 | Integridade dos dados | O sistema deve preservar as notas durante sincronizações | Confiabilidade | Obrigatório |
| NF08 | Disponibilidade | O sistema deve permanecer disponível durante o evento | Performance | Obrigatório |
| NF09 | Exportação em PDF | O sistema deve gerar documentos PDF corretamente | Interface | Desejável |
| NF10 | Facilidade de uso | O sistema deve possuir interface intuitiva | Usabilidade | Obrigatório |

> **Categoria**: usabilidade, confiabilidade, performance, suportabilidade, restrição de projeto, implementação, interface e requisito físico - segundo classificação FURPS.

> **Classificação**: desejável ou obrigatório
```
