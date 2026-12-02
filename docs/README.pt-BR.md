# KytyPS5 (fork de desempenho)

[English](../README.md) | **Português (Brasil)**

## Taxa de quadros: este fork vs KytyPS5 original

| Configuração | Resolução | KytyPS5 original | Este fork | Ganho |
|---|---|---|---|---|
| **Modo qualidade com ray tracing** | padrão | **fecha ao carregar a cena** (erro do emulador) | **8,0 fps** | roda vs. não roda |
| **Modo desempenho, limite de 30 fps desbloqueado** | padrão | **27,2 fps** | **29,3 fps** | **+8%** |
| **Modo desempenho, limite de 60 fps desbloqueado** | 1080p (patch de resolução) | **fecha ao carregar a cena** (erro do emulador) | **65,2 fps** | roda vs. não roda |

GPU de notebook RTX 3050 + Ryzen 5 3600, 23/11/2026, um jogo exigente, mesma cena de teste, média de 160 s, uma
execução por build e por linha; este fork `5384fd81` (linha de qualidade `0a1b544d`: 7,98 / 8,03 fps), original
`578f2d43` (linha de qualidade `a0b083c8`, duas execuções). Desbloqueado = taxa de flip ignorada e vblank de 360 Hz; o
original não tem opção de taxa de flip e rodou só com o vblank de 360 Hz. O original fecha com o mesmo erro de
rastreamento de recursos de shader nas duas linhas, com o patch de resolução mantido ou escrito uma vez.

Este é um fork do [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5), uma camada de tradução gratuita e de código
aberto para PlayStation 5, escrita em C++ para Windows e Linux, com suporte experimental a macOS. Tudo sobre o projeto
em si (status, lista de compatibilidade, compilação, execução, contribuição) está no
[README do upstream](https://github.com/KytyPS5/KytyPS5#readme) e vale aqui sem alterações. Esta página só diz o que
este fork muda.

> [!IMPORTANT]
> O KytyPS5 não é afiliado à Sony Interactive Entertainment nem ao PlayStation. O projeto não distribui jogos nem
> software de sistema protegido por direitos autorais. Use apenas arquivos de jogos que você obteve legalmente.

## O que difere do upstream

O fork acompanha o `main` do upstream (mesclado com regularidade; última mesclagem no upstream `578f2d43`). Tudo o que
ele adiciona é sobre taxa de quadros, vem ativado por padrão e pode ser desligado onde há uma opção indicada.

- **O trabalho de compute roda adiantado em uma segunda fila da GPU.** Programas cujos resultados são lidos depois
  rodam antes, então a thread da GPU raramente espera por eles. Desligar: `KYTY_EARLY_COMPUTE=0`.
- **Páginas que o jogo reescreve o tempo todo deixam de ser observadas.** Elas são enviadas uma vez por lote de
  quadros, em vez de gerar uma falta a cada escrita, e só quando os bytes realmente mudaram. Opções:
  `KYTY_REWRITTEN_FRAMES=n` (a frequência com que a lista é refeita), `KYTY_BDA_HASH=0` (sempre enviar).
- **Imagens da GPU são reaproveitadas.** Uma imagem apagada é mantida por até 2 s e entregue à próxima de mesmo
  formato, então os shadow maps não criam e liberam quatro imagens por quadro.
- **As descrições de textura ficam em cache** em vez de serem recalculadas a cada binding, e o leitor de descritores
  evita faltas de página em páginas que acabou de tocar.
- **`vkQueueSubmit` roda em sua própria thread.** Desligar: `KYTY_ASYNC_SUBMIT=0`.
- **Mais trabalho de compute vira clear e cópia simples na GPU.** Preenchimentos e cópias de imagem inteira que alguns
  jogos fazem a cada quadro são reconhecidos e feitos como clear e cópia de imagem, sem ler os dados de volta.
- **Correções de leitura de volta (read-back):** os dados de imagem escritos pela GPU são mantidos, e os downloads
  começam assim que o lote é enviado.
- **Valores fixados em patches de jogo:** uma entrada de `--game-patch` com `"hold": true` é escrita de novo sempre
  que o jogo escreve o próprio valor (usado pelos patches de resolução do
  [recomp-patches](https://github.com/batatinhafcbatatinha-pixel/recomp-patches)).
- **Relatório de perda de dispositivo:** cada espera ou envio Vulkan que falha imprime uma linha `[device-loss]` com o
  uso de memória.

Pontos em aberto:

- 3 de 20 execuções com a segunda fila perderam o dispositivo da GPU, todas em uma hora em que o PC estava com pouca
  memória; nenhuma desde então. A linha `[device-loss]` mostra se a memória foi a causa; `KYTY_EARLY_COMPUTE=0` volta
  a uma fila só.
- Uma tentativa antiga de ler descritores na GPU ainda está na árvore, mas desligada (ela não se encaixa mais no heap
  de imagens refeito do upstream).

## Compilar e executar

Exatamente como no upstream: veja
[Building](https://github.com/KytyPS5/KytyPS5#building) e
[Running](https://github.com/KytyPS5/KytyPS5#running). Bugs que também acontecem no build do upstream devem ir para o
rastreador de issues do upstream; bugs que só acontecem aqui vão para o deste repositório.

## Uso de IA

As mudanças deste fork foram escritas com ajuda de IA (modelos Claude, supervisionados e testados pelo mantenedor do
fork); os commits dizem como cada mudança foi medida.
O upstream pede que os pull requests informem o uso de IA e venham de um colaborador humano: nada deste fork é enviado
ao upstream por um agente de IA.

## Licença

O KytyPS5 é licenciado sob a [GNU General Public License versão 2](../LICENSE) (`GPL-2.0-only`), e este fork também.

Este projeto é baseado no [Kyty](https://github.com/InoriRus/Kyty) original, que foi lançado sob a licença MIT. O aviso
de copyright e de licença original do Kyty é preservado em [`LICENSES/Kyty-MIT.txt`](../LICENSES/Kyty-MIT.txt).
Componentes de terceiros continuam sujeitos às licenças incluídas com eles.

## Créditos

- [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5) e seus colaboradores: o emulador em si; este fork é um
  pequeno conjunto de mudanças sobre o trabalho deles.
- [InoriRus/Kyty](https://github.com/InoriRus/Kyty): o KytyPS5 é baseado em uma versão bastante modificada do projeto
  Kyty original.
- [shadps4-emu/shadPS4](https://github.com/shadps4-emu/shadPS4): referência para entender o comportamento de memória
  do PS4, o aliasing de recursos da GPU, a coerência de cache e a implementação do AVPlayer.
