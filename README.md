# Projeta Louvor

Projeção de letras, avisos, contagem regressiva e Bíblia para igrejas — operado pelo celular, sem ninguém preso no notebook durante o culto.

Produto da **Leozera Labs**, nascido na Igreja Evangélica Holiness de Caraguatatuba. Grátis para igrejas.

![Operador no computador](docs/prints/01-operador-computador.png)

## O que ele faz

- **Letras no telão** com slides clicáveis: o ministro voltou pro começo ou pulou pro meio? Um toque na miniatura e troca na hora, sem depender da ordem da música
- **Operador no celular**: configura tudo no notebook antes, opera só pelo celular durante o culto
- **Bíblia ao vivo** fora da ordem do culto: digita a referência (`João 3:16`), aperta Enter e projeta; busca por trecho do texto
- **Avisos** em carrossel, com imagem subida direto da galeria/WhatsApp pelo celular
- **Contagem regressiva** pro início do culto, com destino ao zerar: primeira música, logo da igreja ou carrossel de avisos
- **Recado pro púlpito** que aparece só no retorno, nunca no telão
- **Saída pra transmissão (OBS)**: faixa inferior transparente sincronizada com o telão
- **Busca de música online** e cadastro manual, biblioteca reutilizável e ordem do culto
- **Atalhos de teclado configuráveis**, tela preta, logo, congelar e botão de pânico
- Funciona **offline**, em Windows e Linux, inclusive em notebook simples e projetor quadrado (4:3)

| Telão | Celular |
|---|---|
| ![Letra no telão](docs/prints/16-telao-letra.png) | ![Operador no celular](docs/prints/26-celular-operador.png) |

![Página da música no celular](docs/prints/27-celular-pagina-musica.png)

## Como usar

Baixe a versão pronta em **Releases** (Windows ou Linux), extraia e abra o programa. As instruções completas, em linguagem simples, estão no [LEIAME.txt](LEIAME.txt).

Os dados ficam ao lado do programa: `projeta-louvor-dados.json` (músicas, ordem, ajustes), pasta `fundos/` e `biblia.xml` (Bíblia importada por você, no formato Zefania). Pra levar pra outra versão, copie os três juntos.

## Código

- `codigo-fonte/app.ts` — programa completo
- `docs/prints/` — capturas de todas as telas

Versão atual: **0.4.0-alpha**. Ainda é alpha: está em teste real nos cultos. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

MIT — use, copie e adapte livremente, mantendo o crédito.

Feito por **Leonardo Caetano dos Santos** · Leozera Labs
