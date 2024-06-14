# Descrição
A Fase do Bixiga, é a primeira fase apresentada no jogo, aonde Suçu precisara enfrentar um grande problema sendo ele o Joãozão, um grande João de Barro intimidador que irá ter um embate com a Suçu.

# Código 
Nessa seção estará sendo tratado os códigos abordados nos personagens que possuem eles: Suçu e Joãozão.

## Movimentação Jogador

***

![image](https://github.com/GuilhermeM777/Animalia-Cenas/assets/127865701/dea9d19e-3997-4d30-9ac2-40dceae956da)


- public float moveSpeed = 5f; define uma variável pública chamada moveSpeed que controla a velocidade de movimento do personagem. O valor padrão é 5.

- public float jumpForce = 10f; define uma variável pública chamada jumpForce que controla a força do pulo do personagem. O valor padrão é 10.

- public Transform groundCheck; define uma variável pública do tipo Transform chamada groundCheck. Isso será usado para verificar se o personagem está tocando o chão.

- public float groundCheckRadius = 0.2f; define uma variável pública chamada groundCheckRadius que determina o raio da área que será verificada para detectar o chão. O valor padrão é 0.2.

- public LayerMask groundLayer; define uma variável pública chamada groundLayer que especifica qual camada é considerada chão. Isso é útil para colisões e detecção de chão.

***
![imagem_2024-06-13_225134957](https://github.com/GuilhermeM777/Animalia-Cenas/assets/127865701/59ae072e-7ee5-4ea7-aef8-583f17f3e3e7)
![imagem_2024-06-13_225134957](https://github.com/GuilhermeM777/Animalia-Cenas/assets/127865701/59ae072e-7ee5-4ea7-aef8-583f17f3e3e7)
