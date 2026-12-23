# Limpa YouTube

Extensão do Chrome que lista os canais em que você está inscrito, mostra quem parou de postar e cancela vários de uma vez.

Funciona no Chrome do computador, com o YouTube em português. No celular não instala.

![Lista de canais da extensão, com o filtro "Parado há 2 anos" e os botões Tirar e Manter](docs/imagens/usar-1-lista.jpg)

*Os canais das imagens são inventados.*

## Instalar com o Claude Code

Cole este pedido:

```text
Baixa a extensão Limpa YouTube de https://github.com/dmanske/limpa-youtube, descompacta numa pasta fixa e me diz os cliques que faltam para instalar no Chrome.
```

Ele baixa e prepara a pasta. Depois, siga a partir do passo 3 abaixo.

## Instalar sem o Claude Code

1. [Baixe o zip](https://github.com/dmanske/limpa-youtube/releases/latest/download/limpa-youtube.zip) e descompacte.
2. Guarde a pasta `Limpa YouTube` num lugar em que você não vá apagar, como Documentos. Se a pasta sumir, a extensão para de funcionar.
3. No Chrome, digite `chrome://extensions` na barra de endereço e ligue o **Modo do desenvolvedor**, no canto de cima. Em inglês, é *Developer mode*.
4. Clique em **Carregar sem compactação** e escolha a pasta `Limpa YouTube`, a que tem o arquivo `manifest.json` dentro. Em inglês, o botão é *Load unpacked*.
5. Recarregue as abas do YouTube que estiverem abertas.

![Página de extensões do Chrome com o botão Carregar sem compactação marcado](docs/imagens/instalar-1-carregar.jpg)

Se o ícone não aparecer ao lado da barra de endereço, clique no quebra-cabeça e fixe a **Limpa YouTube**.

## Usar

1. Entre na sua conta do YouTube e clique no ícone da extensão.
2. Clique em **Escanear inscrições** e deixe a aba do YouTube na frente até terminar.
3. Clique em **Checar atividade** para buscar a data do último vídeo de cada canal.
4. Em **Último vídeo**, escolha há quanto tempo o canal está parado, de 6 meses a 5 anos.
5. Em cada canal, clique em **Tirar** ou **Manter**. Para marcar todos os que estão na tela, use **Tirar todos daqui**.
6. Clique em **Cancelar inscrições**, no rodapé, confira a lista e digite `CANCELAR`.

![Janela de confirmação, com a lista de canais e o campo para digitar CANCELAR](docs/imagens/usar-2-confirmar.jpg)

**O cancelamento vale de verdade na sua conta.** Comece com 1 ou 2 canais para testar.

Cada rodada cancela até 200 canais e leva cerca de 18 minutos. Se você marcar mais, o resto fica para a próxima.

## O que mais tem

- **Tudo sobre IA:** separa os canais que falam de inteligência artificial.
- **Ler meu histórico:** abre o seu histórico no YouTube, conta de quais canais você assistiu e mostra o resultado em "Assisti ultimamente".
- **Exportar e backups:** guarda a sua lista e as suas marcações. A extensão salva um backup antes de cada cancelamento.

O grupo **Outros**, na lateral, reúne todos os canais, porque esta versão não separa por assunto.

## O Chrome mostra um aviso. É normal?

É. A extensão não está na Chrome Web Store, então o Chrome não consegue conferir de onde ela veio. Com o modo do desenvolvedor desligado, ele diz que ela "pode não ser segura" e recomenda a remoção.

O código inteiro está nesta página, para você ou alguém de confiança conferir antes de instalar.

## Privacidade

A lista, as marcações e a contagem do histórico ficam salvas no seu Chrome. A extensão não envia nada para nós e só lê e altera páginas do `youtube.com`.

Em **Detalhes**, o Chrome lista duas permissões:

- **Ler seu histórico de navegação:** é o nome que o Chrome dá à permissão que a extensão usa para encontrar a aba do YouTube.
- **Gerenciar seus downloads:** serve para salvar a lista e os backups no computador.

## Atualizar

Baixe o zip de novo, troque o conteúdo da pasta e clique em recarregar no cartão da extensão, em `chrome://extensions`.

## Limites

- Ela lê as páginas e clica nos botões do YouTube. Se o YouTube mudar a página, alguma função pode parar até sair uma correção.
- Não é da Google nem do YouTube.
- Se encontrar um problema, abra uma [issue](https://github.com/dmanske/limpa-youtube/issues).

## Para quem quer mexer no código

Requer Node.js 18 ou mais novo.

```bash
npx pnpm@9.12.0 install --frozen-lockfile --ignore-scripts
npm test
./node_modules/.bin/vite build
```

A extensão compilada fica na pasta `dist`.

As playlists por assunto e o filtro "Vale olhar" existem no código, mas só aparecem se você preencher `src/painel/assuntos.json`.

## Créditos e licença

Baseada na [YouTube Sub Manager](https://github.com/germainelry/youtube-sub-manager), de Germaine Luah. Licença MIT, em [LICENSE](LICENSE).
