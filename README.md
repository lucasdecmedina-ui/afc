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
| `assets/identidade.png` | Arte de referência usada apenas para recortar a marca com CSS |

O fallback atual de imagens depende da sessão autenticada do proprietário no ChatGPT. Ele não é uma solução de hospedagem pública. Antes da publicação, adicione os arquivos locais e remova o fallback autenticado. A imagem `identidade.png` é recortada pelo layout para mostrar apenas a logo, sem exibir o banner completo.

A sintaxe JavaScript, os identificadores e os links internos foram verificados. A verificação visual em navegador está pendente.
