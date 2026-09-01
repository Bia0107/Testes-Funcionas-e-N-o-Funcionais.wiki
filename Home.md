 
TESTES FUNCIONAIS E NÃO FUNCIONAIS DE SOFTWARE 



SUMÁRIO 

1 INTRODUÇÃO	

2 CONCEITO DE TESTE DE SOFTWARE	

3 TESTES FUNCIONAIS	

3.1 O que são os testes funcionais	

3.2 Objetivo dos testes funcionai

3.3 Principais características	

3.4 Exemplos de testes funcionais	

3.5 Tipos de testes funcionais

4 TESTES NÃO FUNCIONAIS	

4.1 O que são os testes não funcionais	

4.2 Objetivo dos testes não funcionais	

4.3 Principais características

4.4 Exemplos de testes não funcionais	

4.5 Principais categorias	

4.5.1 Desempenho	

4.5.2 Segurança	

4.5.3 Usabilidade	

4.5.4 Compatibilidade	

4.5.5 Confiabilidade	

4.5.6 Escalabilidade	

5 CONSIDERAÇÕES FINAIS	

REFERÊNCIAS	

 
1 INTRODUÇÃO 

A qualidade de software é um requisito cada vez mais exigido pelo mercado, uma vez que sistemas com falhas podem gerar prejuízos financeiros, comprometer a segurança de dados e prejudicar a experiência do usuário. Nesse contexto, o teste de software se consolida como uma das etapas mais importantes do ciclo de desenvolvimento, pois é por meio dele que se verifica se um sistema atende aos requisitos definidos e se comporta de maneira adequada nas mais diversas condições de uso. 

Este trabalho tem como objetivo apresentar os principais conceitos relacionados ao teste de software, com ênfase nos testes funcionais e não funcionais. Serão abordados o conceito de cada tipo de teste, seus objetivos, principais características, exemplos práticos e, no caso dos testes não funcionais, as principais categorias existentes, como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade. 

O trabalho está organizado da seguinte forma: a seção 2 apresenta o conceito geral de teste de software; a seção 3 trata dos testes funcionais; a seção 4 aborda os testes não funcionais; e a seção 5 traz as considerações finais sobre o tema estudado. 

2 CONCEITO DE TESTE DE SOFTWARE 

Teste de software pode ser definido como o processo sistemático de avaliação de um sistema, componente ou aplicação, executado com a finalidade de verificar se ele atende aos requisitos especificados, identificar defeitos e evidenciar a diferença entre o comportamento esperado e o comportamento real do software. Trata-se de uma atividade que envolve tanto a verificação, que responde à pergunta "o produto está sendo construído corretamente?", quanto a validação, que responde à pergunta "está sendo construído o produto correto?". 

O processo de teste pode ser realizado de forma estática, quando o código-fonte ou a documentação são analisados sem a execução do programa (como em revisões e inspeções), ou de forma dinâmica, quando o software é efetivamente executado para observação do seu comportamento. Além disso, os testes podem ser conduzidos manualmente, por um analista de testes, ou de forma automatizada, por meio de ferramentas e scripts que reproduzem cenários de uso. 

Entre os principais objetivos do teste de software estão: identificar defeitos o mais cedo possível no ciclo de desenvolvimento, reduzindo o custo de correção; aumentar a confiança de que o sistema atende às necessidades do usuário; avaliar a qualidade do produto sob diferentes aspectos; e fornecer subsídios para a tomada de decisão sobre a liberação (release) do software. De forma geral, os testes de software são classificados em duas grandes categorias, que serão detalhadas nas seções seguintes: os testes funcionais, que avaliam o que o sistema faz, e os testes não funcionais, que avaliam como o sistema realiza suas funções. 

3 TESTES FUNCIONAIS 

3.1 O que são os testes funcionais 

Os testes funcionais são aqueles que verificam se as funcionalidades de um sistema estão de acordo com os requisitos funcionais especificados, ou seja, avaliam "o que" o sistema faz. Esse tipo de teste tem como base os documentos de requisitos, casos de uso, histórias de usuário ou especificações funcionais, e busca confirmar se cada funcionalidade responde corretamente às entradas fornecidas, produzindo as saídas esperadas. 

3.2 Objetivo dos testes funcionais 

O principal objetivo dos testes funcionais é garantir que o sistema executa corretamente as operações para as quais foi projetado, validando entradas, processamentos, regras de negócio e saídas. Busca-se, com isso, assegurar que o software cumpra as exigências funcionais definidas pelo cliente ou pelas partes interessadas (stakeholders), identificando eventuais desvios de comportamento antes da entrega do produto. 

