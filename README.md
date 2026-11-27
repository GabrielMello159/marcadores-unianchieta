# Marcadores Unianchieta

App de realidade aumentada para o Campus Prof. Pedro C. Fornari, do Grupo Anchieta, em Jundiaí. Você abre o app no celular, aponta a câmera para o campus e vê um marcador vermelho em cima de cada prédio, com o nome do prédio logo acima.

O app é markerless: não precisa de QR code nem de imagem impressa. Ele usa o GPS para saber onde você está e a bússola para saber para onde o celular aponta.

Atividade 03 (Realidade Aumentada Markerless), Grupo Anchieta, Prof. Clayton Valdo.

- App: https://marcadores-unianchieta.vercel.app
- Documentação em PDF: [docs/Documentacao_Marcadores_Unianchieta.pdf](docs/Documentacao_Marcadores_Unianchieta.pdf)
- Integrantes do grupo: (preencher)

## Como usar

1. Abra o link no celular. Funciona no Chrome (Android) e no Safari (iPhone).
2. Toque em "Abrir câmera" e aceite as permissões de câmera e localização. No iPhone aparece também o pedido de "movimento e orientação", que libera a bússola.
3. Espere o aviso "Aguardando GPS…" sumir, segure o celular em pé e vá girando devagar.

Funciona melhor ao ar livre. Se os marcadores parecerem fora do lugar, faça um "8" no ar com o celular para calibrar a bússola. Longe do campus os marcadores aparecem todos juntos, na direção em que o campus fica, então dá para testar de casa.

## Prédios

São os prédios do mapa da atividade mais o anfiteatro. As coordenadas vieram do [OpenStreetMap](https://www.openstreetmap.org/way/326572858), e os dois pontos mais próximos (Prédio 3 e Prédio 4) estão a 81 m um do outro, acima dos 50 m pedidos.

| Prédio | Latitude | Longitude |
|---|---|---|
| Prédio 1 | -23.214412 | -46.891535 |
| Prédio 2 | -23.212863 | -46.892935 |
| Prédio 3 | -23.213953 | -46.892904 |
| Prédio 4 | -23.214494 | -46.893442 |
| Prédio Administrativo | -23.213798 | -46.892063 |
| Anfiteatro | -23.215327 | -46.891176 |

A biblioteca e as cantinas ficaram de fora porque estão coladas em outros prédios, a menos de 50 m deles.

![Mapa do campus com os seis pontos](docs/mapa-pontos.png)

## Como funciona

A tela tem duas camadas: no fundo, a imagem da câmera traseira; por cima, uma camada 3D transparente feita com [three.js](https://threejs.org/), onde ficam os marcadores.

Com a posição do GPS, o app calcula quantos metros cada prédio está ao norte e a leste de você e coloca o marcador ali. O marcador cresce junto com a distância, para que os prédios mais longe não virem um pontinho. A bússola e o giroscópio giram a câmera 3D junto com o celular, e assim os marcadores ficam parados em cima dos prédios.

O marcador é o modelo `map_pin.fbx` que veio com a atividade. O nome fica logo acima dele e sempre virado para quem está olhando.

## Arquivos

```
index.html       o app inteiro
map_pin.fbx      o marcador 3D
README.md        este arquivo
docs/            documentação em PDF e imagens
```

Os prédios ficam na lista `predios`, no começo do script do `index.html`. Para incluir outro, basta acrescentar uma linha no mesmo formato, com o nome, a latitude e a longitude:

```js
const predios = [
  { nome: 'Prédio 1', lat: -23.214412, lon: -46.891535 },
  { nome: 'Prédio 2', lat: -23.212863, lon: -46.892935 },
  { nome: 'Prédio 3', lat: -23.213953, lon: -46.892904 },
  { nome: 'Prédio 4', lat: -23.214494, lon: -46.893442 },
  { nome: 'Prédio Administrativo', lat: -23.213798, lon: -46.892063 },
  { nome: 'Anfiteatro', lat: -23.215327, lon: -46.891176 },
];
```

## Rodar no computador

O app precisa ser aberto por um servidor, porque o navegador não carrega o arquivo FBX direto do disco. Com Python instalado, rode na pasta do projeto:

```bash
python -m http.server 5173
```

e abra http://localhost:5173. No computador não tem bússola, então a câmera fica olhando para o norte.

## Publicação

O site está na Vercel, ligado a este repositório. Qualquer alteração enviada para o branch `main` publica uma nova versão sozinha. A Vercel também dá o endereço com HTTPS, sem o qual o navegador não libera câmera nem localização.

## Teste

Testamos no navegador do computador simulando a câmera, o GPS perto do Anfiteatro e a bússola virada para noroeste. Os marcadores apareceram na direção certa, com o Prédio 4 à esquerda, o Prédio 3 no meio e o Prédio 1 à direita. O teste no campus de verdade está no vídeo do grupo.

![Teste no computador com câmera e GPS simulados](docs/teste-navegador.jpg)

## Créditos

Modelo `map_pin.fbx` fornecido com a atividade. Mapa e coordenadas © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright). Biblioteca 3D [three.js](https://threejs.org/).
