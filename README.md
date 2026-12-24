### Alan Nicholas

Full stack, produto e análise de negócios. Maceió, Brasil. Disponível para trabalho remoto.

Construo sistemas ponta a ponta, da regra de negócio ao software em produção, com Next.js, Go, Python e PostgreSQL. Minha base vem de operação real de ERP, e é isso que guia as decisões técnicas: começo pelo problema de quem usa.

[Portfólio](https://www.portifolio-alan.tech/)

---

## Retrospectiva 2026

![1.952 contribuições em 2026](assets/retrospectiva-2026.png)

**1.952 contribuições em 2026**, sendo **294 commits só em dezembro**. A maior parte desse trabalho está em repositórios privados, por isso não aparece nos pins.

## Trabalho profissional e projeto atual

### Sinpete, UFAL (contratado)

Fui contratado para construir a plataforma do Sinpete, da Universidade Federal de Alagoas, e ela opera em produção desde 2024: inscrições, avaliação de propostas às cegas por barema, recursos, credenciamento por QR e certificação. Código em Next.js, Prisma e PostgreSQL, com cinco níveis de acesso.

Na edição de 2026: **7.517 usuários cadastrados**, **9.166 inscrições em 12 chamadas**, **1.419 trabalhos submetidos com 2.815 avaliações** e **6.662 check-ins por QR**. O credenciamento foi pensado para o celular da equipe, com até dois segundos por pessoa.

[Resultados publicados pela UFAL](https://noticias.ufal.br/transparencia/noticias/2026/11/sinpete-nacional-2026-quase-6-mil-estudantes-visitaram-a-ufal-nos-dias-do-evento) · [Demo sem login e detalhes](https://www.portifolio-alan.tech/)

### FretFlow (projeto atual, em desenvolvimento)

Estúdio de prática para guitarristas que roda inteiro na máquina do usuário. A pessoa abre um vídeo, um áudio ou um link e o app transforma o solo em uma tablatura que dá para tocar e conferir.

- **Transcrição de solo com redes neurais:** isola a guitarra do restante da música e escreve a tablatura com bends, slides, ligados e afinação detectada. Redes próprias, treinadas por mim em PyTorch, corrigem altura, corda e duração das notas, e outra rede separa o solo do acompanhamento.
- **Visão computacional:** lê o vídeo para localizar o braço, os trastes e a mão, e usa essa posição para decidir em qual corda e casa cada nota foi tocada.
- **Validação medida:** o motor é avaliado contra referência independente e contra tabs reais, nunca na música em que foi ajustado. A tablatura só serve de gabarito se for confiável.
- **Estudo sobre a tab:** velocidade sem alterar o tom, loop A/B com waveform, treino progressivo (aumenta o andamento a cada repetição limpa), metrônomo com contagem e braço interativo de seis cordas, com escalas e afinações alternativas.
- **Sessões guiadas** que gravam dados de treino direto da interface de áudio.
- **Backend em Python:** API em FastAPI com cerca de 300 módulos e 75 mil linhas, cobrindo separação de fontes, transcrição, digitação, auditoria das notas e laços de treino e avaliação. Roda em CPU, sem nuvem.
- **Arquitetura:** frontend em TypeScript, processamento local e licenças permissivas inventariadas.

Mais de 240 commits em dezembro. O repositório é privado porque o motor de transcrição é o diferencial do produto.

## Projetos no ar

Parte do código é privada. Nesses casos o link leva ao projeto funcionando.

| Projeto | O que faz |
| --- | --- |
| [EstoqueZap](https://estoquezap.app.br) | Gestão de estoque pelo WhatsApp: movimentações por texto livre, fornecedores, pedidos de compra, importação de NF-e e painel de acompanhamento. |
| [Plataforma Formação Continuada](https://plataforma-formacao.vercel.app) | Registro de presença e emissão de certificados para a rede pública, com regras de elegibilidade aplicadas no sistema. |
| [Kern](https://kern-sable.vercel.app) · [código](https://github.com/AlanDev-br/Kern) | Integração com o Android Health Connect que distingue falta de permissão, falta de dados e falha de leitura. |
| [pulse](https://github.com/AlanDev-br/pulse) | Monitor de falhas silenciosas (dead man's switch) com alertas no Telegram. Um binário em Go com SQLite. |
| [educaconsultoria](https://educaconsultoria.vercel.app) · [código](https://github.com/AlanDev-br/educaconsultoria) | Landing page em Next.js e TypeScript. |
| [ourocuritiba](https://ourocuritiba.vercel.app) · [código](https://github.com/AlanDev-br/ourocuritiba) | Site em PHP. |

## Tecnologias

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)

## Contato

[LinkedIn](https://www.linkedin.com/in/alan-nicholas-dev/) · [Portfólio](https://www.portifolio-alan.tech/), onde estão também o currículo em PDF e o e-mail.