3.3 Principais características 

Baseiam-se nos requisitos funcionais e nas regras de negócio do sistema. 

Normalmente são executados por meio de técnicas de caixa-preta, sem a necessidade de conhecimento da estrutura interna do código. 

Podem ser realizados de forma manual ou automatizada. 

Respondem à pergunta "o sistema faz o que deveria fazer?". 

Envolvem a verificação de entradas, processamento e saídas esperadas. 

São aplicáveis em diferentes níveis do desenvolvimento, do componente isolado ao sistema completo. 

3.4 Exemplos de testes funcionais 

A seguir são apresentados cinco exemplos de testes funcionais aplicáveis a um sistema web: 

Verificar se o formulário de login autentica corretamente um usuário ao inserir usuário e senha válidos. 

Verificar se o sistema exibe mensagem de erro ao tentar cadastrar um e-mail já existente na base de dados. 

Verificar se a funcionalidade de "adicionar ao carrinho" de um e-commerce insere corretamente o produto selecionado e atualiza o valor total da compra. 

Verificar se o sistema calcula corretamente o valor de frete a partir do CEP informado pelo usuário. 

Verificar se a opção "recuperar senha" envia corretamente um e-mail com o link de redefinição para o endereço cadastrado. 

3.5 Tipos de testes funcionais 

Existem diversos tipos de testes funcionais que podem ser aplicados em diferentes fases e níveis do desenvolvimento de software, dentre os quais se destacam: 

Teste de unidade (unitário): verifica isoladamente pequenas partes do código, como funções e métodos. 

Teste de integração: avalia a comunicação e a troca de dados entre módulos ou componentes distintos do sistema. 

Teste de sistema: verifica o sistema como um todo, de forma integrada, em relação aos requisitos funcionais definidos. 

Teste de aceitação: realizado geralmente pelo cliente ou usuário final, com o objetivo de validar se o sistema atende às necessidades de negócio. 

Teste de regressão: reexecutado após alterações no código para garantir que novas implementações não afetaram funcionalidades já existentes. 

Teste de fumaça (smoke test): verificação inicial e superficial para confirmar se as funcionalidades essenciais do sistema estão operacionais antes de testes mais aprofundados. 

Teste de sanidade (sanity test): teste rápido e focado, aplicado após pequenas correções, para confirmar que uma funcionalidade específica está funcionando como esperado. 

4 TESTES NÃO FUNCIONAIS 

4.1 O que são os testes não funcionais 

Os testes não funcionais são aqueles que avaliam "como" o sistema se comporta durante a execução de suas funcionalidades, e não propriamente o que ele faz. Eles verificam atributos de qualidade do software, como desempenho, segurança, usabilidade, confiabilidade, compatibilidade e escalabilidade, sendo essenciais para garantir que o sistema funcione de maneira adequada em condições reais de uso, muitas vezes sob situações de estresse, grande volume de dados ou tentativas de acesso indevido. 

4.2 Objetivo dos testes não funcionais 

O objetivo central dos testes não funcionais é avaliar a qualidade geral do sistema sob aspectos que não estão diretamente ligados às regras de negócio, mas que impactam diretamente a experiência do usuário e a viabilidade do software em produção. Busca-se identificar limitações relacionadas a tempo de resposta, capacidade de suportar múltiplos usuários simultâneos, vulnerabilidades de segurança, facilidade de uso da interface e compatibilidade com diferentes ambientes, dispositivos e navegadores. 

 

 

4.3 Principais características 

Avaliam atributos de qualidade do sistema, e não funcionalidades específicas. 

Costumam exigir ferramentas especializadas, como softwares de teste de carga e de segurança. 

São, em geral, mais difíceis de quantificar do que os testes funcionais, pois envolvem métricas como tempo, volume e taxa de erros. 

Respondem à pergunta "o sistema faz bem o que deveria fazer?". 

Podem exigir a simulação de cenários extremos, como grande número de acessos simultâneos ou falhas de rede. 

Impactam diretamente a satisfação do usuário e a reputação do produto no mercado. 

4.4 Exemplos de testes não funcionais 

A seguir são apresentados cinco exemplos de testes não funcionais: 

Verificar o tempo de resposta de uma página web ao ser acessada por mil usuários simultâneos (teste de carga). 

Verificar se o sistema resiste a tentativas de injeção de código SQL (SQL Injection) em campos de formulário (teste de segurança). 

