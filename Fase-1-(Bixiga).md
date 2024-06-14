# Descrição
A Fase do Bixiga, é a primeira fase apresentada no jogo, aonde Suçu precisara enfrentar um grande problema sendo ele o Joãozão, um grande João de Barro intimidador que irá ter um embate com a Suçu.

# Código 
Nessa seção estará sendo tratado os códigos abordados nos personagens que possuem eles: Suçu e Joãozão.

# Movimentação Jogador

***

![image](https://github.com/GuilhermeM777/Animalia-Cenas/assets/127865701/90b96fd2-1f5c-4cbb-9c02-50a44ab67101)

### Explicação Código# 
# MovimentoPr Script

Este script controla a movimentação horizontal e o pulo de um objeto no Unity usando um componente de física 2D (`Rigidbody2D`). Ele também detecta quando o objeto colide com o chão para gerenciar o estado de pulo.

## Variáveis Públicas
- `float speed = 30f`: A velocidade de movimento horizontal do objeto.
- `float jumpForce = 10f`: A força do pulo do objeto.

## Variáveis Privadas
- `bool isJumping = false`: Indica se o objeto está no ar (pulando).
- `Rigidbody2D rb`: Referência ao componente `Rigidbody2D` do objeto.

## Métodos

### Start()
Obtém a referência ao componente `Rigidbody2D`.

### Update()
Controla a lógica de movimento do objeto:
- Move no eixo X com base nas teclas "A" (esquerda) e "D" (direita).
- Faz o objeto pular quando a tecla "W" é pressionada, se o objeto não estiver no ar.

### OnCollisionEnter2D(Collision2D collision)
Verifica colisões do objeto:
- Define `isJumping` para `false` quando colide com um objeto com a tag "Ground".

***
# Movimentação Inimigo

# InsignoMov Script

Este script controla a movimentação de um objeto no Unity usando `Rigidbody2D` para simular a física. O objeto alterna entre se mover em diferentes direções baseadas em temporizadores.

## Variáveis Públicas
- `float speed = 50f`: A velocidade de movimento do objeto.

## Variáveis Privadas
- `Rigidbody2D rb`: Referência ao componente `Rigidbody2D` do objeto.
- `bool isMovingY = true`: Indica se o objeto está se movendo no eixo Y.
- `bool isMovingX = false`: Indica se o objeto está se movendo no eixo X.
- `bool isMovingNegativeY = false`: Indica se o objeto está se movendo no eixo Y negativo.

## Métodos

### Start()
Obtém a referência ao componente `Rigidbody2D`.

### Update()
Controla a lógica de movimento do objeto:
- Move no eixo Y se `isMovingY` for `true`.
- Move no eixo X se `isMovingX` for `true`.
- Move no eixo Y negativo se `isMovingNegativeY` for `true`.

### MoveInX()
Define `isMovingX` para `true` para iniciar o movimento no eixo X.

### MoveNegativeY()
Define a velocidade para mover no eixo X negativo e programa a chamada de `MoveInNegativeY`.

### MoveInNegativeY()
Define `isMovingNegativeY` para `true` para iniciar o movimento no eixo Y negativo.

***

# Vídeos Demonstração
https://drive.google.com/drive/folders/1LDDNe7G_9j15etp8G2YirUM7ERvlpaXw?usp=sharing

Os vídeos estão anexados a essa pasta no Drive. Pois estavam muito pesados para o unity.