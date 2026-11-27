# AFC — Americana Fight Combat

Site institucional estático em HTML, CSS e JavaScript. A entrada do site é `index.html`, na raiz do repositório; não há dependências de build.

## Recursos

- Layout responsivo, navegação para celular e animações com suporte a movimento reduzido.
- Seções sobre a academia, modalidades, participação feminina, consulta de horários, planos, perguntas frequentes e localização.
- WhatsApp com mensagens por modalidade, Instagram e Google Maps.
- A promoção de novembro de 2026 deixa de exibir o preço a partir de dezembro.

## Pendência antes de publicar

As imagens originais ainda não foram incluídas porque o ambiente de criação bloqueou o download. Os caminhos esperados são:

| Arquivo | Conteúdo |
| --- | --- |
| `assets/boxe.png` | Aluno treinando boxe |
| `assets/equipe.png` | Turma reunida no tatame |
| `assets/muay-thai.png` | Treino com aparadores |
| `assets/jiu-jitsu.png` | Alunas treinando Jiu-jítsu |
| `assets/treino-feminino.png` | Aluna treinando joelhada |
| `assets/logo.png` | Logo oficial amarela sobre fundo preto, enviada separadamente |

O fallback atual de imagens depende da sessão autenticada do proprietário no ChatGPT. Ele não é uma solução de hospedagem pública. Antes da publicação, adicione os arquivos locais e remova o fallback autenticado. Use a imagem original da logo como `assets/logo.png`; o layout ajusta as margens da imagem no cabeçalho e no rodapé. Nenhum banner é necessário.

A sintaxe JavaScript, os identificadores e os links internos foram verificados. A verificação visual em navegador está pendente.