Avaliar se um usuário consegue concluir o cadastro em, no máximo, três etapas, sem necessitar de auxílio externo (teste de usabilidade). 

Verificar se a aplicação funciona corretamente nos navegadores Chrome, Firefox, Edge e Safari (teste de compatibilidade). 

Verificar se o sistema permanece disponível e estável após 24 horas contínuas de operação, sem apresentar falhas (teste de confiabilidade). 

4.5 Principais categorias 

Os testes não funcionais abrangem diversas categorias, de acordo com o atributo de qualidade avaliado. As principais categorias são apresentadas a seguir. 

4.5.1 Desempenho 

O teste de desempenho avalia a velocidade, a capacidade de resposta e a estabilidade do sistema sob diferentes condições de uso e carga de trabalho. Inclui subtipos como o teste de carga (comportamento sob volume esperado de usuários), o teste de estresse (comportamento em condições extremas, acima da capacidade projetada) e o teste de picos (variações repentinas de demanda). Exemplo: medir o tempo de resposta de uma API ao processar mil requisições por segundo. 

4.5.2 Segurança 

O teste de segurança verifica se o sistema protege adequadamente seus dados e recursos contra acessos não autorizados, vazamentos de informação e ataques maliciosos. Avalia mecanismos de autenticação, autorização, criptografia e proteção contra vulnerabilidades conhecidas. Exemplo: tentar acessar uma área restrita do sistema sem estar autenticado, verificando se o acesso é corretamente bloqueado. 

4.5.3 Usabilidade 

O teste de usabilidade avalia a facilidade com que os usuários conseguem interagir com o sistema, considerando aspectos como clareza da interface, intuitividade da navegação e acessibilidade. Exemplo: observar se novos usuários conseguem realizar uma compra em um aplicativo sem receber qualquer tipo de treinamento prévio. 

4.5.4 Compatibilidade 

O teste de compatibilidade verifica se o sistema funciona corretamente em diferentes ambientes, como sistemas operacionais, navegadores, dispositivos móveis, resoluções de tela e versões de software. Exemplo: verificar se um site responsivo é exibido corretamente tanto em smartphones quanto em tablets e desktops. 

4.5.5 Confiabilidade 

O teste de confiabilidade avalia a capacidade do sistema de operar sem falhas durante um determinado período de tempo, bem como sua capacidade de recuperação diante de erros. Exemplo: verificar se o sistema consegue se recuperar automaticamente após uma queda inesperada de conexão com o banco de dados, sem perda de informações. 

4.5.6 Escalabilidade 

O teste de escalabilidade avalia a capacidade do sistema de crescer e suportar o aumento de carga, seja em número de usuários, volume de dados ou transações, sem comprometer o desempenho. Exemplo: verificar se a aplicação mantém o tempo de resposta adequado ao ter sua base de usuários ampliada de mil para cem mil acessos simultâneos. 

5 CONSIDERAÇÕES FINAIS 

O estudo apresentado evidencia a importância do teste de software como etapa fundamental para garantir a qualidade e a confiabilidade de sistemas computacionais. Enquanto os testes funcionais são responsáveis por validar se o software realiza corretamente as funcionalidades para as quais foi criado, os testes não funcionais complementam essa avaliação ao verificar atributos essenciais de qualidade, como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade. 

Conclui-se que a combinação equilibrada entre testes funcionais e não funcionais é indispensável para o desenvolvimento de sistemas robustos, seguros e capazes de proporcionar uma boa experiência ao usuário final, reduzindo riscos e custos associados a falhas identificadas apenas após a entrega do produto. 

 

REFERÊNCIAS 

 

ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 14724: informação e documentação: trabalhos acadêmicos: apresentação. Rio de Janeiro: ABNT, 2011.   


ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 6023: informação e documentação: referências: elaboração. Rio de Janeiro: ABNT, 2018.   


ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR 10520: informação e documentação: citações em documentos: apresentação. Rio de Janeiro: ABNT, 2023.   


ISTQB. International Software Testing Qualifications Board. Glossário de Termos de Teste. Disponível em: https://glossary.istqb.org. Acesso em: 01 set. 2026.   


PRESSMAN, Roger S.; MAXIM, Bruce R. Engenharia de software: uma abordagem profissional. 8. ed. Porto Alegre: AMGH, 2016.   


SOMMERVILLE, Ian. Engenharia de software. 10. ed. São Paulo: Pearson Education do Brasil, 2019.   


BSTQB. Brazilian Software Testing Qualification Board. Disponível em: https://www.bstqb.org.br. Acesso em: 01 set. 2026.   



